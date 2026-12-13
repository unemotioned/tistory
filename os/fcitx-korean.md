# Fcitx Korean

Korean input method on `Arch` and `Ubuntu` Linux with
[GitHub – fcitx5](https://github.com/fcitx/fcitx5).

## Table of contents

- [Installation](#installation)
- [Configuration](#configuration)
- [Autostart](#autostart)
  - [Hyprland](#hyprland)
  - [i3](#i3)

---

## Installation

- `Arch`

```sh
yay -S fcitx5-im fcitx5-hangul fcitx5-configtool

# recommended fonts for browser
sudo pacman -S adobe-source-han-sans-kr-fonts adobe-source-han-serif-kr-fonts
```

- `Ubuntu`

```sh
sudo apt install fcitx5 fcitx5-hangul fcitx5-configtool

sudo apt install fonts-noto-cjk
```

---

## Configuration

### Launch

- Arch: `fcitx5-configtool`
- Ubuntu: `fcitx5-config-qt`

### Input method tab

- Add `Hangul` to the **Current Input Method** list.

### Global options tab

- Set `Trigger Input Method` to **Right Alt (R_Alt)**
- Disable `Show Input Method Information when switch input method`.

![fcitx-config](../assets/fcitx-config.png)

---

## Autostart

### Hyprland

Inside `~/.config/hyprland` at `autostart` module:

```lua
hl.on('hyprland.start', function()
    -- ...
    hl.exec_cmd('fcitx5 -d')
    -- ...
end)
```

### i3

Inside `~/.config/i3/config` file:

```conf
exec_always --no-startup-id fcitx5 -d
```
