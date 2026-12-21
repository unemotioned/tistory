# Hardware

i3 is only a window manager, not a desktop environment. Hardware-related
settings must be configured directly through the X server.

## Table of contents

- [Xorg config directory](#xorg-config-directory)
- [Brightness](#brightness)
  - [Find backlight device](#find-backlight-device)
  - [Configure brightness](#configure-brightness)
- [Touchpad](#touchpad)
  - [Find touchpad](#find-touchpad)
  - [Configure touchpad](#configure-touchpad)
- [Mouse sensitivity](#mouse-sensitivity)

---

## Xorg config directory

Create the directory if it does not exist already:

```sh
sudo mkdir -p /etc/X11/xorg.conf.d/
```

Add config files such as `20-intel.conf`, `30-touchpad.conf` and `40-mouse.conf`
in this directory.

> [!NOTE]
> After adding or changing configuration you must restart the X server (or
> reboot) for changes to take effect.

---

## Brightness

If the brightness does not change with `brightnessctl` or `xbacklight`

brightnessctl (recommended):

```sh
brightnessctl set 50%
brightnessctl set +10%
brightnessctl set 10%-
```

xbacklight:

```sh
xbacklight -set 50
xbacklight -inc 10
xbacklight -dec 10
```

Add user to `video` group to change brightness without sudo:

```sh
sudo usermod -aG vide $USER
```

### Find backlight device

```sh
ls /sys/class/backlight
```

Example output:

```text
intel_backlight
```

### Configure brightness

Create a configuration file:

```sh
sudo touch /usr/X11/xorg.conf.d/20-intel.conf
```

Add the following content:

> [!IMPORTANT]
> Set the value of the `Backlight` option to the output of the
> [Find backlight device](#find-backlight-device) command.

```conf
Section "Device"
        Identifier  "card0"
        Driver      "intel"
        Option      "Backlight"  "intel_backlight"
        BusID       "PCI:0:2:0"
EndSection
```

---

## Touchpad

Enable the following features:

- tap to click
- tap and drag
- natural scrolling
- disable while typing

### Find touchpad

```sh
grep -i touchpad /proc/bus/input/devices
```

Example output:

```text
N: Name="MSNB0001:00 06CB:7E7E Touchpad"
```

### Configure touchpad

Create a configuration file:

```sh
sudo touch /etc/X11/xorg.conf.d/30-touchpad.conf
```

Add the following content:

> [!IMPORTANT]
> For `MatchProduct` use output from [Find touchpad](#find-touchpad) command.

```conf
Section "InputClass"
    Identifier "Touchpad"
    MatchProduct "MSNB0001:00 06CB:7E7E Touchpad"
    MatchIsTouchpad "on"
    Driver "libinput"

    Option "Tapping" "on"
    Option "TappingButtonMap" "lrm"
    Option "TappingDrag" "on"
    Option "ClickMethod" "clickfinger"
    Option "NaturalScrolling" "true"
    Option "DisableWhileTyping" "true"
EndSection
```

- `1 finger tap`: left click
- `2 finger tap`: right click
- `3 finger tap`: middle click

---

## Mouse sensitivity

Create a configuration file:

```sh
sudo touch /etc/X11/xorg.conf.d/40-mouse.conf
```

Add the following content:

```conf
Section "InputClass"
    Identifier "Disable accel and slow mouse"
    MatchIsPointer "on"
    Driver "libinput"
    Option "AccelProfile" "flat"
    Option "AccelSpeed" "-0.13"
EndSection
```

- `AccelSpeed -0.13`: Moving **800 DPI** mouse **10 cm** moves the pointer from
  edge to edge on **27-inch QHD** monitor.
