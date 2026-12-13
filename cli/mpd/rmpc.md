# RMPC

Music player client written in Rust.

## See also

- [GitHub – mierak/rmpc](https://github.com/mierak/rmpc)

## Table of contents

- [Installation](#installation)
- [Usage](#usage)
  - [Start](#start)
  - [Pause](#pause)
  - [Rescane](#rescane)
- [Keybinds](#keybinds)
  - [Add to queue](#add-to-queue)
  - [Create playlist](#create-playlist)
  - [Reorder playlist](#reorder-playlist)

---

## Installation

```sh
sudo pacman -Syu rmpc
```

---

## Usage

### Start

```sh
rmpc
```

### Pause

```sh
rmpc pause
```

Or kill `mpd` process:

```sh
pkill mpd
```

> [!NOTE]
> You must restart the `mpd` manually after this to listen to this again.

### Rescane

Rescan music library after downloading music or relocating them.

```sh
rmpc rescane
```

---

## Keybinds

### Add to queue

- `a`: Add a song at cursor
- `A`: Add whole playlist

### Create playlist

1. Search song from `Search` tab
2. `Ctrl + S, A`
3. Create new or add to existing one

### Reorder playlist

- Move down

```txt
Shift + J
```

- Move up

```text
Shift + K
```

- Select Multiple:

```text
Space
```
