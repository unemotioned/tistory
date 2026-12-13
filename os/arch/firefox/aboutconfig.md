# About config

Configure advanced settings.

## Table of contents

- [Advanced settings](#advanced-settings)
- [Open tabs in background](#open-tabs-in-background)
- [Disable fullscreen notification](#disable-fullscreen-notification)
- [Disable menubar](#disable-menubar)
- [Set to default](#set-to-default)
- [See also](#see-also)

---

## Advanced settings

Enter the following in the URL field:

```text
about:config
```

---

## Open tabs in background

Middle clicking items in the bookmark while staying in current tab.

Search:

```text
browser.tabs.loadBookmarksInBackground
```

Set it to `true`.

## Disable fullscreen notification

Turn off full screen notification.

Search:

```text
full-screen-api.warning.timeout
```

Set it to `0`.

## Disable menubar

Disable the `Alt` key from toggling the menubar.

Search:

```text
ui.key.menuAccessKeyFocuses
```

Set it to `false`.

---

## Set to default

Default browser in Hyprland.

```sh
# get current default browser
xdg-settings get default-web-browser

# set default browser to firefox
xdg-settings set default-web-browser firefox.desktop
```

---

## See also

[firefox/betterfox.md](./betterfox.md)
