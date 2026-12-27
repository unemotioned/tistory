# Compiling

Process of compiling.

```text
main.c -> main.i -> main.s -> main.o -> main
```

## Table of contents

- [1. Preprocessor](#1-preprocessor)
- [2. Compiler](#2-compiler)
- [3. Assembler](#3-assembler)
  - [View object code](#view-object-code)
- [4. Linker](#4-linker)

---

## 1. Preprocessor

Produce intermediate file.

```sh
gcc -E main.c -o main.i
```

- `-E`: Preprocess, don't compiling.
- `-o`: Set output file name.

Preprocessor handle line with `#`:

- `#include`: Paste contents of header file.
- `#define`: Expand macro.
- `#if`, `#ifdef`: Keep or remove conditions.

Preprocessor also removes comments.

---

## 2. Compiler

Produce assembly from C or intermediate file:

```sh
gcc -S main.i -o main.s
```

- `-S`: Preprocess and compile, don't assembling.

Compile check syntax and types, optimize code and translate assembly for target
CPU.

---

## 3. Assembler

Produce object (machine code) from intermediate or assembly:

```sh
gcc -c main.s -o main.o
```

- `-c`: Compile and assemble, don't linking

### View object code

```sh
xxd main.o | nvim
```

- `xxd`: make a hex dump or do the reverse

---

## 4. Linker

Link multiple files into single executable:

```sh
gcc main.o other.o -o main
```

- Linker resolves undefined symbols between object files and libraries.
