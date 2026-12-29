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
The repository has no `main` function, so write your own test file (for
example `/tmp/main.c`) and compile it together with the source files:
```bash
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 -I. *.c /tmp/main.c -o /tmp/printf_test
/tmp/printf_test
```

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

| Call | Output | Return value |
|------|--------|--------------|
| `_printf("%c\n", 'A')` | `A` | 2 |
| `_printf("%d and %i\n", 42, -7)` | `42 and -7` | 10 |
| `_printf("%s\n", (char *)NULL)` | `(null)` | 7 |
| `_printf("%q")` | `%q` | 2 |
| `_printf("abc%")` | `abc` | -1 |
| `_printf(NULL)` | nothing | -1 |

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
Compare the output and return value of `_printf` with `printf`. Useful edge
cases: NULL format and string, a trailing `%`, unknown specifiers, `0`,
`INT_MIN`, and a closed stdout (`./a.out >&-`). Keep test files outside the
repository.

## Team collaboration
- Fadwa (1xfadwa): wrote the `_printf` implementation (commit 85c3d27),
  the code analysis, the blog post and the AI review
- Lamar (iscopel): wrote the error handling analysis (`ANALYSIS_LAMAR.md`).
  Parts of this README are adapted from her README.
