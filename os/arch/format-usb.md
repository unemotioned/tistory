# Format USB

From install media to normal storage USB on Arch.

## See also

- [man7.org - cfdisk](https://man7.org/linux/man-pages/man8/cfdisk.8.html)
- [man7.org - lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html)

## Table of contents

- [Prerequisite](#prerequisite)
- [Check USB partition](#check-usb-partition)
- [Unmount partitions](#unmount-partitions)
- [New partition table](#new-partition-table)
- [Format partition](#format-partition)

---

## Prerequisite

Check `mkfs.exfat` is available:

```sh
which mkfs.exfat
```

Install `exfatprogs` (exFAT utility) if needed:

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

> [!IMPORTANT]
> Replace disk name `sda` with your actual device name. Such as `sdb` or `nvme`.

Unmount all partitions inside the USB:

```sh
sudo umount /dev/sda*
```

Or explicitly:

```sh
sudo umount /dev/sda1 /dev/sda2 /dev/sda3 /dev/sda4
```

---

## New partition table

```sh
sudo cfdisk /dev/sda
```

> [!TIP]
> Navigate with `H, J, K and L` or arrow keys. Select menu by typing first
> letter of menu as capital (e.g. `Shift + W` to select `Write`).

1. If prompted to select a label type select `gpt`.
2. Create new partition.
3. Select `Microsoft basic data` for type. To format with `exFAT` which is cross
   compatible.
4. Write and quit.

---

## Format partition

```sh
sudo mkfs.exfat /dev/sda1
```

Verify:

```sh
lsblk -f
```

- `-f (--fs)`: output filesystem info

Example output:

```text
NAME        FSTYPE LABEL UUID
sda
└─sda1 exfat        xxxx-xxxx
```
