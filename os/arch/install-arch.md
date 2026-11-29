# Install Arch

How to install Arch Linux on UEFI system without **archinstall** script.

## References

- [Arch Wiki - Installation guide](https://wiki.archlinux.org/title/Installation_guide)
- [How to Install Arch Linux - tony](https://www.youtube.com/watch?v=oeDbo-HRaZo)

## Table of contents

- [Font](#font)
- [Wifi](#wifi)
- [Partition](#partition)
- [Format](#format)
- [Mount](#mount)
- [Install packages](#install-packages)
- [FSTAB](#fstab)
- [Chroot](#chroot)
- [Time](#time)
- [Localization](#localization)
- [Host name](#host-name)
- [Create user](#create-user)
- [Bootloader](#bootloader)
  - [OS Prober](#os-prober)
- [Install more stuffs](#install-some-stuffs)
- [Done](#done)

---

## Font

```sh
setfont ter-132b
```

---

## Wifi

```sh
# enter iwctl shell
iwctl

# show network interface
device list

# show a list of wi-fi networks
station wlan0 get-networks

# connect to wi-fi
station wlan0 connect "<wifi-name>"

exit

# check connection
ping archlinux.org
```

### Troubleshooting

#### ISO recommended

```text
NetworkConfigurationEnabled: disabled
```

```sh
systemctl restart systemd-networkd
systemctl restart systemd-resolved

ping -c 4 archlinux.org
```

#### Edit iwd config

```sh
mkdir -p /etc/iwd
nano /etc/iwd/main.conf
```

inside `main.conf`:

```conf
[General]
EnableNetworkConfiguration=true

[Network]
NameResolvingService=systemd
```

```sh
systemctl stop systemd-networkd
systemctl start systemd-resolved
systemctl restart iwd
```

---

## Partition

```sh
lsblk
```

```sh
cfdisk /dev/nvme0n1
```

- 1G for `EFI System`
- 4G for `Linux Swap`
- At least 40G for `Linux filesystem`

- New
- Type
- Write
- Quite

---

## Format

root

```sh
mkfs.ext4 /dev/nvme0n1p3
```

boot

```sh
mkfs.fat -F 32 /dev/nvme0n1p1
```

swap

```sh
mkswap /dev/nvme0n1p2
```

---

## Mount

root

```sh
mount /dev/nvme0n1p3 /mnt
```

boot

```sh
mkdir /mnt/boot

mount /dev/nvme0n1p1 /mnt/boot
```

swap

```sh
swapon /dev/nvme0n1p2
```

---

## Install packages

```sh
pacstrap /mnt base base-devel linux linux-firmware sof-firmware networkmanager vim
```

- `pacstrap`: install pkgs to specified dir
- `/mnt`: temp mount point for file sys which becomas `/`

- [`base`](https://archlinux.org/packages/core/any/base/?utm_source=chatgpt.com)
  : essential userspace utilities for minimal linux system
- [`base-devel`](https://archlinux.org/packages/core/any/base-devel/?utm_source=chatgpt.com)
  : dev tools for compiling AUR pkgs
- `linux`: std linux kernel
- `linux-firmware`: firmware for gpu, wifi, bt and HWs
- `sof-firmware`: Sound Open Firmware for modern audio HW
- `networkmanager`:
- `vim`:

```sh
systemctl enable NetworkManager
```

---

## FSTAB

```sh
genfstab /mnt
```

confirm the outputs

write output to `etc/fstab` file:

```sh
genfstab -U /mnt >> /mnt/etc/fstab
```

now on boot computer will mount drives automatically

---

## Chroot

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

---

## Localization

```sh
vim /etc/locale.gen
```

uncomment following

```txt
en_US.UTF-8 UTF-8
```

generate locale

```sh
locale-gen
```

`locale.conf` file which some files read

```sh
echo 'LANG=en_US.UTF-8' >> /etc/locale.conf
```

```sh
cat /etc/locale.conf
```

---

## Host Name

setting the machine's name

```sh
echo '<host-name>' >> /etc/hostname
```

password for root

```sh
passwd
```

---

## Create user

```sh
useradd -m -G wheel -s /bin/bash <user-name>
```

- G wheel: wheel group

```sh
passwd <user-name>
```

user into super user

```sh
EDITOR=vim visudo
```

uncomment the following line:

```sh
## Uncomment to allow member of group wheel to execute any command
%wheel ALL=(ALL:ALL) ALL
```

switch user:

```sh
su <user-name>
```

confirm sudo privilege:

```sh
sudo pacman -Syu
```

go back to chroot:

```sh
exit
```

---

## Bootloader

```sh
pacman -S grub efibootmgr dosfstools mtools
```

install grub:

```sh
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
```

update grub config (run this here, before leaving the chroot):

```sh
grub-mkconfig -o /boot/grub/grub.cfg
```

### OS Prober

install os-prober (and `ntfs-3g` so Windows partitions can be read):

```sh
pacman -S os-prober ntfs-3g
```

uncommnet the following from `/etc/default/grub`

```sh
GRUB_DISABLE_OS_PROBER=false
```

then regenerate the config so the detected OS shows up:

```sh
grub-mkconfig -o /boot/grub/grub.cfg
```

---

## Install some stuffs

```sh
sudo pacman -Syu git hyprland ttf-jetbrains-mono-nerd kitty
```

- `noto-fonts-cjk`: sans-serif fonts for hyprland
- `kitty`: hyprland default terminal

---

## Done

exit chroot:

```sh
exit
```

unmount all:

```sh
umount -a
```

```sh
reboot
```

---

## Hyprland

After logging in to tty1 start hyprland with:

```sh
start-hyprland
```

which is preferred instead of `hyprland`
