# Custom _printf implementation

`_printf` is a small re-implementation of the C standard library `printf` function, written in C for the Holberton School printf project. It reads a format string, converts the matching arguments, and writes the result to standard output.

## Description

```c
int _printf(const char *format, ...);
```

- Writes the output to standard output (file descriptor 1).
- Returns the number of characters printed, not counting the terminating null byte.
- Returns -1 if `format` is `NULL`, or if the format string ends with a single `%`.

## Supported conversion specifiers

| Specifier | Prints |
| --- | --- |
| `%c` | A single character |
| `%s` | A string. A `NULL` pointer prints `(null)` |
| `%%` | A literal percent sign |
| `%d` | A signed decimal integer |
| `%i` | A signed decimal integer (same as `%d`) |

Any other character after `%` (for example `%q`) is printed as is, so `%q` prints `%q`. It does not consume an argument.

Flags, field width, precision and length modifiers (such as `%5d`, `%-3d`, `%.2s`, `%ld`) are not supported.

## Files

| File | Purpose |
| --- | --- |
| `main.h` | Header: system includes, the `spec_t` struct, and all prototypes |
| `_printf.c` | `_printf` (format parsing and output count) and `get_handler` (specifier lookup) |
| `handlers.c` | One handler per conversion: `print_char`, `print_string`, `print_percent`, `print_int` |
| `_putchar.c` | `_putchar`: writes one byte with `write(1, &c, 1)` |

### How it works

1. `_printf` walks through the format string one character at a time.
2. A normal character is written directly with `_putchar`.
3. After a `%`, `get_handler` looks up the next character in a table of `spec_t` entries (a specifier and a function pointer).
4. The chosen handler reads its argument with `va_arg` and prints it.
5. The number of printed characters is added up and returned.

To add a new specifier, write a handler with the signature `int handler(va_list args)`, declare it in `main.h`, and add a row to the table in `get_handler`.

## Requirements

- Linux with `gcc` (developed for Ubuntu).
- Compiled with `-Wall -Werror -Wextra -pedantic -std=gnu89`.
- The code uses only `write` and the `stdarg.h` macros (`va_start`, `va_arg`, `va_end`). It does not use the standard `printf` family and does not allocate memory.

## Compilation

The repository does not include a `main.c`. Write your own test file, then compile it together with the source files:

```bash
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 main.c _printf.c _putchar.c handlers.c -o printf_test
./printf_test
```

## Usage

```c
#include "main.h"

int main(void)
{
	int len;

	len = _printf("Char: %c, String: %s\n", 'A', "Holberton");
	len = _printf("Numbers: %d %i\n", 98, -1024);
	return (0);
}
```

Output:

```
Char: A, String: Holberton
Numbers: 98 -1024
```

## Examples

| Call | Output | Return value |
| --- | --- | --- |
| `_printf("Char: %c, String: %s\n", 'A', "Holberton")` | `Char: A, String: Holberton` | 27 |
| `_printf("Numbers: %d %i\n", 98, -1024)` | `Numbers: 98 -1024` | 18 |
| `_printf("INT_MIN: %d\n", INT_MIN)` | `INT_MIN: -2147483648` | 21 |
| `_printf("%s\|%%\|%q\n", NULL)` | `(null)\|%\|%q` | 12 |
| `_printf("Hello %")` | `Hello ` | -1 |
| `_printf(NULL)` | nothing | -1 |

## Testing notes

- Run each example above and compare the output and return value with the table.
- Compare results with the standard `printf` for the supported specifiers.
- Test the edge cases: `INT_MIN`, `0`, a `NULL` string, an empty string, an unknown specifier, a trailing `%`, and a `NULL` format.
- Do not mix `_printf` and the standard `printf` in one program that writes to a pipe or file. `_printf` writes immediately, while `printf` is buffered, so the output can appear in a different order.

## Known limitations

These come from the AI-assisted code review in this repository (see below).

- **`va_list` is passed by value to the handlers** and then used again by `_printf`. The C standard (C11 section 7.16) leaves that `va_list` indeterminate, so formats with two or more arguments are undefined behavior. It works on x86-64 but fails on 32-bit builds (for example, `%d %d %d` with 1, 2, 3 printed `1 1 1` in a `gcc -m32` build).
- **An unsupported specifier consumes no argument.** For example, in `_printf("%ld %s", 5L, "x")` the `%s` reads the wrong argument and the program can crash.
- **Write errors are not reported correctly.** The return value of `write` is not checked everywhere, so the returned count can be wrong when output fails.
- **No output buffer.** Every character is sent with its own `write` call, which is slow for long output.
- **Partial output before an error.** A format ending in a single `%` prints the text before it and then returns -1.

## AI code review documents

This repository also contains the AI-assisted review of this code. The source code itself was not changed during the review.

| File | Content |
| --- | --- |
| `ANALYSIS.md` | Codebase analysis, focus area, the prompts, and the critique of the AI feedback |
| `AI_REVIEW_CHATGPT.md` | Full ChatGPT review response |
| `POST.md` | Blog post about the review |
| `ANALYSIS_LAMAR.md` | Teammate's individual analysis (focus area 5: error handling) |
