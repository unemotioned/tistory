# Fuzzy find

Built in fuzzy find.

## See also

- [YouTube – You Might Not Need a Fuzzy Finder - Marco Peluso](https://www.youtube.com/watch?v=eXo7Yo0Uc-w)

---

## Find

Open help document:

```vim
:h find<CR>
```

## Starstar

Fuzzy search file:

```vim
:fin **/foo.md<CR>
```

- `<Tab>` completion is available.

Add downward path:

```vim
:set path+=**
```

> [!NOTE]
> Read `:h starstar` for more.

## Open in split

Open in horizontal split:

```vim
:sfin bar.md<CR>
```

Open in vertical split:

```vim
:vertical sfin baz.md<CR>
```

> [!TIP]
> Alias `vert` is also allowed.
