# Submodule

Git repository inside git repository.

## See also

- [Git - Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)

## Table of contents

- [Clone repository with submodules](#clone-repository-with-submodules)
- [Check status](#check-status)
- [Update submodules](#update-submodules)
- [Add submodules](#add-submodules)
- [Remove submodules](#remove-submodules)
- [Work on submodules](#work-on-submodules)
- [Manage multiple submodules](#manage-multiple-submodules)
- [Fix corrupt submodules](#fix-corrupt-submodules)

---

## Clone repository with submodules

```sh
git clone --recurse-submodule <repository-url>
```

With `Github-cli`:

```sh
gh repo clone <repository-url> -- --recurse-submodule
```

Get submodules after cloning repository:

```sh
git submodule update --init --recursive
```

---

## Check status

```sh
git submodule status
```

---

## Update submodules

Update to the commit recorded by the parent repository:

```sh
git submodule update --init --recursive
```

To their latest remote commits:

```sh
git submodule update --remote --recursive
```

> [!NOTE]
> This can change the commits referenced by parent directory.

---

## Add submodules

<!-- TODO: Doc add submodules -->

---

## Remove submodules

<!-- TODO: Doc remove submodules -->

---

## Work on submodules

<!-- TODO: Doc work on submodules -->

---

## Manage multiple submodules

<!-- TODO: Doc manage multiple submodules -->

---

## Fix corrupt submodules

Uninitialize all submodules:

```sh
git submodule deinit -f --all
```

- `-f`: even if there's local changes

And synchronize again:

```sh
# sync urls
git submodule sync --recursive

# init and restore
git submodule update --init --recursive
```
