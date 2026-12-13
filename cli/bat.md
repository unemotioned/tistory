# Bat

A [cat](https://www.man7.org/linux/man-pages/man1/cat.1.html) clone with wings.

- Syntax highlighting
- Git integration

> [!NOTE]
> `cat` is not just an file previewer though.

## See also

- [GitHub – sharkdp/bat](https://github.com/sharkdp/bat)

## Table of contents

- [Installation](#installation)
- [Theme](#theme)
- [Configure default theme](#configure-default-theme)
- [Usage](#usage)

---

## Installation

Pacman:

```sh
sudo pacman -Syu bat

# check installed
bat --version
```

APT:

```sh
sudo apt install bat

# check installed
batcat --version
```

---

## Theme

Color schemes to use on code preview.

### Create theme directory

```sh
mkdir -p "$(bat --config-dir)/themes" # ~/.config/bat/themes
cd "$(bat --config-dir)/themes"
```

### Install theme

From the themes directory, download a theme.

- `tokyonight_storm` theme for Sublime

```sh
curl -O https://raw.githubusercontent.com/folke/tokyonight.nvim/main/extras/sublime/tokyonight_storm.tmTheme
```

---

## Configure default theme

Inside `.bashrc` or `.zshrc`, set `bat` to use the installed theme:

```sh
export BAT_THEME=tokyonight_storm
```

Add alias on Debian/Ubuntu:

```sh
alias bat='batcat'
```

Build cache to use the theme:

```sh
bat cache --build
```

---

## Usage

```sh
bat ~/.zshrc
```
