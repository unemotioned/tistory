# Executable's name

Change executable's name on Ubuntu to same name as other distributions by
creating symbolic links.

## See also

- [Man Page - ln](https://www.man7.org/linux/man-pages/man1/ln.1.html)

## Table of contents

- [Create symlinks](#create-symlinks)
- [Symlink vs Alias](#symlink-vs-alias)

---

## Create symlinks

Check executable:

```sh
command -v batcat # Debian/Ubuntu

# other distributions
command -v bat
```

Check `~/.local/bin` is in `PATH`:

```sh
echo $PATH
```

Create symlink in desired name:

**batcat** &rarr; **bat**

```sh
ln -sf "$(command -v batcat)" ~/.local/bin/bat
```

**fdfind** &rarr; **fd**

```sh
ln -sf "$(command -v fdfind)" ~/.local/bin/fd
```

- `ln (Link Name)`: make links between files
- `-s (--Symbolic)`: make symbolic link instead of hard mark
- `-f (--Force)`: remove existing destination files

---

## Symlink vs Alias

| Feature                | Symlink | Alias        |
| ---------------------- | ------- | ------------ |
| Works in terminal      | yes     | no           |
| Works in script        | yes     | generally no |
| Works in other program | yes     | no           |
