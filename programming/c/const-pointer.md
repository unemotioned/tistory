# Constant and pointer

> _If you change how constantly the constants change constantly then why change
> anything?_
>
> _Because it changes everything_

<p align="center">
  <img src="../../assets/constant-zach.png" alt="constant-zach.png" width="512px"/>
</p>

[YouTube – The day that addition was invented - Zach Star Himself](https://www.youtube.com/watch?v=SYHEdko6RcI)

---

## See also

[YouTube – Constant Pointer VS. Pointer To A Constant](https://www.youtube.com/watch?v=egvGq3WSF9Y)

## Table of contents

- [Const pointer](#const-pointer)
- [Pointer to const](#pointer-to-const)
- [Const pointer to const](#const-pointer-to-const)
  - [Correct way](#correct-way)
- [Summary](#summary)

---

## Const pointer

pointer is constant

- cannot change it to point to something else
- allowed to change dereferenced value

```c
char a = 'a';
char b = 'b';

char *const a_p1 = &a;

a_p1 = &b; // Error

*a_p1 = 'c'; // Valid
```

---

## Pointer to const

cannot change value via the pointer

- allowed to change what it points to
- cannot change dereferenced value

```c
char const *a_p2 = &a;
const char *a_p3 = &a; // same type

a_p2 = &b; // Valid

*a_p2 = 'c'; // Error
```

> [!NOTE]
> Actual object can be modified through other reference.

---

## Const pointer to const

pointer to const must honor its constness

```c
const char x = 'x';
const char y = 'y';
const char z = 'z';

char *x_p = &x; // Warn
x_p = &y;       // Warn
*x_p = 'z';     // Undefined Behavior

const char *y_p = &y;
y_p = &z; // Valid
*y_p = z; // Error
```

- `*x_p = 'z'`: Undefined Behavior
- `y_p`: this is **pointer to const**
  - still can point to other address
  - but not allowed to change dereferenced value

### Correct way

```c
const char *const z_p = &z;
char const *const z_p2 = &z; // same type

z_p = &x; // Error
*z_p = y; // Error
```

- pointer cannot be changed to another address
- dereferenced value cannot change

---

## Summary

| Type                         | Value     | Pointer   |
| ---------------------------- | --------- | --------- |
| `Const Pointer to Non-Const` | Mutable   | Imutable  |
| `Pointer to Const`           | Immutable | Mutable   |
| `Const Pointer to Const`     | Immutable | Immutable |
