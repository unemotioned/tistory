# Pull remote branch

When two branches have unrelated commit histories.

---

## List remotes

- List only remotes:

```sh
git branch -r
```

- List local and remote:

```sh
git branch -a
```

## Create and switch

Create and checkout local branch tracking a remote branch:

```sh
git fetch origin # downloads remote changes without affecting locals
git switch -c dev origin/dev # create `dev` branch which tracks `origin/dev` and switch to it
```
