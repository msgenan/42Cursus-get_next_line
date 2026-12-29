# get_next_line

A C function that returns the next line of a file each time it is called, whatever the size of its read buffer. The bonus version follows several files at once.

A 42 project by [@msgenan](https://github.com/msgenan).

## What is in it

- `char *get_next_line(int fd)`: the next line with its `\n`, or `NULL` at the end of the file or on an error
- Works on any file descriptor, including standard input
- `BUFFER_SIZE` is chosen when compiling; 1 and 9999 give the same lines
- Bonus: up to 1024 file descriptors can be read in turns without mixing their lines

## Run it

```sh
git clone https://github.com/msgenan/42Cursus-get_next_line.git
cd 42Cursus-get_next_line
```

```c
#include "get_next_line.h"
#include <stdio.h>

int	main(void)
{
	int		fd = open("README.md", O_RDONLY);
	char	*line;

	while ((line = get_next_line(fd)))
	{
		printf("%s", line);
		free(line);
	}
	return (0);
}
```

```sh
cc -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c -o demo && ./demo
```

For the bonus, use the three files that end in `_bonus` instead. The caller frees every line.

## How it works

1. `get_read` reads `BUFFER_SIZE` bytes at a time and joins them to what is already waiting, until there is a `\n` or the file ends.
2. `get_swap` copies the first line out of that text. This is what the caller gets.
3. `get_update` keeps the rest for the next call.

The rest lives in a `static` variable, which is how the function remembers its place between calls. The bonus version keeps an array of them, one per file descriptor.

## Code

```
get_next_line.c              one file at a time
get_next_line_bonus.c        many files at a time
get_next_line_utils*.c       string helpers for each version
```
