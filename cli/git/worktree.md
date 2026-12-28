# Worktree

Work on other task when there is uncommitted changes.

## See also

- [Git - worktree](https://git-scm.com/docs/git-worktree)

## Table of contents

- [List worktrees](#list-worktrees)
- [Create worktree](#create-worktree)
- [Merge changes](#merge-changes)
- [Remove worktree](#remove-worktree)
- [Prune](#prune)

---

## List worktrees

```sh
git worktree list
```

---

## Create worktree

- Add worktree with branch named after the worktree

```sh
git worktree add ../foo
```

- Create new branch when adding worktree

```sh
git worktree add ../bar -b feature/bar
```

- Add worktree using existing branch

```sh
git worktree add ../baz feature/baz
```

- Create worktree with new branch which tracks specified remote branch

```sh
git fetch origin
git worktree add ../hello -b hello origin/hello
```

`cd` into newly created worktree and work as regular repository.

> [!NOTE]
> Different worktrees cannot check out the same branch simultaneously.

---

## Merge changes

1. Navigate back to the original worktree.
2. `merge` or `rebase` commits from worktree as regular branch.

---

## Remove worktree

```sh
git worktree remove ../foo

# Delete branch afterward
git branch -d foo
```

---

## Prune

When worktree directory is removed with `rm -rf` instead of
`git worktree remove`.

Remove stale worktree metadata:

```sh
git worktree prune
```
