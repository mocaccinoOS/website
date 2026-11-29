---
title: "Storage and Filesystem Management"
linkTitle: "Storage and Filesystems"
weight: 10
description: >-
     Identify storage devices, manage partitions and filesystems, mount
     additional disks and monitor storage usage in MocaccinoOS.
---

MocaccinoOS supports the storage devices and filesystems provided by the
Linux kernel and its userspace tools. Storage devices can be managed through
graphical applications or command-line utilities.

This page covers common storage administration tasks, including identifying
disks, creating filesystems, mounting partitions, configuring persistent
mounts and monitoring disk usage.

> **Warning:** Partitioning, formatting and filesystem operations can
> permanently destroy data. Always verify the target device before running
> commands that modify a disk. Make sure important data is backed up.

## Identify Storage Devices

The `lsblk` utility displays block devices, their partitions and mount points.

List available devices:

```bash
$ lsblk
```

For additional filesystem information:

```bash
$ lsblk -f
```

Example output:

```shell
NAME        FSTYPE FSVER LABEL UUID                                 MOUNTPOINTS
sda
├─sda1      vfat   FAT32       1234-ABCD                            /boot/efi
└─sda2      ext4   1.0         12345678-1234-1234-1234-123456789abc  /
nvme0n1
└─nvme0n1p1 ext4   1.0   Data  87654321-4321-4321-4321-abcdef123456  /mnt/data
```

The output shows:

- Device names such as `sda` and `nvme0n1`.
- Partitions such as `sda1` and `nvme0n1p1`.
- Filesystem types.
- Filesystem labels and UUIDs.
- Current mount points.

To display partition tables and disk sizes:

```bash
$ sudo fdisk -l
```

To inspect filesystem identifiers:

```bash
$ sudo blkid
```

These commands are useful when preparing a disk for mounting or checking
which filesystem is present on a partition.

## Partition Management

A disk can contain one or more partitions. Each partition can hold a
filesystem, swap space or another storage structure.

Common partitioning tools include:

- **KDE Partition Manager:** Graphical partition management.
- **GNOME Disks:** Graphical disk and partition management.
- **fdisk:** Command-line partition management.
- **parted:** Command-line partition management, including GPT and MBR
  partition tables.

For example, to inspect a disk using `fdisk`:

```bash
$ sudo fdisk -l /dev/sdX
```

Replace `/dev/sdX` with the actual disk device.

Partitioning tools can create, delete and resize partitions. These operations
should only be performed after understanding the existing partition layout
and backing up important data.

> **Important:** A disk and a partition are not the same thing. For example,
> `/dev/sda` identifies an entire disk, while `/dev/sda1` identifies its
> first partition. Always verify the target before making changes.

## Create a Filesystem

A partition needs a filesystem before it can be used for ordinary file
storage.

Common Linux filesystems include:

- **ext4:** A widely used general-purpose Linux filesystem.
- **Btrfs:** A filesystem with features such as snapshots and checksums.
- **XFS:** A high-performance journaling filesystem.
- **FAT32:** Commonly used for EFI System Partitions and removable media.
- **exFAT:** Commonly used for removable storage shared between operating
  systems.
- **NTFS:** Commonly used by Windows installations and external drives.

To create an ext4 filesystem:

```bash
$ sudo mkfs.ext4 /dev/sdX1
```

Replace `/dev/sdX1` with the intended partition.

For other filesystem types, use the corresponding creation utility, such
as `mkfs.xfs` or `mkfs.btrfs`.

> **Warning:** Creating a filesystem overwrites existing filesystem
> structures and can make existing data inaccessible. Do not run `mkfs`
> on a partition containing data you want to keep.

## Mount a Filesystem

Linux makes filesystems accessible by attaching them to directories in the
filesystem hierarchy. This is called mounting.

Create a mount point:

```bash
$ sudo mkdir -p /mnt/data
```

Mount a partition:

```bash
$ sudo mount /dev/sdX1 /mnt/data
```

The filesystem is now accessible under `/mnt/data`.

To inspect mounted filesystems:

```bash
$ findmnt
```

To inspect a particular mount point:

```bash
$ findmnt /mnt/data
```

To unmount the filesystem:

```bash
$ sudo umount /mnt/data
```

Make sure applications are no longer using files on the filesystem before
unmounting it. Otherwise, the operation may fail with a device-busy error.

## Configure Persistent Mounts

A filesystem mounted manually with `mount` is not automatically mounted
again after a reboot.

To configure a persistent mount, add an entry to:

```shell
/etc/fstab
```

First, identify the filesystem UUID:

```bash
$ sudo blkid
```

Using a UUID is recommended instead of relying on device names such as
`/dev/sda1`. Device names can change depending on the order in which
storage devices are detected.

An `/etc/fstab` entry for an ext4 filesystem could look like this:

```shell
UUID=87654321-4321-4321-4321-abcdef123456  /mnt/data  ext4  defaults  0  2
```

The six fields are:

1. **Device:** The device, UUID or label identifying the filesystem.
2. **Mount point:** The directory where the filesystem is mounted.
3. **Filesystem type:** For example, `ext4`, `xfs` or `btrfs`.
4. **Options:** Mount options such as `defaults`, `ro` or `noauto`.
5. **Dump:** Used by the legacy dump backup utility. Usually `0`.
6. **Pass:** Filesystem check order at boot. Usually `2` for additional
   filesystems and `0` when filesystem checks should not be performed.

Create the mount point before configuring the entry:

```bash
$ sudo mkdir -p /mnt/data
```

After editing `/etc/fstab`, test the configuration:

```bash
$ sudo mount -a
```

If the command completes without errors, inspect the mount:

```bash
$ findmnt /mnt/data
```

On MocaccinoOS, systemd reads `/etc/fstab` and generates the corresponding
mount units. If you change the file, you can reload the systemd manager
configuration:

```bash
$ sudo systemctl daemon-reload
```

> **Important:** Incorrect `/etc/fstab` entries can cause boot delays or
> prevent the system from starting normally. Always test changes before
> rebooting.

## Removable Storage

USB drives and other removable storage devices are normally detected
automatically by the desktop environment.

When a supported filesystem is detected, it can usually be accessed through
the file manager.

Before physically disconnecting a storage device, unmount or safely eject it
through the desktop environment.

From the command line, identify the device:

```bash
$ lsblk -f
```

Unmount its mount point:

```bash
$ sudo umount /run/media/$USER/DRIVE_LABEL
```

The actual mount point depends on the desktop environment and device label.
Use `findmnt` or `lsblk` to identify it rather than assuming a fixed path.

## Disk Usage

The `df` utility reports filesystem capacity and available space.

Display usage in a human-readable format:

```bash
$ df -h
```

Include filesystem types:

```bash
$ df -hT
```

To inspect the space used by a directory:

```bash
$ du -sh /home/$USER
```

To find the largest directories under a location:

```bash
$ du -h --max-depth=1 /home/$USER
```

These commands help identify filesystems that are running out of space and
directories that contain large amounts of data.

## Swap Space

Swap provides additional virtual memory by using disk storage.

To inspect active swap devices and files:

```bash
$ swapon --show
```

You can also inspect memory and swap usage with:

```bash
$ free -h
```

Swap can be configured as a partition or a file. Existing swap configuration
is normally managed through `/etc/fstab` or systemd swap units.

For example, an existing swap partition can be enabled with:

```bash
$ sudo swapon /dev/sdX2
```

To disable it:

```bash
$ sudo swapoff /dev/sdX2
```

Replace the example device with the actual swap partition.

> **Note:** Hibernation requires additional configuration beyond having
> swap enabled. Refer to the [Power Management](../power_management/)
> documentation for more information.

## SSD Maintenance

Solid-state drives support TRIM, which allows the operating system to inform
the storage device about blocks that are no longer in use.

On systems using systemd, periodic TRIM can be managed through
`fstrim.timer`.

Check its status:

```bash
$ systemctl status fstrim.timer
```

Enable periodic TRIM if it is not already enabled:

```bash
$ sudo systemctl enable --now fstrim.timer
```

To run TRIM manually on a mounted filesystem:

```bash
$ sudo fstrim -av
```

Periodic TRIM is generally preferable to enabling continuous discard
through filesystem mount options.

## Troubleshooting

### Filesystem Does Not Mount

Inspect the filesystem and mount configuration:

```bash
$ lsblk -f
$ findmnt
```

For filesystems configured in `/etc/fstab`, check the entry carefully and
test it:

```bash
$ sudo mount -a
```

Inspect system logs for related errors:

```bash
$ sudo journalctl -b
```

### Filesystem Is Full

Check available space:

```bash
$ df -h
```

Find directories consuming the most space:

```bash
$ sudo du -h --max-depth=1 /var
```

Check other relevant locations such as `/home` and `/var/log`.

### Device Is Busy When Unmounting

If a filesystem cannot be unmounted because it is busy, identify processes
using the mount point:

```bash
$ sudo fuser -vm /mnt/data
```

Close applications using the filesystem before trying again.

### Filesystem Errors

Filesystem repair tools must only be used when the filesystem is unmounted.
Running repair operations on a mounted read-write filesystem can cause
additional damage.

For ext4 filesystems, `e2fsck` can check and repair filesystem errors:

```bash
$ sudo e2fsck -f /dev/sdX1
```

Replace the example device with the correct partition.

> **Warning:** Filesystem repair can modify or remove damaged filesystem
> structures. Back up recoverable data before attempting repairs.

## Further Reading

- [Gentoo Wiki: Filesystems](https://wiki.gentoo.org/wiki/Filesystems)
- [Gentoo Wiki: /etc/fstab](https://wiki.gentoo.org/wiki/Fstab)
- [Gentoo Wiki: SSD](https://wiki.gentoo.org/wiki/SSD)
- [systemd.mount](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html)
- [systemd.swap](https://www.freedesktop.org/software/systemd/man/latest/systemd.swap.html)
- `man lsblk`
- `man mount`
- `man fstab`
- `man findmnt`
- `man swapon`