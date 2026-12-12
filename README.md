<h1 align="center">🖨️ ft_printf</h1>

<p align="center">
  <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white">
  <img src="https://img.shields.io/badge/variadic-functions-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/42_mark-100%2F100-success?style=for-the-badge">
</p>

<p align="center">
My own version of <code>printf</code> from the C standard library, packed as a static library <code>libftprintf.a</code> — a 42 project about <b>variadic functions</b>.
</p>

---

## 📑 Table of contents

- [Overview](#-overview)
- [Supported conversions](#-supported-conversions)
- [How it works](#-how-it-works)
- [Helper functions](#-helper-functions)
- [Return value](#-return-value)
- [Examples](#-examples)
- [Project structure](#-project-structure)
- [Getting started](#-getting-started)
- [What I learned](#-what-i-learned)

---

## 🔎 Overview

```c
int ft_printf(const char *format, ...);
```

| | |
|:--|:--|
| Output | Writes to standard output with `write()` (no buffer) |
| Return | Number of characters printed, like `printf` |
| Library | `make` builds `libftprintf.a` with `ar` |
| Reused in | `minitalk` (to print the server PID and errors) |

---

## 🔤 Supported conversions

| Conversion | Argument type | Output | Example |
|:--:|:--|:--|:--|
| `%c` | `int` | one character | `A` |
| `%s` | `char *` | a string, `(null)` for `NULL` | `hello` |
| `%p` | `void *` | address in hex with `0x` | `0x7ffd5e8c` |
| `%d` | `int` | signed decimal | `-42` |
| `%i` | `int` | signed decimal | `42` |
| `%u` | `unsigned int` | unsigned decimal | `4294967295` |
| `%x` | `unsigned int` | hexadecimal lowercase | `ff` |
| `%X` | `unsigned int` | hexadecimal uppercase | `FF` |
| `%%` | — | a percent sign | `%` |

---

## ⚙️ How it works

```
ft_printf("Age: %d, hex: %x\n", 42, 255)
            │
            ▼
   va_start(args, format)
            │
   walk the format string ───────────────┐
            │                            │
   normal char? → ft_putchar            │
   '%'?         → look at next char     │
                   ├ c → ft_putchar(va_arg(args, int))
                   ├ s → ft_putstr(va_arg(args, char *))
                   ├ p → ft_putaddress(va_arg(args, void *))
                   ├ d/i → ft_putnbr(va_arg(args, int))
                   ├ u → ft_unsigned(va_arg(args, unsigned int))
                   ├ x → ft_puthexa(...)
                   ├ X → ft_puthexau(...)
                   └ % → ft_putchar('%')
            │    each helper returns how many chars it wrote
            ▼
   va_end(args) → return the total
```

---

## 🧩 Helper functions

| File | Function | Job |
|:--|:--|:--|
| `ft_printf.c` | `ft_printf` | Parses the format, dispatches with `va_arg`, sums the lengths |
| `ft_putchar.c` | `ft_putchar` | Writes one character |
| `ft_putstr.c` | `ft_putstr` | Writes a string, `(null)` if `NULL` |
| `ft_putnbr.c` | `ft_putnbr` | Signed integers, using a `long` so `INT_MIN` is safe |
| `ft_unsigned.c` | `ft_unsigned` | Unsigned integers |
| `ft_puthexa.c` | `ft_puthexa` | Base 16 with `0123456789abcdef` |
| `ft_puthexau.c` | `ft_puthexau` | Base 16 with `0123456789ABCDEF` |
| `ft_putaddress.c` | `ft_putaddress` | `0x` + the pointer value in hex (`unsigned long`) |

---

## 🔢 Return value

Like the real `printf`, `ft_printf` returns the **number of characters written** — tested against `printf` with the same arguments:

```c
int a = ft_printf("[%c|%s|%d|%u|%x|%X|%%]\n", 'A', "42", -42, 4294967295u, 255, 255);
int b =    printf("[%c|%s|%d|%u|%x|%X|%%]\n", 'A', "42", -42, 4294967295u, 255, 255);
// a == b
```

> One difference: a `NULL` pointer with `%p` prints `0x0` (like macOS), while glibc prints `(nil)`.

---

## 🧪 Examples

```c
ft_printf("Hello %s!\n", "1337");          // Hello 1337!
ft_printf("%d + %i = %d\n", 20, 22, 42);   // 20 + 22 = 42
ft_printf("%u\n", -1);                      // 4294967295
ft_printf("%x %X\n", 48879, 48879);         // beef BEEF
ft_printf("%p\n", &main);                   // 0x55d4c8a1b169
ft_printf("100%%\n");                       // 100%
```

---

## 📂 Project structure

```
ft_printf/
├── Makefile          # builds libftprintf.a
├── ft_printf.h       # prototypes, <stdarg.h>, <unistd.h>
├── ft_printf.c       # format parsing and dispatch
├── ft_putchar.c
├── ft_putstr.c
├── ft_putnbr.c
├── ft_unsigned.c
├── ft_puthexa.c
├── ft_puthexau.c
└── ft_putaddress.c
```

---

## 🚀 Getting started

```bash
git clone git@github.com:YoussefTalai/ft_printf.git
cd ft_printf
make
```

Use it in your program:

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("I am %s, level %d at %s\n", "ytalai", 11, "1337");
    return (0);
}
```

```bash
cc main.c libftprintf.a -o main && ./main
```

| Make rule | Action |
|:--|:--|
| `make` | Build `libftprintf.a` |
| `make clean` | Remove object files |
| `make fclean` | Remove objects and the library |
| `make re` | Rebuild |

---

## 💡 What I learned

- Variadic functions: `va_list`, `va_start`, `va_arg`, `va_end`
- Number base conversion (decimal, hexadecimal)
- Building and linking a static library with `ar`
- Matching the exact behaviour and return value of a standard function

---

## 👤 Author

**Youssef Talai** — [`ytalai`](https://profile.intra.42.fr/users/ytalai) · 1337 Khouribga
