# Global

## Synopsis

```vim
:g/<pattern>/<cmd>
```

## See also

- [YouTube - Mastering The :g Command - Vim Tips & Tricks - Marco Peluso](https://www.youtube.com/watch?v=PDYpP22wAow)

---

## Print matching lines

```vim
:g/foobar/p
```

- you can omit `p` and still it will print by default

---

## Delete matching lines

Delete every line with a matching pattern:

```vim
:g/vscode/d

" case insensitive with `i` option
:g/vscode/id
```

---

## Run normal commands

You can use the `normal` command with `global`:

```vim
:g/neovim/norm A is awesome
```

- `A`: insert mode at the end of line
- add `is Awesome` at the end of lines that contain `neovim`

---

## Delete non-matching lines

Delete every line that does not contain the string `vim`:

```vim
:v/vim/d
```

- `v`: reverse
