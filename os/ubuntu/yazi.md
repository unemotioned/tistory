# Yazi

Terminal file explorer written in rust.

## See also

- [Yazi – Installation](https://yazi-rs.github.io/docs/installation/)
- [Yazi – Installation APT](https://yazi-rs.github.io/docs/installation/#apt)

---

## Dependencies

### Required

```sh
sudo apt install file
```

### Optional

```sh
sudo apt install 7zip fd-find ffmpeg fzf jq poppler-utils ripgrep zoxide
```

---

## Installation

```sh
curl -fsSL https://yazi-rs.github.io/builds/yazi-keyring.gpg | sudo tee /usr/share/keyrings/yazi-keyring.gpg >/dev/null

echo 'deb [signed-by=/usr/share/keyrings/yazi-keyring.gpg] https://yazi-rs.github.io/builds/ stable main' | sudo tee /etc/apt/sources.list.d/yazi.list >/dev/null

sudo apt update && sudo apt install yazi
```

- `curl ...`: download and save GPG key
- `echo ...`: add yazi's repository by adding APT repository config file
