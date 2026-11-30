# Secure shell

Create ssh key and add it to github to work on private repositories.

## Table of contents

- [Generate key](#generate-key)
- [Start agent](#start-agent)
- [Configure ssh](#configure-ssh)
- [Add key to agent](#add-key-to-agent)
- [Get public key](#get-public-key)
- [Confirm connection](#confirm-connection)

---

## Generate key

```sh
ssh-keygen -t ed25519 -C "<your@email.com>"
```

- `ed25519` algorithm: recommended for security and performance

- Prompts:
  - `Enter a file in which to save the key`: **Enter** to use default path
  - `Enter passphrase (empty for no passphrase)`: **Enter** to skip

---

## Start agent

Agent keeps the key unlocked so you don't have to enter passphrase every time.

macOS, Linux:

```sh
eval "$(ssh-agent -s)"
```

Windows:

```ps1
Get-Service ssh-agent

Start-Service -Name ssh-agent
```

---

## Configure ssh

Inside `~/.ssh/config`:

```config
Host *
  AddKeysToAgent yes
  IdentityFile ~/.ssh/id_ed25519
```

- automatically add ssh keys to agent
- correct key will be used by default

---

## Add key to agent

To make sure ssh key is loaded:

```sh
ssh-add ~/.ssh/id_ed25519
```

---

## Get public key

```sh
cat ~/.ssh/id_ed25519.pub
```

Copy and add public key to github account:
[GitHub SSH Key Settings](https://github.com/settings/keys)

> [!IMPORTANT]
> Make sure there is no trailing spaces.

---

## Confirm connection

```sh
ssh -T git@github.com
```

Type: `yes`

Output:

```text
Hi <user-name>! You've successfully ...
```
