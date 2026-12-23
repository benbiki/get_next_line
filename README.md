*This project has been created as part of the 42 curriculum by benbiki.*

# Get Next Line

## Description

**Get Next Line (GNL)** is a C project that implements a function capable of reading from a file descriptor and returning one line at a time.

The returned line includes the terminating `\n` when one is present. If the final line reaches end-of-file without a newline, the function returns its remaining content without adding a newline.

The function returns `NULL` when there is no more content to read or when an error occurs.

This project focuses on file descriptors, the `read()` system call, dynamic memory allocation, string manipulation, and static variables.

## Project Structure

```text
get_next_line/
│
├── docs/
│   └── Get Next Line.pdf
│
├── get_next_line.c
├── get_next_line.h
├── get_next_line_utils.c
│
├── get_next_line_bonus.c
├── get_next_line_bonus.h
├── get_next_line_utils_bonus.c
│
├── .gitignore
└── README.md
```

## Mandatory Part

The mandatory implementation consists of three files:

| File | Description |
|---|---|
| `get_next_line.c` | Main Get Next Line implementation |
| `get_next_line.h` | Function prototypes, includes, and `BUFFER_SIZE` definition |
| `get_next_line_utils.c` | Local helper functions used by Get Next Line |

### Compilation

Compile the mandatory source files with:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
-c get_next_line.c get_next_line_utils.c
```

`BUFFER_SIZE` can be changed at compilation time. When no value is supplied, the default definition in the header is used.

## Bonus Part

The bonus implementation extends Get Next Line to support multiple file descriptors simultaneously.

Each file descriptor maintains its own stash, allowing calls to alternate between different descriptors without mixing their data or losing their reading positions.

The bonus implementation consists of:

| File | Description |
|---|---|
| `get_next_line_bonus.c` | Bonus implementation |
| `get_next_line_bonus.h` | Bonus header |
| `get_next_line_utils_bonus.c` | Bonus helper functions |

### Bonus Compilation

Compile the bonus source files independently:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
-c get_next_line_bonus.c get_next_line_utils_bonus.c
```

The mandatory and bonus implementations must be compiled separately because they contain functions with the same names.

## Algorithm

The mandatory implementation uses a static `stash` pointer to preserve unread characters between function calls.

The algorithm follows these steps:

1. **Initialize the stash:** On the first call, the static stash is `NULL`. An empty string is created to store incoming data.

2. **Read from the file descriptor:** `read_from_fd()` reads chunks of up to `BUFFER_SIZE` bytes into a temporary buffer. Reading continues until a newline is found, end-of-file is reached, or an error occurs.

3. **Append the new data:** Each chunk is joined to the current stash. The newly allocated string becomes the updated stash, and the previous allocation is freed.

4. **Extract one line:** `extract_line()` searches for the first newline. If found, it allocates and copies the characters up to and including that newline. If no newline exists, it copies the remaining content.

5. **Keep the remainder:** `update_stash()` removes the returned line from the stash. If unread characters remain, they are duplicated and preserved for the next call. Otherwise, the stash is freed and reset to `NULL`.

6. **Return the line:** `get_next_line()` returns the newly allocated line. The caller is responsible for freeing it.

This approach does not read the entire file at once. It reads only as much data as necessary to obtain a line, while preserving any additional data already read.

## Allowed Functions and Constraints

The implementation uses the following external functions:

- `read()`
- `malloc()`
- `free()`

String and memory manipulation helpers are implemented locally in the project utility files.

The implementation must not use:

- Libft.
- `lseek()`.
- Global variables.

Compilation must succeed with:

```bash
-Wall -Wextra -Werror
```

## Local Testing

The following `main()` is intended only for local testing. It is not part of the project submission.

Save it temporarily as `main.c`:

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int	main(int argc, char **argv)
{
	int		fd;
	char	*line;

	if (argc != 2)
		return (1);
	fd = open(argv[1], O_RDONLY);
	if (fd < 0)
		return (1);
	line = get_next_line(fd);
	while (line)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

Compile:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
main.c get_next_line.c get_next_line_utils.c -o gnl_test
```

Run:

```bash
./gnl_test test.txt
```

## Learning Objectives

Through this project, I developed my understanding of:

- File descriptors and file reading.
- The `read()` system call.
- Static variables and data persistence.
- Dynamic memory allocation and deallocation.
- String manipulation.
- Buffer management.
- Handling end-of-file and reading errors.
- Supporting multiple file descriptors.

## Resources

- Get Next Line subject provided by 42.
- `man 2 read`
- `man 2 open`
- `man 3 malloc`
- `man 3 free`

## AI Usage

AI tools were used as learning support to understand the Get Next Line algorithm, clarify C concepts related to file descriptors and dynamic memory, and review technical explanations.

Implementation decisions and code are reviewed and adapted as part of the learning process.