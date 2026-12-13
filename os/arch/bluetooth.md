# Bluetooth

## See also

- [YouTube – How to Use Bluetooth on Arch Linux - Eric Murphy](https://www.youtube.com/watch?v=rOL-T31l0lQ)

---

## Installation

- `Arch`

```sh
sudo pacman -S bluez bluez-utils blueman
```

- `Ubuntu`

```sh
sudo apt install bluetooth bluez blueman
```

---

## Enable service

```sh
sudo systemctl enable --now bluetooth
```
