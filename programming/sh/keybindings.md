# Keybindings

BASH uses the same keybindings as Emacs since they're both GNU programs.

## See also

- [YouTube – Essential Keybindings For Bash, Fish and Zsh - DistroTube](https://www.youtube.com/watch?v=XY5qCQcrHns)

## Table of contents

- [Configure](#configure)
  - [Fix keys](#fix-keys)
- [Navigation](#navigation)
- [Editing](#editing)
- [History](#history)
- [Job control](#job-control)

---

## Configure

Activate EMACS keybindings as main.

Inside `~/.zshrc`:

```sh
bindkey -A emacs main
```

Or shorter:

```sh
bindkey -e
```

### Fix keys

Fix some keys producing `~` when pressed with EMACS keybindings.

```sh
bindkey '^[[3~' delete-char       # Delete
bindkey '^[[1~' beginning-of-line # Home
bindkey '^[[4~' end-of-line       # End
```

---

## Navigation

- Forward &rarr; `Right`
- Backward &rarr; `Left`

| Key        | Action                      |
| ---------- | --------------------------- |
| `Ctrl + A` | move to beginning of line   |
| `Ctrl + E` | move to end of line         |
| `Ctrl + F` | move forward one character  |
| `Ctrl + B` | move backward one character |
| `Alt + F`  | move forward one word       |
| `Alt + B`  | move backward one word      |

---

## Editing

| Key        | Action                                 |
| ---------- | -------------------------------------- |
| `Ctrl + K` | cut from cursor to end of line         |
| `Ctrl + U` | cut from cursor to beginning of line   |
| `Ctrl + Y` | paste most recently cut text at cursor |
| `Ctrl + W` | delete word backward                   |
| `Alt + D`  | delete word forward                    |

> [!NOTE]
> Cut text is stored in Readline's kill ring, not the system clipboard.

---

## History

| Key        | Action                           |
| ---------- | -------------------------------- |
| `Ctrl + P` | previous command (like up arrow) |
| `Ctrl + N` | next command (like down arrow)   |
| `!!`       | expand to previous command       |

```sh
nvim /etc # cannot edit

sudo !! # expands to `sudo nvim /etc`
```

---

## Job control

| Key        | Action                                                 |
| ---------- | ------------------------------------------------------ |
| `Ctrl + Z` | suspend the foreground job (if it supports suspension) |
| `fg`       | bring the current job to the foreground                |
| `jobs`     | list current shell's jobs                              |
