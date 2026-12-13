# Fastfetch

System information fetch program.

## See also

- [GitHub – fastfetch-cli/fastfetch](https://github.com/fastfetch-cli/fastfetch)

## Table of contents

- [Installation](#installation)
- [Uninstall](#uninstall)
- [Modules](#modules)
- [Presets](#presets)

---

## Installation

Install latest version by adding PPA (Personal Package Archive).

```sh
# add PPA
sudo add-apt-repository ppa:zhangsongcui3371/fastfetch

sudo apt update

# install
sudo apt install fastfetch

# confirm installation
fastfetch --version
```

---

## Uninstall

```sh
# remove package and config
sudo apt purge fastfetch

# remove PPA
sudo add-apt-repository --remove ppa:zhangsongcui3371/fastfetch

sudo apt update

# confirm uninstallation
which fastfetch
```

---

## Modules

List module:

```sh
fastfetch --list-modules
```

Module format:

```sh
fastfetch --help <module>-format

# example: disk format
fastfetch -h disk-format
```

- Change `<module>` to module names from `--list-modules` all in lower cases.

---

## Presets

```sh
fastfetch --list-presets
```

```sh
fastfetch -c examples/20
fastfetch -c examples/13
fastfetch -c examples/30
```

- `-c`: --config
