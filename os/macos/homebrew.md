# Homebrew

Package manager for macOS.

## See also

- [brew.sh](https://brew.sh/)

## Table of contents

- [Install Homebrew](#install-homebrew)
- [Usage](#usage)
  - [Maintenance](#maintenance)
- [Dependencies](#dependencies)
  - [Reverse dependency](#reverse-dependency)
  - [Remove orphaned packages](#remove-orphaned-packages)
- [Pin package version](#pin-package-version)
  - [Unpin package](#unpin-package)
- [Save installed packages](#save-installed-packages)
- [Tap](#tap)

---

## Install Homebrew

Execute the following command in the terminal:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Add Homebrew to `PATH` (change the user name to yours):

```sh
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/unemotioned/.zprofile
&& eval "$(/opt/homebrew/bin/brew shellenv)"
```

Or copy it from the installation prompt.

Check if installed:

```sh
brew --version
```

---

## Usage

```sh
brew search <pkg>

brew list

brew install <pkg>

brew uninstall <pkg>

# update package index
brew update

# update outdated packages
brew upgrade
```

### Maintenance

```sh
# clear cache
brew cleanup

# check homebrew health
brew doctor
```

---

## Dependencies

Dependencies of package

```sh
brew deps <pkg>

brew deps --tree <pkg>
brew deps --recursive <pkg>
```

### Reverse dependency

Packages that depends on a package.

```sh
brew uses <pkg>
```

### Remove orphaned packages

```sh
brew autoremove --dry-run
brew autoremove
```

---

## Pin package version

Keep `brew upgrade` from updating the package:

```sh
brew pin openjdk@17
```

Show the pinned packages with the `--pinned` flag:

```sh
brew list --pinned
```

Or list outdated packages before `upgrade`:

```sh
brew outdated
```

### Unpin package

```sh
brew unpin openjdk@17
```

---

## Save installed packages

Create a `Brewfile` where the command was executed:

```sh
brew bundle dump
```

To install with a `Brewfile`, run from the `Brewfile` file path:

```sh
brew bundle install
```

---

## Tap

Commands for third-party taps.

### List all taps

```sh
brew tap
```

### Add tap

```sh
brew tap <username>/<repository>
```

### Remove tap

```sh
brew untap <username>/<repository>
```

### Trust tap

````sh
brew trust <username>/<repository>
```w trust <username>/<repository>
````
