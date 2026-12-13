# GPGME error

Pacman could not find or process valid GPG because of the following possible
reasons:

- corrupted pacman keyring
- corrupted package database
- problematic mirror

---

## Symptom

After running `sudo pacman -Syu` or similar commands:

```sh
...
error: GPGME error: No data
...
```

---

## Back-up mirrorlist

```sh
sudo mv /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.bak
```

## Remove stored secrets

```sh
sudo rm -rf /etc/pacman.d/gnupg
sudo rm -R /var/lib/pacman/sync
```

## Re-generate keys

Initialize and re-generate the trust roots:

```sh
sudo pacman-key --init
sudo pacman-key --populate
```

## Update Pacman

```sh
sudo pacman -Syyu
```
