# Mount USB

Mount and unmount external drives from terminal.

## Table of contents

- [Prerequisite](#prerequisite)
- [Find external drive](#find-external-drive)
- [Create mount directory](#create-mount-directory)
- [Mount partition](#mount-partition)
- [Unmount](#unmount)

---

## Prerequisite

```sh
sudo pacman -Syu linux-headers
```

## Find external drive

List block devices:

```sh
lsblk
```

Example output:

```text
sdb      # entire disk
└─sdb1   # partition on the external drive
```

> [!IMPORTANT]
> Device names `sdb` / `sdb1` are for example. Confirm the correct device on
> your system.

---

## Create mount directory

Create a directory where the drive will be mounted:

```sh
sudo mkdir -p /mnt/usb
```

---

## Mount partition

Mount the partition (most common case):

```sh
sudo mount /dev/sdb1 /mnt/usb
```

If the drive has no partitions, you may need to mount the disk itself:

```sh
sudo mount /dev/sdb /mnt/usb
```

---

## Unmount

By `mount point`:

```sh
sudo umount /mnt/usb
```

With `device name`:

```sh
sudo umount /dev/sdb1
```
