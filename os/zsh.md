# Z-Shell

Larger ecosystem and better customizability than `BASH`.

## Table of contents

- [ZSH](#zsh)
  - [Install ZSH](#install-zsh)
  - [Change default shell](#change-default-shell)
- [Plugins](#plugins)
  - [Install plugins](#install-plugins)
  - [Load plugins](#load-plugins)

---

## ZSH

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
- [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions): `FISH`
  like suggestions
- [fast syntax highlighting](https://github.com/zdharma-continuum/fast-syntax-highlighting):
  faster syntax highlighting compared to `zsh-syntax-highlighting`

### Install plugins

```sh
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/.zsh/powerlevel10k

git clone --depth=1 https://github.com/zsh-users/zsh-autosuggestions ~/.zsh/zsh-autosuggestions

git clone --depth=1 https://github.com/zdharma-continuum/fast-syntax-highlighting.git ~/.zsh/fast-syntax-highlighting
```

- `--depth=1`: only get one latest commit

> [!NOTE]
> Plugins must be updated manually.

### Load plugins

From `~/.zshrc` load each plugins:

```sh
source "$HOME/.zsh/powerlevel10k/powerlevel10k.zsh-theme"
source "$HOME/.zsh/zsh-autosuggestions/zsh-autosuggestions.zsh"
# Load last to avoid ZLE widget conflict
source "$HOME/.zsh/fast-syntax-highlighting/fast-syntax-highlighting.plugin.zsh"
```
