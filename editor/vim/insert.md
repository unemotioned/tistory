# Insert

Keybinds in insert mode. Which resembles Emacs keybindings.

## See also

- [Stop leaving Insert mode - Vimothee](https://www.youtube.com/watch?v=srthFK9hr_M)
- [programming/sh/keybindings.md](../../programming/sh/keybindings.md)

---

## Move lines

| Key           | Action         |
| ------------- | -------------- |
| `ctrl + g, j` | Move line up   |
| `ctrl + g, k` | Move line down |

---

## Insert text

| Key        | Action                                                     |
| ---------- | ---------------------------------------------------------- |
| `ctrl + i` | Insert tab                                                 |
| `ctrl + e` | Character from line below the cursor                       |
| `ctrl + y` | Character from line above the cursor                       |
| `ctrl + m` | New line above current position                            |
| `alt + o`  | New line below and move cursor (also works in normal mode) |
| `ctrl + a` | Last inserted text                                         |
| `ctrl + v` | Next key literally                                         |

- `ctrl + v, BackSpace` inserts literal `<BS>`.

---

## Delete text

| Key        | Action                       |
| ---------- | ---------------------------- |
| `ctrl + w` | Delete backward by word      |
| `ctrl + h` | Delete backward by character |

---

## Indent lines

| Key        | Action  |
| ---------- | ------- |
| `ctrl + t` | Indent  |
| `ctrl + d` | Outdent |

- Where ever your cursor position is on the line.

---

## Registers

| Key        | Action               |
| ---------- | -------------------- |
| `ctrl + r` | Insert from register |

- `ctrl + r, %`: Inserts current file's name.
- `ctrl + r, 1`: Inserts from register **1**.

List register:

```vim
:reg<CR>

# alias
:dis<CR>
```

---

## Mode switching

| Key        | Action                                        |
| ---------- | --------------------------------------------- |
| `ctrl + o` | Execute one command and return to insert mode |

- `ctrl + o, f)`: move cursor to next `)` and switch back to insert.

---

## Completion

| Key                  | Action                     |
| -------------------- | -------------------------- |
| `ctrl + n`           | select next completion     |
| `ctrl + p`           | select previous completion |
| `ctrl + x, ctrl + f` | file completion            |

- `ctrl + n`: selects next without opening completion menu. (if available)
