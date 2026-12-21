# Bash Vi mode

> [!WARNING]
> No `ciw` like motions in default bash vi-mode.

Enable Vi mode in Bash(which uses Emacs keybindings by default) and configure it
to show vi's modes.

## See also

- [ArchWiki - Readline](https://wiki.archlinux.org/title/Readline)
- [GNU - Readline Init File Syntax](https://www.gnu.org/software/bash/manual/html_node/Readline-Init-File-Syntax.html)

## Table of contents

- [Vi mode](#vi-mode)
  - [Bash only](#bash-only)
- [Key timeout](#key-timeout)
- [Change cursor by mode](#change-cursor-by-mode)
  - [Reset before exit](#reset-before-exit)

---

## Vi mode

Enable Vi editing mode in programs that use
[GNU Readline](https://tiswww.case.edu/php/chet/readline/rltop.html), such as
`Bash` and `sqlite3`:

Inside `~/.inputrc`:

```sh
set editing-mode vi
```

### Bash only

Inside `~/.bashrc` instead of setting it from `~/.inputrc`:

```sh
set -o vi
```

---

## Key timeout

Inside `~/.inputrc`:

```sh
set keyseq-timeout 50
```

- Change key timeout from default 500 ms to 50 ms.

---

## Change cursor by mode

| Code     | Style              |
| -------- | ------------------ |
| `\e[0 q` | terminal default   |
| `\e[1 q` | block blinking     |
| `\e[2 q` | block steady       |
| `\e[3 q` | underline blinking |
| `\e[4 q` | underline steady   |
| `\e[5 q` | bar blinking       |
| `\e[6 q` | bar steady         |

Example `~/.inputrc`:

```sh
set show-mode-in-prompt on

# steady block in normal mode
set vi-cmd-mode-string "\1\e[2 q\2"
# blinking block in insert mode
set vi-ins-mode-string "\1\e[1 q\2"
```

- `\1` and `\2` makers wraps the sequence that occupies no width. So the prompt
  won't get misaligned

### Reset before exit

Inside `~/.bashrc`:

```sh
PS0='\e[0 q'
```

- Bash prints `PS0` after Enter key is pressed and before command is run. So
  full-screen programs starts with terminal's default cursor. Readline applies
  modified cursor on next prompt.
