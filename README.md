# ft_printf

![C](https://img.shields.io/badge/C-0d1117?style=flat-square) ![42 cursus](https://img.shields.io/badge/42%20cursus-0d1117?style=flat-square) ![1337](https://img.shields.io/badge/1337-0d1117?style=flat-square)

My own implementation of `printf` from libc — a 42 project about variadic functions.

## Supported conversions

| Conversion | Output |
|:--:|:--|
| `%c` | character |
| `%s` | string |
| `%p` | pointer address in hexadecimal |
| `%d` `%i` | signed decimal integer |
| `%u` | unsigned decimal integer |
| `%x` `%X` | hexadecimal, lower / upper case |
| `%%` | percent sign |

Returns the number of characters printed, like the real `printf`.

## How it works

`ft_printf` walks the format string with `va_list` / `va_arg`, and on each `%` dispatches to a small helper (`ft_putchar`, `ft_putstr`, `ft_putnbr`, `ft_unsigned`, `ft_puthexa`, `ft_puthexau`, `ft_putaddress`) that writes and returns its length.

## Build & use

```bash
make            # builds libftprintf.a
cc main.c libftprintf.a
```

## Author

**Youssef Talai** — [`ytalai`](https://profile.intra.42.fr/users/ytalai) · 1337 Khouribga
