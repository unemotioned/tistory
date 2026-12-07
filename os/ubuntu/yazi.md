# Yazi

Terminal file explorer written in rust.

## Reference

- [yazi - installation - debian](https://yazi-rs.github.io/docs/installation#debian)

## Table of Contents

- [Prerequisite](#prerequisite)
- [Build](#build)
- [Theme](#theme)
- [Update](#update)
- [Uninstall](#uninstall)

---

## Prerequisite

Install dependencies:

```sh
sudo apt install ffmpeg 7zip jq poppler-utils fd-find ripgrep zoxide imagemagick build-essential
```

Install cargo:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup default stable
```

---

## Build

```sh
git clone https://github.com/sxyazi/yazi.git
cd yazi
cargo build --release --locked
```

Move `yazi` and `ya` files to `$PATH`:

```sh
sudo mv target/release/yazi target/release/ya /usr/local/bin/
```

---

## Theme

Add the tokyonight theme with the Yazi package manager `ya`:

```sh
ya pkg add BennyOe/tokyo-night
```

This will create `flavors/` under the Yazi config directory. You only need
`flavors.toml` and `tmtheme.xml` files.

Under `~/.config/yazi`, add a `theme.toml` file, inside:

```toml
[flavor]
use = "tokyo-night"
# For Yazi 0.4 and above
dark = "tokyo-night"
```

---

## Update

1. Pull the latest update.
2. Update `cargo`.
3. Build with `cargo`.
4. Move `yazi` and `ya` to `$PATH`.

---

## Uninstall

Remove the `yazi` and `ya` files under `$PATH`:

```sh
sudo rm /usr/local/bin/yazi /usr/local/bin/ya
```

Then remove the cloned repo.
