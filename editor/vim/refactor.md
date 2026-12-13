# Refactor

Refactoring without plugins.

## See also

[YouTube – 3 Levels of Vim Refactoring - typecraft](https://www.youtube.com/watch?v=oQB8lYUZtrY)

---

## Find RegEx from file types

```sh
:vimgrep /kr.or.iei/ `find . -type f`
```

## Open quick-fix list

```sh
:copen
```

## Edit quick-fix list with substitute

```sh
:cdo %s/kr.or.iei/com.unemotioned/gc
```

- `cdo`: inside QFlist
- `%s/.../.../`: substitute that into this
- `gc`: **globally** (every occurrence on same line), **confirmation** (requires
  consent)
