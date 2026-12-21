# Minimalist GNU for Windows

Install `g++` and `mingw32-make` to build and run C++ projects.

## See also

- [Visual Studio Code - GCC on Windows](https://code.visualstudio.com/docs/cpp/config-mingw)

## Table of contents

- [Installation](#installation)
- [Add to PATH](#add-to-path)
- [VSCode](#vscode)

---

## Installation

download and install [MSYS2](https://www.msys2.org/)

### Toolchain

From the `MSYS2 UCRT64` terminal:

```sh
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
```

`toolchain` includes the following packages:
[packages.msys2.org](https://packages.msys2.org/groups/mingw-w64-ucrt-x86_64-toolchain)

Check installations:

```sh
gcc --version # c compiler
g++ --version # cpp compiler
mingw32-make --version # make for windows
```

---

## Add to PATH

Add the following directory to the `Path` of the
**system environment variable**.

```sh
C:\msys64\ucrt64\bin
```

---

## VSCode

Install extension [clangd](https://github.com/clangd/vscode-clangd) by LLVM
which installs clangd.

Inside `.vscode/settings.json`:

```json
{
  "clangd.arguments": ["--query-driver=C:/msys64/ucrt64/bin/gcc.exe"]
}
```

Inside `.clangd` add `Compiler` property:

```yaml
CompileFlags:
  Compiler: C:/msys64/ucrt64/bin/gcc.exe
```
