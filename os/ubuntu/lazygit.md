# Lazygit

Git TUI wrapper.

## See also

- [github - debian and ubuntu](https://github.com/jesseduffield/lazygit?tab=readme-ov-file#debian-and-ubuntu)
- [github - config](https://github.com/jesseduffield/lazygit/blob/master/docs/Config.md)

---

## Installation

```bash
LAZYGIT_VERSION=$(curl -s "https://api.github.com/repos/jesseduffield/lazygit/releases/latest" | \grep -Po '"tag_name": *"v\K[^"]*')
curl -Lo lazygit.tar.gz "https://github.com/jesseduffield/lazygit/releases/download/v${LAZYGIT_VERSION}/lazygit_${LAZYGIT_VERSION}_Linux_x86_64.tar.gz"
tar xf lazygit.tar.gz lazygit
sudo install lazygit -D -t /usr/local/bin/
```

Remove temporary files after install:

```sh
rm ~/lazygit ~/lazygit.tar.gz
```

---

## Reinstall

Remove `lazygit` at `/usr/local/bin` and run the install scripts again.

```sh
sudo rm /usr/local/bin/lazygit
```
