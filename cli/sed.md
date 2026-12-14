# Sed

Parsing and transforming text.

## See also

- [man7.org – sed](https://man7.org/linux/man-pages/man1/sed.1.html)

---

## Substitution

Prints the modified content without actually modifying the file.

```sh
sed 's/old/new' file.txt
```

---

## In-place substitution

Actually modifies the file.

```sh
sed -i 's/old/new' file.txt
```

- `-i (--in-place)`: edit files in place

---

## Delete line

```sh
sed -i '/pattern/d' file.txt
```

> [!NOTE]
> Without the `-i` flag it will print the file's content without modifying the
> file.

---

## Print specific lines

Print lines where substitution happened.

```sh
sed -n 's/old/new' file.txt
```

- `-n (--quiet, --silent)`: suppress automatic printing of pattern space
