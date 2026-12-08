# Upstream

How to keep my forked repository up to date with the original repository.

---

## Check remotes

```sh
git remote -v
```

---

## Add upstream

```sh
git remote add upstream <repository-url>.git
```

---

## Upstream flow

Fetch changes from original repository:

```sh
git fetch upstream
```

Update local:

```sh
git rebase upstream/main # or master
```

Push to remote of my forked repository:

```sh
git push origin main
```

Now you can create pull request.
