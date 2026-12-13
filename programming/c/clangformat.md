# ClangFormat

Formatter for C and C++.

**My Style**:

- Indent Style: `Space`
- Indent Width: `4`
- Column Limit: `80`
- Opening Brace: `Same Line`
- Pointer Alignment: `Right`

## See also

- [LLVM ClangFormatStyleOptions](https://clang.llvm.org/docs/ClangFormatStyleOptions.html)

---

## Configuration

Inside `.clang-format`:

```yaml
---
BasedOnStyle: LLVM
UseTab: Never
IndentWidth: 4
ColumnLimit: 80

# args and params one per line when exceeds col limit
AllowAllArgumentsOnNextLine: false
PackArguments:
  BinPack: OnePerLine
AllowAllParametersOfDeclarationOnNextLine: false
PackParameters:
  BinPack: OnePerLine

AllowShortFunctionsOnASingleLine: None

BreakAfterAttributes: Always
BreakBeforeBraces: Attach # opening braces always on same line

# discourage break after return type
BreakAfterReturnType: Automatic
PenaltyReturnTypeOnItsOwnLine: 1048576 # 1024 ^ 2

PointerAlignment: Right
```

---

## Format files

Format file and write directly:

- `-i` (in-place)

```sh
clang-format -i *.c
```

Format using nearest `.clang-format` file:

```sh
clang-format -i --style=file *.cpp
```

### Recursively

#### Find

```sh
find . -type f \( -name "*.cpp" -o -name "*.h" -o -name "*.hpp" \) -exec clang-format -i --style=file {} +
```

- `find .`: recursively search from current dir
- `-type f`: only matches files
- `-name`: match by file extensions
- `-o`: logical **OR**
- `{} +`: process multiple files per invocation for efficiency

#### FD

```sh
fd -t f -e cpp -e h -e hpp -X clang-format -i --style=file
```

- `fd`: faster than `find`
- `-t f`: only files
- `-e cpp -e hpp -e h`: filter extensions
- `-X`: execute in batch
