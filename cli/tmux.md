# TMUX

Terminal Multiplexer.

## See also

- [GitHub – tmux/tmux](https://github.com/tmux/tmux)
- [YouTub - you need to learn tmux RIGHT NOW!! - NetworkChuck](https://www.youtube.com/watch?v=nTqu6w2wc68)

## Table of contents

- [Install with package manager](#install-with-package-manager)
  - [macOS](#macos)
  - [Arch Linux](#arch-linux)
  - [Ubuntu](#ubuntu)
- [TPM](#tpm)
- [Local build](#local-build)
  - [Prerequisite](#prerequisite)
  - [Download](#download)
  - [Unzip archive](#unzip-archive)
  - [Install](#install)
  - [Uninstall](#uninstall)

---

## Install with package manager

### macOS

`bash` for compatibility with 3rd party plugins.

```sh
brew install bash tmux
```

### Arch Linux

```sh
sudo pacman -S tmux
```

### Ubuntu

```sh
sudo apt install tmux
```

---

## TPM

[GitHub – tmux-plugins/tpm](https://github.com/tmux-plugins/tpm)

### Clone

`~/.tmux/plugins`: where plugins will be installed.

```sh
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

### Plugin configuration

Add following lines inside `~/.tmux.conf`:

```conf
set -g @plugin 'tmux-plugins/tpm'

# third-party plugins and their config go here

# make sure this line is at bottom of file
run -b '~/.tmux/plugins/tpm/tpm'
```

### TPM keybinds

Inside tmux session:

- `prefix + I`: install plugins
- `prefix + U`: update plugins

---

## Local build

Build `tmux` locally from an archive file.

### Prerequisite

```sh
brew install pkgconf libevent ncurses autoconf
```

### Download

Download `tar.gz` from
[GitHub tmux/tmux releases](https://github.com/tmux/tmux/releases).

### Unzip archive

Go to directory where the `tmux-x.x.tar.gz` is at unzip and move into it.

- `-x`: Extract files from the archive.
- `-z`: Decompress using gzip for `.gz` files.
- `-f`: Specifies the file to operate on (next arg is the archive name).

```sh
tar -zxf tmux-3.6b.tar.gz
cd tmux-3.6b
```

### Install

```sh
./configure CPPFLAGS="-I/opt/homebrew/include" LDFLAGS="-L/opt/homebrew/lib" --enable-utf8proc
make && sudo make install
```

You can remove the archive and unzipped files after this.

---

### Uninstall

If you do `sudo make uninstall` at the unzipped archive directory it will prompt
to do the following.

```sh
sudo rm /usr/local/bin/tmux
```
