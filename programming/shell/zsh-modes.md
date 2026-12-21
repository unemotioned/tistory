# Modes

Emacs and Vi keybindings inside ZSH.

## Table of contents

- [Emacs](#emacs)
- [Vi](#vi)

---

## Emacs

Activate emacs keybindings as main.

Inside `~/.zshrc`:

```sh
bindkey -A emacs main
```

Or shorter:

```sh
bindkey -e
```

Fix keys producing `~` when pressed.

```sh
bindkey '^[[3~' delete-char       # Delete
bindkey '^[[1~' beginning-of-line # Home
bindkey '^[[4~' end-of-line       # End
```

---

## Vi

Starts shell in vi insert mode.

Inside `~/.zshrc`:

```sh
bindkey -A viins main
```

Or shorter:

```sh
bindkey -v
```

Shorter ESC key timeout(default: 0.4 sec):

```sh
export KEYTIMEOUT=1 # 0.1 sec
```

For more functionality with vi mode checkout:

- [jeffreytse/zsh-vi-mode](https://github.com/jeffreytse/zsh-vi-mode).
- [zsh-vi-mode/jeffreytse.net](https://zsh-vi-mode.jeffreytse.net/)
