# SSD Trim

Enable trim to keep ssd healthy.

---

The `fstrim` package is already included in Arch Linux by default.

Enable the service:

```sh
sudo systemctl enable --now fstrim.timer
```

- will trim ssd every once a week

Check the service status:

```sh
systemctl status fstrim.timer
```
