# Pacman

How to use the package manager for Arch.

## See also

- [ArchWiki – Pacman](https://wiki.archlinux.org/title/Pacman)

## Table of contents

- [Installation](#installation)
- [Update packages](#update-packages)
- [Remove packages](#remove-packages)
  - [Remove orphaned](#remove-orphaned)
  - [Remove dependencies](#remove-dependencies)
  - [Remove parent package](#remove-parent-package)
- [Search packages](#search-packages)
  - [From database](#from-database)
  - [From installed](#from-installed)
- [Clear cache](#clear-cache)

---

## Installation

```sh
# normal install
sudo pacman -S vim

# without confirmation
sudo pacman -S --noconfirm neovim

# if not already installed
sudo pacman -S --needed emacs
```

---

## Update packages

```sh
# full upgrade (recommended)
sudo pacman -Syu

# force fresh pkg db download
sudo pacman -Syyu
```

> [!TIP]
> Reboot is recommended for upgrades to upply to the system.

Recommended way to install packages:

```sh
sudo pacman -Syu <pkg-name>
```

> [!WARNING]
> Partial upgrade is not recommended.

```sh
sudo pacman -Sy <pkg-name>
```

---

## Remove packages

```sh
# specified package
sudo pacman -R nano

# with dependencies
sudo pacman -Rs nano

# with dependencies and config files
sudo pacman -Rns code
```

### Remove orphaned

List orphaned:

- `Q`: query
- `t`: orphaned packages
- `d`: dependency only
- `q`: quiet output

```sh
pacman -Qtdq
```

- Remove orphaned with queried results:

```sh
sudo pacman -Rns $(pacman -Qtdq)
```

### Remove dependencies

List dependent packages:

```sh
pacman -Qi <pkg-name>
```

### Remove parent package

Remove without dependency check.

```sh
sudo pacman -Rdd <pkg-name>
```

- `-d`: Skip dependency check
- `-dd`: Skip all dependency check

---

## Search packages

### From database

```sh
pacman -Ss <pkg-name>
```

### From installed

```sh
# query every installed packages
pacman -Q

# explicitly installed
pacman -Qe

# dependency only
pacman -Qd
```

---

## Clear cache

```sh
# remove outdated
sudo pacman -Sc

# remove all cached packages
sudo pacman -Scc
```
