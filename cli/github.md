# GitHub CLI

Interact with GitHub from terminal.

## Table of contents

- [Installation](#installation)
- [Authenticate](#authenticate)
- [Clone](#clone)
- [Create repository](#create-repository)
- [Open remote](#open-remote)

---

## Installation

From AUR:

```sh
yay -S github-cli

# check installed
gh --version
```

---

## Authenticate

```sh
gh auth login
```

---

## Clone

```sh
gh repo clone <owner>/<repo>
```

From your repository without user name:

```sh
gh repo clone <repo>
```

---

## Create repository

Create GitHub repository from local Git repository with at least one commit
history.

```sh
gh repo create <repo-name> --source=. --public --push
```

- `--source=.`: current directory
- `--private` or `--public`
- `--push`: push local code immediately

---

## Open remote

Open repository page on GitHub.

```sh
gh browse
```
