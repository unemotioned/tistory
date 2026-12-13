# Formatters

My formatter style:

- `Spaces` for indentation instead of **Tabs**.
- `4-space` indentation width.
- Prefer `single quotes` when supported.

## Table of contents

- [Editorconfig](#editorconfig)
- [Lua](#lua)
- [Shell](#shell)

---

## Editorconfig

Reference: [editorconfig.org](https://editorconfig.org/)

`.editorconfig`:

```editorconfig
root = true

[*]
indent_style = space
indent_size = 4
end_of_line = lf
charset = utf-8
insert_final_newline = true
trim_trailing_whitespace = true

[*.{html,css,md}]
indent_size = 2
```

---

## Lua

Formatter: [GitHub – StyLua](https://github.com/JohnnyMorganz/StyLua)

`.stylua.toml`:

```toml
indent_type = "Spaces"
quote_style = "AutoPreferSingle"
```

### Stylua command

```sh
stylua .
```

---

## Shell

Formatter: [GitHub – shfmt](https://github.com/patrickvane/shfmt)

### Shfmt command

```sh
# follow .editorconfig
shfmt -w .

# 4-space indent
shfmt -w -i 4 .
```
