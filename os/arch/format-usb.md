# Format USB

From install media to normal storage USB on Arch.

## Table of contents

- [Prerequisite](#prerequisite)
- [Check USB partition](#check-usb-partition)
- [Unmount partitions](#unmount-partitions)
- [New partition table](#new-partition-table)
- [Format partition](#format-partition)

---

## Prerequisite

- `exfatprogs`: exFAT utility

```sh
sudo pacman -Syu exfatprogs
```

---

## Check USB partition

```sh
lsblk
```

Example output:

```sh
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    1 114.6G  0 disk
├─sda1        8:1    1   6.2G  0 part
├─sda2        8:2    1     5M  0 part
├─sda3        8:3    1   300K  0 part
└─sda4        8:4    1 108.4G  0 part
```

---

## Unmount partitions

Unmount all partitions inside the USB:

```sh
sudo umount /dev/sda*
```

---

## New partition table

```sh
sudo fdisk /dev/sda
```

1. Press `g`: new GPT partition
2. Press `n`: new partition
3. Press `Enter` x3: USB into one partition
4. Press `w`: write and exit

---

## Format partition

```sh
sudo mkfs.exfat /dev/sda1
```
