# Reflector

Mirror list manager.

## See also

- [ArchWiki – Reflector](https://wiki.archlinux.org/title/Reflector)

## Table of contents

- [Installation](#installation)
- [Update mirror list](#update-mirror-list)
- [Timer](#timer)
  - [Add schedule](#add-schedule)
  - [Check schedule](#check-schedule)
  - [Validate timer](#validate-timer)
  - [Edit arguments](#edit-arguments)

---

## Installation

```sh
sudo pacman -Syu reflector
```

```sh
reflector --version
```

---

## Update mirror list

```sh
sudo reflector \
    --save /etc/pacman.d/mirrorlist \
    --protocol https \
    --country KR,JP \
    --latest 10 \
    --sort rate \
    --verbose
```

- `--sort rate`: sort by download speed

---

## Timer

### Add schedule

```sh
sudo systemctl edit reflector.timer
```

Add:

```text
[Timer]
OnCalendar=
OnCalendar=weekly
OnBootSec=15min
RandomizedDelaySec=0
Persistent=false
```

- sort mirrors weekly
- 15 minutes after boot

> [!TIP]
> Clear existing `OnCalendar` entries with `OnCalendar=`.

Apply timer:

```sh
sudo systemctl daemon-reload
sudo systemctl enable reflector.timer
sudo systemctl restart reflector.timer
```

### Check schedule

```sh
systemctl list-timers reflector.timer
```

### Validate timer

```sh
sudo systemd-analyze verify reflector.timer
```

- No output means nothing wrong.

### Edit arguments

Reflector arguments to run on scheduled time.

Edit arguments inside `/etc/xdg/reflector/reflector.conf` to match command from
[Update Mirror List](#update-mirror-list).
