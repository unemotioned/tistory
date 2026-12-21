# Prettier

Formatter for HTML, CSS, JavaScript, Markdown, JSON ETC.

## See also

- [prettier.io](https://prettier.io/)

---

## Configuration

- 4-space indent
- prefer single quote

Inside `.prettierrc`:

```json
{
  "tabWidth": 4,
  "singleQuote": true
}
```

[Prettier – Overrides](https://prettier.io/docs/configuration#configuration-overrides)
for specific files:

```json
{
  "overrides": [
    {
      "files": ["*.js", "*.mjs", "*.cjs"],
      "options": {
        "tabWidth": 4,
        "singleQuote": true
      }
    }
  ]
}
```

---

### Format files

Recursively format every file. Follow `.prettierrc` if it exists.

```sh
npx prettier --write .
```
