# Advanced package tool

Package manager for debian based linux distributions.

## Table of contents

- [Basic commands](#basic-commands)
  - [Options](#options)
- [Cleanup](#cleanup)
- [Pin version](#pin-version)
- [Fix package](#fix-package)

---

## Basic commands

- Update local package index:

```sh
sudo apt update
```

- Upgrade packages:

```sh
# list outdated packages
apt list --upgradeable

# upgrade outdated packages
sudo apt upgrade <pkg-name>
```

- Search:

```sh
apt search <pkg-name>

# search from cache for faster search
apt-cache search . | fzf

# search from installed packages
sudo apt list --installed | fzf
```

- Install:

```sh
sudo apt install <pkg-name>
```

- Remove:

```sh
sudo apt remove <pkg-name>

# also removes package managed configuration files
sudo apt purge <pkg-name>
```

> [!TIP]
> You can pass multiple arguments to commands such as `install` and `remove`.

### Options

- `--yes` / `-y`: automatic yes to prompts
- `--quiet` / `-q`: quieter output
- `--no-install-recommends` / `--no-install-reco`
- `--reinstall`

---

## Cleanup

- Remove unused dependencies:

```sh
sudo apt autoremove
```

- Clear download cache:

```sh
sudo apt clean
```

---

## Pin version

Keep package from being upgraded.

```sh
sudo apt-mark hold <pkg-name>
```

- Undo hold:

```sh
sudo apt-mark unhold <pkg-name>
```

- List held packages:

```sh
apt-mark showhold
```

---

## Fix package

```sh
# fix broken dependencies
sudo apt install -f

# install or remove packages when necessary
sudo apt full-upgrade -y
```
