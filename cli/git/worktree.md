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

```sh
# Add worktree with branch named after the worktree
git worktree add ../foo

# Add worktree using existing branch
git worktree add ../baz feature/baz

# Create new branch when adding worktree
git worktree add ../bar -b feature/bar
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
