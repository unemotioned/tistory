# Brillo

Human eye friendly brightness control by changing brightness exponentially.

## See also

- [GitLab – cameronnemo/brillo](https://gitlab.com/cameronnemo/brillo)
- [YouTube – You're Probably Doing Screen Brightness in Arch Linux Wrong - Eric Murphy](https://www.youtube.com/watch?v=pGOaSS8nEQA)

---

## Installation

### Dependency

```sh
sudo pacman -S go-md2man
```

### Build

```sh
git clone https://gitlab.com/cameronnemo/brillo.git
cd brillo
make
```

### Install

With `setgid`, every user can use it without extra permissions:

```sh
sudo make install.setgid
```

And reboot.

---

## Usage

Inside `~/.config/hypr/hyprland.conf`, replace `brightnessctl s 10%+` with
`brillo`:

```sh
brillo -q -u 1000 -A 5  # brightness up
brillo -q -u 1000 -U 5  # brightness down
```

- `-q`: exponential
- `-u`: fade duration in milliseconds (`1000` = 1s)
- `-A`: brightness up
- `-U`: brightness down
