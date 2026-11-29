# Legacy boot

Installing Arch linux on legacy boot system.

## Reference

- [Arch Linux Full install on BIOS/MBR with Xfce4 and visual guide](https://www.youtube.com/watch?v=FudOL0-B9Hs)

## Table of contents

- [Set Font](#set-font)
- [Sync time](#sync-time)
- [Connect to internet](#connect-to-internet)
- [Partition](#partition)
- [Format](#format)
- [Mount](#mount)
- [Base install](#base-install)
- [FSTAB file](#fstab-file)
- [Enter install](#enter-install)
- [Timezone](#timezone)
- [Locale](#locale)
- [Host name](#host-name)
- [Root password](#root-password)
- [Boot loader](#boot-loader)
- [Exit install environment](#exit-install-environment)
- [Unmount](#unmount)
- [Reboot](#reboot)
- [Connect internet](#connect-internet)
- [New user](#new-user)
- [Graphic drive](#graphic-driver)
- [Display server](#display-server)
- [Display manager](#display-manager)
- [Window manager](#window-manager)

---

With install media ready. Spam **F12** when the Lenovo thinkpad logo shows up to
choose boot drive

---

## Set font

For better readability.

```sh
setfont ter-132n
```

---

## Sync time

```sh
timedatectl set-ntp true
```

---

## Connect to internet

```sh
iwctl

# show network interface
device list

# show a list of wi-fi networks
station wlan0 get-networks

# connect to wi-fi
station wlan0 connect "<wifi-name>"

exit

# check connection
ping google.com
```

---

## Partition

```sh
lsblk
```

- list block

```sh
cfdisk /dev/sda
```

- dev for device

Create partitions for swap and root

create 4 GB of swap partition first

select `primary`

type `82 Linux swap / Solaris`

root partition type as `82 Linux`

select `Write` and type in `yes`

---

## Format

Format root partition

```sh
mkfs.ext4 /dev/sda2
```

- make file system

Enable swap partition

```sh
mkswap /dev/sda1
```

```sh
swapon /dev/sda1
```

---

## Mount

```sh
mount /dev/sda2 /mnt
```

- mount root partition to /mnt

no need to mount swap partition

---

## Base install

```sh
pacstrap /mnt base linux linux-firmware nvim
```

---

## FSTAB file

```sh
genfstab -U /mnt >> /mnt/etc/fstab
```

---

## Enter install

```sh
arch-chroot /mnt
```

---

## Timezone

```sh
ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime
```

create symlink of timefile to local

```sh
hwclock --systohc
```

sync hw clock to sys clock

---

## Locale

```sh
nvim /etc/locale.gen
```

uncomment: `en_US.UTF-8 UTF-8`

`ko_KR.UTF-8 UTF-8` will set system default language to Korean

generate locale

```sh
locale-gen
```

```sh
nvim /etc/locale.conf
```

```conf
LANG=en_US.UTF-8
```

---

## Host name

```sh
nvim /etc/hostname
```

```conf
archlinux
```

```sh
nvim /etc/hosts
```

add following content inside it

```sh
127.0.0.1     localhost
::1           localhost
127.0.1.1     archlinux.localdomain archlinux
```

---

## Root password

set pw for root user

```sh
passwd
```

---

## Boot loader

```sh
pacman -S grub os-prober mtools dosfstools
```

- networkmanager
- dialog
- wireless_tools
- wpa_supplicant

install boot loaer

```sh
grub-install --target=i386-pc /dev/sda
```

generate grub conf file

```sh
grub-mkconfig -o /boot/grub/grub.cfg
```

## Exit install environment

```sh
exit
```

---

## Unmount

```sh
unmount -a
```

- errors are ok here

---

## Reboot

```sh
reboot
```

archlinux login: `root`
Password: the password you set

---

## Connect internet

```sh
systemctl enable --now NetworkManager
```

connect with `nmtui`

```sh
nmtui
```

---

## New user

```sh
useradd -m -G wheel <user-name>
```

- `wheel`:

add pw for the user

```sh
passwd <user-name>
```

make user super user

```sh
EDITOR=nvim visudo
```

if visudo is not found

```sh
pacman -S sudo
```

uncomment the following line:

```conf
%wheel ALL=(ALL) ALL
```

--

## Graphic driver

- intel

```sh
pacman -S xf86-video-intel
```

- amd

```sh
pacman -S xf86-video-amdgup
```

- nvidia

```sh
pacman -S nvidia nvidia-utils
```

---

## Display server

wayland

---

## Display manager

---

## Window manager

dwl

---

reboot

run

```sh
sudo pamcna -Syyu
```
