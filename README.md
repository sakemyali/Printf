# ft_printf

A rewrite of `printf` for `%c %s %p %d %i %u %x %X %%`, built as the static library `libftprintf.a`.

![ft_printf next to glibc printf on the same format strings, printing the same text and returning the same counts](assets/demo.gif)

## Example

```c
const char	*fmt = "%c %s %d %i %u %x %X %p %%\n";

int a = printf(fmt, 'A', "text", -42, INT_MIN, UINT_MAX, 255, 0xBEEF, &a);
fflush(stdout);
int b = ft_printf(fmt, 'A', "text", -42, INT_MIN, UINT_MAX, 255, 0xBEEF, &a);
printf("returned %d and %d\n", a, b);
```

```
A text -42 -2147483648 4294967295 ff BEEF 0x7ffd003a9848 %
A text -42 -2147483648 4294967295 ff BEEF 0x7ffd003a9848 %
returned 59 and 59
```

## How it works

- `parsing` walks the format once. Plain characters go out with one `write` each; at a `%`, the next character picks a printer in `getformattype` and the index moves on by two.
- Printers count the bytes they mean to print, and `ft_printf` casts the sum to `int`. Write failures are handled unevenly: the long-string loop in `ft_putstr` stops on a failed write without reporting it, most printers ignore failures, and `%x` of zero can pass a failed write through as -1. `%d` and `%i` print through a `long`, so `INT_MIN` works, and count with `nbrlen`; `%u` prints its digits recursively and counts them on the way back.
- `%x`, `%X` and `%p` share `char_to_hex`, which takes 4 bits at a time into a 16-byte buffer and prints it in reverse. `%p` adds `0x`.
- `NULL` prints as `(null)` for `%s` and `(nil)` for `%p`, the same as glibc (second pair of lines in the picture).
- An unknown conversion prints nothing and adds 0, a lone `%` at the end of the format stops the output, and `ft_printf(NULL)` returns 0.
- Output goes straight to fd 1 with no buffer, which is why the example calls `fflush(stdout)` before mixing it with `printf`.

## Build

Put the example in a `main` function in `main.c`, with `<stdio.h>`, `<limits.h>` and `"ft_printf.h"` included.

```sh
make
cc -Wall -Wextra -Werror main.c libftprintf.a
```

## Platform note

Works on x86-64 Linux, not on arm64 macOS. `getformattype` passes the `va_list` by value to each printer. On x86-64 that hands over a pointer to the caller's list; on arm64 macOS each printer gets its own copy, so `ft_printf("%d %d %d\n", 1, 2, 3)` prints `1 1 1`, and a `%s` after another conversion can crash when the reused argument is not a valid string pointer.
