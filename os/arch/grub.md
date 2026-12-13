# GRUB

Customize the GRUB menu to have bigger text and just the items you need.

## Table of contents

- [Hide unnecessary items](#hide-unnecessary-items)
- [Reorder items](#reorder-items)
- [Cleaner menu](#cleaner-menu)
- [Menu resolution](#menu-resolution)
- [Reboot to last OS](#reboot-to-last-os)
- [Update config](#update-config)

---

## Hide unnecessary items

Location of GRUB menu entries: `/etc/grub.d/`

```sh
cd /etc/grub.d
ls -a
```

Example outputs:

```sh
00_header
05_debian_theme
10_linux        # Linux
30_os-prober    # Windows
```

Remove execute permission from scripts to hide:

```sh
sudo chmod -x <file-name>
```

---

## Reorder items

Change index from `30_` to `09_` to put it above `10_linux`.

```sh
sudo mv 30_os-prober 09_os-prober
```

> [!NOTE]
> `os-prober` is `Windows Boot Manager` in the GRUB boot menu.

---

## Cleaner menu

GRUB config file: `/etc/default/grub`

```sh
sudo nvim /etc/default/grub
```

For a cleaner menu, add this line:

```conf
GRUB_DISABLE_SUBMENU=y
```

Uncomment the following lines:

```conf
GRUB_DISABLE_LINUX_UUID=true

GRUB_DISABLE_RECOVERY=true
```

---

## Menu resolution

From the GRUB menu, press `c` to go into the terminal.

- Newer BIOS

```sh
videoinfo
```

- Older BIOS

```sh
vbeinfo
```

From the supported resolutions, select one.

> [!TIP]
> Lower resolutions have lower input delay and bigger texts.

Inside `/etc/default/grub`:

```conf
GRUB_GFXMODE=640x480
```

- From `auto` to resolution value

---

## Reboot to last OS

Automatically have the last boot method selected on the GRUB menu.

```conf
GRUB_DEFAULT=saved

# Uncomment to make GRUB remember the last selection. This requires
# setting 'GRUB_DEFAULT=saved' above.
GRUB_SAVEDEFAULT=true
```

---

## Update config

- Arch

```sh
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

- Ubuntu

```sh
sudo update-grub
```
