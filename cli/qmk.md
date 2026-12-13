# QMK

## See also

- [Setting Up Your QMK Environment](https://docs.qmk.fm/newbs_getting_started)

## Table of contents

- [Installation](#installation)
- [Set up environment](#set-up-environment)
- [Find keyboard](#find-keyboard)
- [Create keymap](#create-keymap)
- [Flash](#flash)
- [Troubleshooting](#troubleshooting)
  - [MODE Sonnet](#mode-sonnet)

---

## Installation

```sh
curl -fsSL https://install.qmk.fm | sh
```

---

## Set up environment

```sh
qmk setup
```

---

## Find keyboard

Example: [Mode Designs – MODE Sonnet](https://modedesigns.com/products/sonnet)

`mode/m75h` for hotswap

```sh
qmk list-keyboards | grep -i "mode/m75h"
```

---

## Create keymap

- `mode/m75h`: Result of `list-keyboards` command.
- `sonnet`: Name your choice. Which will the the final directory.

```sh
qmk new-keymap -kb mode/m75h -km sonnet
```

### Keymap directory

Save this directory at somewhere.

```sh
/Users/unemotioned/qmk_firmware/keyboards/mode/m75h/keymaps/sonnet
```

### JSON to C

More features available in a `.c` file.

```sh
qmk json2c -o keymap.c keymap.json
```

### Compile

Save this command somewhere.

```sh
qmk compile -kb mode/m75h -km sonnet
```

---

## Flash

Compile and flash if the keyboard is in bootloader mode.

```sh
qmk flash -kb mode/m75h -km sonnet
```

---

## Troubleshooting

### MODE Sonnet

The mode sonnet does not shows up on finder like other keyboards when reset
button is pressed.

#### VIA

See [VIA](https://www.usevia.app/) for more information.

Enable QMK for VIA so you can use both QMK and VIA for mapping the keyboard.

```make
VIA_ENABLE = yes
```

1. Map a `Reset` key to the layout.
2. Compile the keymap into a `.bin` file at `~/qmk_firmware`.

#### QMK Toolbox

See [QMK Toolbox](https://qmk.fm/toolbox) for more information.

1. Select the compiled `.bin` file at `~/qmk_firmware`.
2. Select `ATmega32U2` for the `Sonnet`.
3. Go into bootloader mode by pressing the `reset` key.
4. Click the `Flash` button (or check the `Auto-Flash` checkbox, which will
   flash automatically when the keyboard goes into bootloader mode).
