# Custom _printf implementation

## Description
`_printf` is a simplified version of the C `printf` function. It writes
formatted output to stdout and returns the number of characters printed.

| Specifier | Output |
|-----------|--------|
| `%c` | a character |
| `%s` | a string (`(null)` for a NULL pointer) |
| `%%` | a percent sign |
| `%d`, `%i` | a signed integer |

## Files
- `main.h`: prototypes and the `spec_t` struct
- `_printf.c`: reads the format string and picks a handler
- `handlers.c`: one function for each specifier
- `_putchar.c`: writes one character

## Compilation
```bash
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 -Wno-format *.c
```
The repository has no `main` function, so add your own test file first.

## Usage and example
```c
#include "main.h"

int main(void)
{
	_printf("%s is %d%%\n", "Score", 100);
	return (0);
}
```
Output: `Score is 100%`

## Requirements and constraints
- Uses `write`, `va_start`, `va_arg` and `va_end`
- No flags, field width, precision or length modifiers

## Known limitations
- `write` errors are not fully handled, so the returned count can be wrong
- The `va_list` is passed by value to the handlers and then reused, which
  is not portable and can fail with several arguments
- An unsupported specifier such as `%ld` consumes no argument, which can
  break the arguments after it

## Testing notes
Compare the output and return value of `_printf` with `printf`, including
NULL strings, `0`, negative numbers, `INT_MIN` and a format ending in `%`.

## Authors and contributions
- 1xfadwa: `_printf` implementation, code analysis, blog post, AI review
- iscopel (Lamar): error handling analysis
