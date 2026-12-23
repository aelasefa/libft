# Libft

A 1337 / 42 Network C project: a reusable static library implementing selected libc-style functions and additional string, file-descriptor and linked-list utilities.

## Contents

- Character checks and conversions: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`.
- Memory: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`.
- Strings: `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_strmapi`, `ft_striteri`.
- Numeric conversions: `ft_atoi`, `ft_itoa`.
- Output to a file descriptor: `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`.
- Bonus: singly linked-list helpers (`ft_lstnew`, `ft_lstadd_front`, `ft_lstadd_back`, `ft_lstsize`, `ft_lstlast`, `ft_lstdelone`, `ft_lstclear`, `ft_lstiter`, `ft_lstmap`).

## Build and use

Requires a C compiler, GNU-compatible make and ar.

```sh
git clone https://github.com/aelasefa/libft.git
cd libft
make
make bonus  # optional linked-list functions
```

Include `libft.h` in your program and link the resulting `libft.a`:

```c
#include "libft.h"

int main(void)
{
    ft_putendl_fd("Hello from Libft", 1);
    return (0);
}
```

Save the example as `example.c` and run:

```sh
cc -Wall -Wextra -Werror example.c libft.a -o example
./example
```

The build enables `-Wall -Wextra -Werror`. Use `make clean` to remove object files or `make fclean` to remove the library as well.
