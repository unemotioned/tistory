# Dock

Quality of life improvements for macOS dock.

---

## Popout speed

- Popout speed to 0 second delay
- Hide animation speed to 0.1 second
- Restart dock

```sh
defaults write com.apple.dock autohide-delay -int 0
defaults write com.apple.dock autohide-time-modifier -float 0.1
killall Dock
```

### Reset popout speed

Pass default values:

```sh
defaults delete com.apple.dock autohide-delay
defaults delete com.apple.dock autohide-time-modifier
killall Dock
```

---

## Create transparent spacer

```sh
defaults write com.apple.dock persistent-apps -array-add '{"tile-type"="small-spacer-tile";}'
killall Dock
```

---

## Reset dock

Completely reset the dock.

```sh
defaults delete com.apple.dock
killall Dock
```
