# Install Arch

How to install Arch linux.

## See also

- [ArchWiki - Installation guide](https://wiki.archlinux.org/title/Installation_guide)
- [YouTube – How to Install Arch Linux - tony](https://www.youtube.com/watch?v=oeDbo-HRaZo)

## Table of contents

- [Prerequisites](#prerequisites)
- [Font](#font)
- [Network](#network)
- [NTP](#ntp)
- [Partition](#partition)
- [Format partitions](#format-partitions)
- [Mount partitions](#mount-partitions)
- [Sort mirrors](#sort-mirrors)
- [Pacstrap](#pacstrap)
  - [Nvidia graphics card](#nvidia-graphics-card)
  - [AMD graphics card](#amd-graphics-card)
- [FSTAB](#fstab)
- [Chroot](#chroot)
- [Time](#time)
- [Localization](#localization)
- [Host name](#host-name)
  - [Configure hosts](#configure-hosts)
- [Create user](#create-user)
  - [Set user password](#set-user-password)
  - [User to superuser](#user-to-superuser)
- [Bootloader](#bootloader)
  - [Install GRUB](#install-grub)
  - [os-prober](#os-prober)
  - [Generate GRUB config](#generate-grub-config)
- [Install window manager](#install-window-manager)
  - [Install i3](#install-i3)
  - [Install hyprland](#install-hyprland)
  - [Enable networkmanager](#enable-networkmanager)
- [Reboot](#reboot)
- [Start hyprland](#start-hyprland)

---

## Prerequisites

Disable `secure boot` from BIOS.

---

## Font

Choose available font from `/usr/share/kbd/consolefonts/`

```sh
setfont ter-132b
```

- `ter`: Terminus font family
- `132`: font size
- `b`: bold

Or double the font size:

```sh
setfont -d
```

---

## Network

Connect to wireless network using `iwd`:

```sh
# enter iwd shell
iwctl

# show interface
device list # example: wlan0

# list wi-fi networks
station wlan0 get-networks

station wlan0 connect "<wifi-name>"

exit

# check connection
ping -c 4 archlinux.org
```

---

## NTP

Automatic time synchronization using **Network Time Protocol**:

```sh
timedatectl set-ntp true

# check status
timedatectl status
```

---

## Partition

List Block(drive):

```sh
lsblk
```

Example output:

```text
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
loop0         7:0    0     1G  1 loop /run/archiso/airootfs
sda           8:0    1  14.6G  0 disk
├─sda1        8:1    1   1.1G  0 part
└─sda2        8:2    1   109M  0 part
nvme0n1     259:0    0 476.9G  0 disk
├─nvme0n1p1 259:1    0     1G  0 part
├─nvme0n1p2 259:2    0     4G  0 part
└─nvme0n1p3 259:3    0 471.9G  0 part
```

> [!TIP]
> **SATA SSD**s and **HDD**s are shown as `sda` or `sdb`. **NVME SSD**s are
> shown as `nvme`.

`cfdisk` the disk where you will install linux:

```sh
cfdisk /dev/nvme0n1
```

| Partition | Size           | Type               |
| --------- | -------------- | ------------------ |
| EFI       | 1 GiB          | `EFI System`       |
| Swap      | 4 GiB          | `Linux swap`       |
| Root      | 40 GiB minimum | `Linux filesystem` |

- to partition select `New` and for example type `1G` to give 1 GiB of size

- after partitioning and assigning types select `Write` type `yes` and select
  `Quit`

---

## Format partitions

```sh
# root
mkfs.ext4 /dev/nvme0n1p3

# efi
mkfs.fat -F 32 /dev/nvme0n1p1

# swap
mkswap /dev/nvme0n1p2
```

---

## Mount partitions

> [!IMPORTANT]
> Mount **Root** before **EFI**, so it won't get shadowed by **EFI** partition.

```sh
# root
mount /dev/nvme0n1p3 /mnt

# efi
mount --mkdir /dev/nvme0n1p1 /mnt/boot

# swap
swapon /dev/nvme0n1p2
```

- `/mnt`: temporary mounting point for filesystem which will become `/` after
  installation

- `--mkdir (-m)`: make the directory to mount if it doesn't exist

---

## Sort mirrors

For faster installations from install media:

```sh
reflector \
  --save /etc/pacman.d/mirrorlist \
  --protocol https \
  --country KR,JP \
  --latest 10 \
  --sort rate \
  --verbose
```

Check the mirrorlist:

```sh
cat /etc/pacman.d/mirrorlist
```

Copy sorted mirrorlist to Arch Linux being installed

```sh
mkdir -p /mnt/etc/pacman.d

cp /etc/pacman.d/mirrorlist /mnt/etc/pacman.d/mirrorlist
```

```sh
cat /mnt/etc/pacman.d/mirrorlist
```

---

## Pacstrap

```sh
pacstrap -K /mnt base linux linux-firmware intel-ucode xf86-video-intel sudo vim
```

- `pacstrap`: install pkgs to specified dir

- `-K`: initialize with fresh pacman keyring

- [Arch Linux – `base`](https://archlinux.org/packages/core/any/base)
  : essential userspace utilities for minimal linux system

- `linux`: standard linux kernel

- `linux-firmware`: firmware for gpu, wifi, bt and hardware

- `intel-ucode`:
  [ArchWiki – microcode](https://wiki.archlinux.org/title/Microcode) for intel
  cpu (`amd-ucode` for amd)

- `xf86-video-intel`: gpu driver for integrated intel gpu (`xf86-video-amdgpu`
  for amd)

- `sudo`: admin privileges

### Nvidia graphics card

```sh
pacstrap -K /mnt nvidia-open nvidia-utils nvidia-settings mesa
```

- `nvidia-open`: kernel driver for RTX 20 series and newer
- `nvidia-utils`: userspace driver & OpenGL/Vulkan libraries
- `nvidia-settings`: config utility
- `mesa`: open source graphics libraries

### AMD graphics card

```sh
pacstrap -K /mnt vulkan-radeon lib32-mesa lib32-vulkan-radeon
```

- `vulkan-radeon`: Vulkan driver
- `lib32-mesa`: 32-bit OpenGL support
- `lib32-vulkan-radeon`: 32-bit Vulkan support

---

## FSTAB

print generated filesystems:

```sh
genfstab /mnt
```

write output to `etc/fstab` file:

```sh
genfstab -U /mnt >> /mnt/etc/fstab
```

- `>>`: append stdin to file

confirm content of file with `cat`:

```sh
cat /mnt/etc/fstab
```

now `fstab` will automatically tell Linux which filesystems to mount on boot

---

## Chroot

move from live usb to installed arch system

```sh
arch-chroot /mnt
```

---

## Time

show current time:

```sh
date
```

create symlink:

```sh
ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime
```

sync hardware clock with system:

```sh
hwclock --systohc
```

enable automatic time synchronization for installed Arch system:

```sh
systemctl enable systemd-timesyncd.service
```

---

## Localization

```sh
vim /etc/locale.gen
```

uncomment the following line:

```text
en_US.UTF-8 UTF-8
```

generate locale:

```sh
locale-gen
```

`locale.conf` file which some files use

```sh
echo 'LANG=en_US.UTF-8' > /etc/locale.conf
```

- `>`: overwrite file with stdin

confirm content:

```sh
cat /etc/locale.conf
```

---

## Host name

set name for computer:

```sh
echo '<host-name>' > /etc/hostname
```

set password for current user(root):

```sh
passwd
```

### Configure hosts

inside `/etc/hosts` add the following:

```text
127.0.0.1    localhost
::1          localhost
127.0.0.1    <host-name>.localdomain <host-name>
```

which is useful for local hostname resolution

---

## Create user

```sh
useradd -m -G wheel -s /bin/bash <user-name>
```

- `-m`: create home directory for user

- `-G wheel`: special system group for granting users to execute admin commands
  through `sudo`

- `-s /bin/bash`: user default shell to bash

### Set user password

```sh
passwd <user-name>
```

### User to superuser

```sh
EDITOR=vim visudo
```

- temporarily set environment variable `EDITOR` to vim
- `visudo`: open `/etc/sudoers` to edit with some protections
  - lock sudoers file to prevent simultaneous edit
  - check for syntax errors

uncomment the following line:

```sh
## Uncomment to allow member of group wheel to execute any command
%wheel ALL=(ALL:ALL) ALL
```

switch user:

```sh
su - <user-name>
```

- `-`: create login shell and load user's login environment (home directory and
  environment variables)

confirm sudo privilege

```sh
sudo pacman -Syu
```

back to root:

```sh
exit
```

---

## Bootloader

```sh
pacman -S grub efibootmgr dosfstools mtools
```

### Install GRUB

For **_UEFI_** system:

```sh
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
```

For **_Legacy Boot_** system:

> [!IMPORTANT]
> Change `/dev/sda` to actual name of your disk.

```sh
grub-install --target=i386-pc /dev/sda
```

### os-prober

To add `Windows Boot Manager` to GRUB menu for dual-booting Windows and Linux

```sh
pacman -S os-prober
```

Uncomment the following line from `/etc/default/grub`

```sh
GRUB_DISABLE_OS_PROBER=false
```

### Generate GRUB config

After installing or editing the config file:

```sh
grub-mkconfig -o /boot/grub/grub.cfg
```

---

## Install window manager

Choose between i3 and hyprland.

### Install i3

Install xorg and i3:

```sh
pacman -S \
  xorg-server \
  xorg-xinit \
  i3-wm \
  i3status \
  i3lock \
  dmenu \
  picom \
  feh \
  networkmanager \
  brightnessctl \
  git \
  alacritty \
  ttf-jetbrains-mono-nerd
```

- `xorg-server`: X11 display server
- `xorg-xinit`: provide `startx` to start X11 session manually

### Install hyprland

Install hyprland and some necessary packages:

```sh
pacman -S hyprland xorg-xwayland networkmanager brightnessctl git kitty ttf-jetbrains-mono-nerd
```

- `xorg-xwayland`: compatibility with X11 window manager on hyprland

### Enable networkmanager

Enable network manager for automatic internet connection:

```sh
systemctl enable NetworkManager
```

---

## Reboot

back to live usb

```sh
exit
```

unmount and reboot

```sh
# disable swap
swapoff -a

# recursively unmount everything under /mnt
umount -R /mnt

reboot
```

---

## Start hyprland

from tty1 start hyprland

```sh
start-hyprland
```

which is a preferred way instead of invoking `hyprland` directly
