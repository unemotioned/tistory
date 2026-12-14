# ZSH

Larger ecosystem and better customizability compared to `BASH`.

---

## Install ZSH

```sh
sudo apt install zsh

# change default shell
chsh -s $(which zsh)
```

> [!NOTE]
> Reboot for change to take effect.

---

## Install Oh My Zsh

[Oh My Zsh](https://ohmyz.sh/): ZSH framework

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

---

## Install plugins

- [GitHub – Powerlevel10k](https://github.com/romkatv/powerlevel10k): prompt theme

- [GitHub – zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions): `FISH`
  like suggestions

- [GitHub – fast syntax highlighting](https://github.com/zdharma-continuum/fast-syntax-highlighting):
  faster syntax highlighting compared to `zsh-syntax-highlighting`

```sh
# powerlevel10k
git clone https://github.com/romkatv/powerlevel10k.git ~/.oh-my-zsh/custom/themes/powerlevel10k

# zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions

# fast syntax highlighting
git clone https://github.com/zdharma-continuum/fast-syntax-highlighting.git ~/.oh-my-zsh/custom/plugins/fast-syntax-highlighting
```
