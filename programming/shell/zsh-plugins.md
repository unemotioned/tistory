# Plugins

Larger ecosystem and better customizability than `BASH`.

## Table of contents

- [Installation](#installation)
  - [Install ZSH](#install-zsh)
  - [Change default shell](#change-default-shell)
- [Plugins](#plugins)
  - [Install plugins](#install-plugins)
  - [Load plugins](#load-plugins)

---

## Installation

### Install ZSH

**Arch Linux**:

```sh
sudo pacman -Syu zsh
```

**Debian/Ubuntu**:

```sh
sudo apt install zsh
```

### Change default shell

```sh
chsh -s $(which zsh)
```

Reboot for change to take effect.

---

## Plugins

- [Powerlevel10k](https://github.com/romkatv/powerlevel10k): prompt theme

- [fast syntax highlighting](https://github.com/zdharma-continuum/fast-syntax-highlighting):
  faster syntax highlighting compared to `zsh-syntax-highlighting`

- [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions):
  `FISH` like suggestions

- [zsh-history-substring-search](https://github.com/zsh-users/zsh-history-substring-search):
  `FISH` like history search feature

- [zsh-vi-mode](https://github.com/jeffreytse/zsh-vi-mode): More features then
  activating `bindkey -viins`

### Install plugins

```sh
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git "$HOME/.zsh/powerlevel10k"

git clone --depth=1 https://github.com/zdharma-continuum/fast-syntax-highlighting.git "$HOME/.zsh/fast-syntax-highlighting"

git clone --depth=1 https://github.com/zsh-users/zsh-autosuggestions.git "$HOME/.zsh/zsh-autosuggestions"

git clone --depth=1 https://github.com/zsh-users/zsh-history-substring-search.git "$HOME/.zsh/zsh-history-substring-search"

git clone --depth=1 https://github.com/jeffreytse/zsh-vi-mode.git "$HOME/.zsh/zsh-vi-mode"
```

- `--depth=1`: only get one latest commit

> [!NOTE]
> Plugins must be updated manually.

### Load plugins

From `~/.zshrc` load each plugins:

```sh
source "$HOME/.zsh/powerlevel10k/powerlevel10k.zsh-theme"
source "$HOME/.zsh/zsh-autosuggestions/zsh-autosuggestions.plugin.zsh"
source "$HOME/.zsh/zsh-history-substring-search/zsh-history-substring-search.plugin.zsh"
source "$HOME/.zsh/zsh-vi-mode/zsh-vi-mode.plugin.zsh"

# Load at bottom of the file to avoid ZLE widget conflict
source "$HOME/.zsh/fast-syntax-highlighting/fast-syntax-highlighting.plugin.zsh"
```
