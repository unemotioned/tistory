# GTK theme

Apply a GTK theme to applications such as `Nautilus` on Hyprland.

---

## Installation

```sh
yay -S catppuccin-gtk-theme-mocha
```

---

## Configuration

### Find name

```sh
ls /usr/share/themes | grep -i catppuccin
```

### Set theme

Inside `~/.config/hypr/hyprland.conf`:

```hyprlang
env = GTK_THEME, catppuccin-mocha-pink-standard+default
```

---

## Reset theme

To revert to the default theme (`Adwaita`):

1. Comment out the `GTK_THEME` line in `hyprland.conf`
2. Log out and log back in
