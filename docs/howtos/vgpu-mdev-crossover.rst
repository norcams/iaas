=================================
vGPU mdev crossover (Zed, mdev)
=================================

Applies to mdev-based vGPU compute nodes (e.g. Quadro RTX 6000, profile
nvidia-381). Verified 2026-12-18 on osl-compute-rtx6k-017/019.

Symptom
.......

Instance spawn fails, nova-compute.log::

    Available mdevs at: set().
    Failed to create mdev. No free space found among the following devices: [...]

even though a GPU still has a free slot::

    cat /sys/bus/pci/devices/<bdf>/mdev_supported_types/nvidia-381/available_instances

Cause
.....

- Placement pins one physical-GPU resource provider (RP) per instance at build
  time; nova only reuses/creates mdevs under that pinned parent.
- Nova counts an mdev as "assigned" if its uuid appears in any domain XML —
  running **and** shutoff domains.
- ``openstack server start`` carries over the mdev uuids already in the domain
  XML and never reallocates. Only spawn and migration/resize reallocate.
- Consequence: if mdevs are pre-created manually (``mdevctl start``), VM
  restarts adopt them under the wrong parent. Placement stays self-consistent,
  physical slots are crossed, and the next spawn is pinned to a pGPU that
  looks free in placement but is physically full.

Diagnose
........

On the compute node::

    for d in $(virsh list --all --name); do echo "-- $d"; virsh dumpxml $d | grep 'address uuid='; done
    for u in $(ls /sys/bus/mdev/devices/); do echo "$u -> $(readlink /sys/bus/mdev/devices/$u)"; done

On a controller (admin env), per hypervisor ``pci_*`` child RP::

    openstack resource provider inventory show <rp-uuid> VGPU
    openstack resource provider show --allocations <rp-uuid> -f value -c allocations

Build the table: VM -> hostdev mdev uuid -> mdev parent GPU -> allocated RP.
Rows where parent != allocated RP are crossed.

Fix
...

For each crossed VM: stop, swap the hostdev uuid in the (stopped) domain XML to
an mdev under its pinned parent, start. ``server start`` then carries the
edited uuid. Order the rounds so the pinned parent has a free slot at each
start; use one genuinely free physical slot as buffer.::

    openstack server stop <vm> --wait                       # controller
    virsh dumpxml <domain> > /tmp/x.xml                     # compute node
    sed -i "s/<old-uuid>/<new-uuid>/" /tmp/x.xml
    virsh define /tmp/x.xml
    openstack server start <vm>                             # controller

If no existing mdev under the pinned parent is free, create one (uuidgen, then
echo the uuid into the profile's ``create`` file); do **not** use mdevctl.

Verification (compute node) — parents must match RPs; unreferenced mdevs are
the free slots::

    for d in $(virsh list --all --name); do echo "-- $d"; virsh dumpxml $d | grep 'address uuid='; done
    for u in $(ls /sys/bus/mdev/devices/); do echo "$u -> $(readlink /sys/bus/mdev/devices/$u | grep -oE '0000:[0-9a-f]{2}:00.0' | tail -1)"; done

The next spawn now succeeds (nova-compute.log: ``Allocated mdev: <uuid>.``).

Prevention
..........

Never ``mdevctl start/define/destroy`` mdevs on these nodes; nova creates its
own (via sysfs, invisible to ``mdevctl list``). Reboots are safe — all mdevs
vanish with the driver and are recreated correctly on start as long as nothing
pre-created them.
