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

or double the font size:

```sh
setfont -d
```

---

## Wifi

```sh
# enter iwd shell
iwctl

# show network interface
device list # example: wlan0

# show list of wi-fi networks
station wlan0 get-networks

station wlan0 connect "<wifi-name>"

exit

# check connection
ping -c 4 archlinux.org
```

### Troubleshooting

if the following message shows up after entering the `iwd` shell

```text
NetworkConfigurationEnabled: disabled
```

exit `iwd` shell and run the following to fix:

```sh
systemctl restart systemd-networkd
systemctl restart systemd-resolved
```

- `networkd`: get ip addr from router via DHCP
- `resolved`: re-init DNS resolver and clear DNS cache

---

## Partition

```sh
lsblk
```

> [!TIP]
> **SATA SSD**s and **HDD**s are shown as `sda` or `sdb`. **NVME SSD**s are shown
> as `nvme`.

`cfdisk` the drive where you will install linux:

```sh
cfdisk /dev/nvme0n1
```

- **1G** for `EFI System`
- **4G** for `Linux Swap`
- **40G** minimum for `Linux filesystem`

---

## Format

```sh
# root
mkfs.ext4 /dev/nvme0n1p3

# efi
mkfs.fat -F 32 /dev/nvme0n1p1

# swap
mkswap /dev/nvme0n1p2
```

---

## Mount

> [!IMPORTANT]
> Mount **Root** before **EFI**, so it won't get shadowed by **EFI** partition.

```sh
# root
mount /dev/nvme0n1p3 /mnt

# efi
mkdir /mnt/boot
mount /dev/nvme0n1p1 /mnt/boot

# swap
swapon /dev/nvme0n1p2
```

---

## Install packages

```sh
pacstrap /mnt base base-devel linux linux-firmware sof-firmware vim
```

- `pacstrap`: install pkgs to specified dir

- `/mnt`: temp mount point for file sys which becomes `/`

- [`base`](https://archlinux.org/packages/core/any/base/?utm_source=chatgpt.com)
  : essential userspace utilities for minimal linux system

- [`base-devel`](https://archlinux.org/packages/core/any/base-devel/?utm_source=chatgpt.com)
  : dev tools for compiling AUR pkgs

- `linux`: std linux kernel

- `linux-firmware`: firmware for gpu, wifi, bt and HWs

- `sof-firmware`: Sound Open Firmware for modern audio HW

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
sudo pacman -Syu hyprland ttf-jetbrains-mono-nerd kitty networkmanager brightnessctl git
```

- `noto-fonts-cjk`: sans-serif fonts for hyprland
- `kitty`: hyprland default terminal

```sh
systemctl enable NetworkManager
```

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
