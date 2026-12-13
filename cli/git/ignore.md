# Ignore

Different ways to ignore directories.

---

## Directory and contents

Cannot re-include file or directory under it.

```gitignore
.vscode/
```

---

## Direct children

Can re-include file and directory under it.

```gitignore
.idea/*
!.idea/dictionaries/project.xml
```

---

## Recursive contents

Can re-include file under it but not directory.

```gitignore
.vscode/**
!.vscode/settings.json
```
