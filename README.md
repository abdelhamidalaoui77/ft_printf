*This project has been created as part of the 42 curriculum by alamrani.*

# ft_printf

**Because ft_putnbr() and ft_putstr() aren't enough!**

## Description

`ft_printf` is a 42 School project that consists of recreating the standard C library function `printf()`.

The main objective is to understand and implement variadic functions in C while handling different data types and format specifiers.

Throughout this project, I explored several important C programming concepts, including:

- Variadic functions and variable argument handling.
- Formatted output and format string parsing.
- Recursive algorithms and number conversion.
- Memory representation and data types.
- Static library creation and compilation.
- Makefile management and build automation.
- Modular programming and code organization.

The implementation produces a static library called `libftprintf.a`, containing a custom `ft_printf()` function that reproduces the mandatory functionality of the original `printf()`.

## Supported Conversions

| Specifier | Description |
|:---:|---|
| `%c` | Prints a single character. |
| `%s` | Prints a string. |
| `%p` | Prints a pointer address in hexadecimal format. |
| `%d` | Prints a signed decimal integer. |
| `%i` | Prints an integer in decimal format. |
| `%u` | Prints an unsigned decimal integer. |
| `%x` | Prints a hexadecimal number in lowercase. |
| `%X` | Prints a hexadecimal number in uppercase. |
| `%%` | Prints a percent sign. |

**Project scope:** Mandatory part only. Formatting flags, field width, precision and other bonus features are not implemented.

---

## Technical Fundamentals

### 1. Variadic Functions

One of the main concepts introduced by this project is the use of **variadic functions**.

A variadic function is a function that accepts a variable number of arguments. Unlike regular C functions, where the number of parameters is fixed, variadic functions can receive different numbers of arguments depending on the function call.

The `printf()` function is a common example:

```c
printf("Name: %s, Age: %d\n", "Hamid", 23);
printf("Number: %d\n", 42);
printf("Character: %c\n", 'A');
```

The function receives a format string followed by a variable number of arguments.

In C, variadic functions are implemented using the `stdarg.h` header.

#### Understanding stdarg.h

The implementation relies on three main macros:

**`va_list`**

A type used to declare a variable that holds the information necessary to access the additional arguments.

```c
va_list args;
```

**`va_start`**

Initializes the argument list so that the additional arguments can be accessed.

```c
va_start(args, str);
```

The second parameter is the last named parameter of the function, which is `str` in this implementation.

**`va_arg`**

Retrieves the next argument from the argument list using its expected type.

```c
int number = va_arg(args, int);
char *string = va_arg(args, char *);
```

The requested type must match the actual argument type after the default argument promotions.

**`va_end`**

Ends the traversal of the argument list.

```c
va_end(args);
```

#### How it works in ft_printf

Consider the following function call:

```c
ft_printf("Name: %s, Age: %d\n", "Hamid", 23);
```

The format string contains two conversion specifiers:

- `%s` expects a string (`char *`).
- `%d` expects a signed integer (`int`).

The implementation processes the format string character by character. Whenever it encounters a valid conversion specifier, it retrieves the corresponding argument using `va_arg()`.

A simplified example:

```c
va_list args;

va_start(args, str);

char *name = va_arg(args, char *);
int age = va_arg(args, int);

va_end(args);
```

In the actual implementation, argument retrieval is handled dynamically through the `print_check()` function, which dispatches each argument to its corresponding printing function.

#### Behind the scenes: Registers and va_list

An interesting detail is that variadic arguments are not necessarily stored directly on the stack.

On Linux x86-64 systems following the System V AMD64 ABI, function arguments can be passed through registers or memory on the stack.

For example:

- General-purpose registers are used for many integer and pointer arguments.
- Floating-point/vector registers are used for floating-point arguments.
- Additional arguments can be passed through the stack.

The ABI defines an internal representation of `va_list` that includes fields such as:

| Field | Purpose |
|---|---|
| `gp_offset` | Tracks the position in the general-purpose register save area. |
| `fp_offset` | Tracks the position in the floating-point register save area. |
| `overflow_arg_area` | Points to arguments passed through the stack. |
| `reg_save_area` | Points to the saved register argument area. |

These fields are implementation-specific and are not directly accessed by this project.

The important takeaway is that `va_arg()` abstracts this complexity and allows programmers to retrieve arguments without manually managing registers or stack positions.

**Note:** The mandatory `ft_printf` project does not require floating-point conversions, so the implementation does not retrieve floating-point arguments.

### 2. Format String Parsing

The `ft_printf()` function is responsible for parsing the format string and determining what needs to be printed.

It iterates through the string character by character.

When a normal character is encountered, it is printed directly.

When a `%` character is encountered, the implementation checks the following character to identify the requested conversion.

The `is_valid_specifier()` function determines whether the conversion is supported, while `print_check()` dispatches the corresponding argument to its dedicated printing function.

This separation keeps the main function relatively simple and makes the implementation easier to maintain.

### 3. Recursive Number Conversion

Another important concept used in this project is recursion.

Recursion occurs when a function calls itself to solve a problem by breaking it into smaller operations.

This technique is used to print decimal and hexadecimal numbers without relying on the original `printf()` implementation.

#### Decimal conversion

The `print_nbr()` function converts signed integers into their decimal representation.

The algorithm uses division and modulo operations:

- Division by 10 removes the last digit.
- Modulo 10 retrieves the last digit.
- Recursion processes the remaining digits.
- The digits are printed in the correct order when the recursive calls return.

For example, to print `123`:

```text
123 / 10 = 12
12  / 10 = 1
1   / 10 = 0

Digits: 1 -> 2 -> 3
```

Negative numbers are handled by printing the minus sign first and converting the number to a positive `long` value.

Using `long` also allows the implementation to handle the minimum signed integer value without overflowing when negating it.

#### Unsigned conversion

The `print_unsigned()` function follows a similar approach but handles unsigned decimal integers.

It does not need to manage negative values.

#### Hexadecimal conversion

The `print_hex()` function converts numbers into base 16.

It uses:

- Division by 16 to process the remaining digits.
- Modulo 16 to identify the current hexadecimal digit.
- A character lookup table to select the correct representation.

```c
"0123456789abcdef"
"0123456789ABCDEF"
```

An additional parameter determines whether the output should use lowercase or uppercase characters.

### 4. Printing and Return Values

The implementation uses the `write()` system call to send characters directly to standard output.

```c
write(1, &c, 1);
```

The first argument, `1`, represents the standard output file descriptor.

Unlike higher-level functions such as `printf()`, `write()` does not perform formatted output. It simply writes a specified number of bytes to a file descriptor.

Each printing function returns the number of characters successfully written.

The main `ft_printf()` function accumulates these values and returns the total number of characters printed, following the behavior required by the project for supported conversions.

This is important because the return value of the original `printf()` is also the number of characters printed.

---

## Static Libraries and Compilation

A major part of this project is understanding how C source files are compiled and combined into a reusable static library.

### 1. From source code to object files

C compilation generally involves several stages:

1. **Preprocessing:** Handles directives such as `#include` and `#define`.
2. **Compilation:** Translates preprocessed C code into assembly.
3. **Assembly:** Converts assembly instructions into machine code, producing object files.
4. **Linking:** Combines object files and libraries to produce an executable.

In this project, the source files are compiled separately into object files (`.o`).

For example:

```bash
cc -Wall -Wextra -Werror -c ft_printf.c -o ft_printf.o
```

Explanation:

| Option | Meaning |
|---|---|
| `cc` | Invokes the C compiler. |
| `-Wall` | Enables a broad set of compiler warnings. |
| `-Wextra` | Enables additional warnings. |
| `-Werror` | Treats warnings as errors. |
| `-c` | Compiles the source file without performing the linking stage. |
| `-o` | Specifies the output filename. |

The resulting `ft_printf.o` contains compiled machine-code instructions, but it is not an executable by itself.

### 2. Creating a static library with ar

Once all source files have been compiled, the object files are combined into a static library.

This project uses the `ar` command:

```bash
ar rcs libftprintf.a ft_printf.o print_char.o print_str.o print_nbr.o print_hex.o print_ptr.o print_unsigned.o
```

Understanding the options:

| Option | Meaning |
|---|---|
| `r` | Inserts files into the archive or replaces existing members. |
| `c` | Creates the archive if it does not exist. |
| `s` | Creates or updates the archive symbol index. |

The resulting `libftprintf.a` is a static library.

A static library is essentially an archive of object files that can be linked into other programs.

It allows developers to reuse compiled functions without recompiling their original source files every time.

### 3. Linking the library

To use the library in another C program, include the project header and link your source file directly with the generated static library.

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hello, %s!\n", "42");
    ft_printf("Number: %d\n", 1337);
    return (0);
}
```

Compile and link:

```bash
cc main.c libftprintf.a -o program
```

Explanation:

| Element | Meaning |
|---|---|
| `cc` | Invokes the C compiler. |
| `main.c` | The source file containing my test program. |
| `libftprintf.a` | The static library containing your `ft_printf()` implementation. |
| `-o program` | Specifies the name of the generated executable. |

Run the program:
```bash
./program
```


### 4. Understanding the Makefile

A Makefile is used to automate the compilation process.

Instead of manually compiling every source file and creating the archive, the `make` utility reads the Makefile and executes the required commands.

The project Makefile defines:

```makefile
NAME = libftprintf.a
CC = cc
CFLAGS = -Wall -Wextra -Werror

SRC = print_char.c print_str.c print_nbr.c print_hex.c \
      print_ptr.c print_unsigned.c ft_printf.c

OBJ = $(SRC:.c=.o)

HEADER = ft_printf.h
ARCHIVE = ar rcs
```

#### Makefile variables

- `NAME`: Name of the final library.
- `CC`: Compiler used to compile the source files.
- `CFLAGS`: Compilation flags.
- `SRC`: List of source files.
- `OBJ`: Corresponding object files.
- `HEADER`: Header file required by the project.
- `ARCHIVE`: Command used to create the static library.

The expression:

```makefile
OBJ = $(SRC:.c=.o)
```

uses Make's substitution-reference syntax to replace the `.c` extension with `.o`.

#### Makefile rules

**all**

```makefile
all: $(NAME)
```

The default target. It ensures that the library is built.

**Library creation**

```makefile
$(NAME): $(OBJ)
	$(ARCHIVE) $(NAME) $(OBJ)
```

This rule creates the archive after all required object files have been compiled.

**Object compilation**

```makefile
%.o: %.c $(HEADER)
	$(CC) $(CFLAGS) -c $< -o $@
```

This is a pattern rule.

- `$<` represents the first prerequisite, in this case the source file.
- `$@` represents the target, in this case the object file.
- `%.o` and `%.c` represent matching filenames with different extensions.

The header is also a dependency, meaning that changing it triggers recompilation of the affected object files.

**clean**

```makefile
clean:
	rm -f $(OBJ)
```

Removes generated object files.

**fclean**

```makefile
fclean: clean
	rm -f $(NAME)
```

Runs `clean` and removes the generated static library.

**re**

```makefile
re: fclean all
```

Performs a complete rebuild by removing previous generated files and compiling everything again.

**.PHONY**

```makefile
.PHONY: all clean fclean re
```

Declares these targets as command targets rather than actual files. This prevents a file with the same name from interfering with their execution.

---

## Project Structure

```text
ft_printf/
│
├── ft_printf.h
├── ft_printf.c
│
├── print_char.c
├── print_str.c
├── print_nbr.c
├── print_unsigned.c
├── print_hex.c
├── print_ptr.c
│
├── Makefile
└── README.md
```

### Responsibilities

| File | Responsibility |
|---|---|
| `ft_printf.c` | Main function, format parsing and conversion dispatching. |
| `print_char.c` | Character printing. |
| `print_str.c` | String printing. |
| `print_nbr.c` | Signed decimal number printing. |
| `print_unsigned.c` | Unsigned decimal number printing. |
| `print_hex.c` | Hexadecimal number printing. |
| `print_ptr.c` | Pointer address printing. |
| `ft_printf.h` | Function prototypes and required headers. |
| `Makefile` | Compilation and static library creation. |

---

## Instructions

### 1. Clone the repository

```bash
git clone <repository-url>
cd ft_printf
```

### 2. Compile the library

```bash
make
```

This generates:

```text
libftprintf.a
```

### 3. Use the library

Include `ft_printf.h` in your source file and link the generated library:

```bash
cc main.c -L. -lftprintf -o program
```

Execute:

```bash
./program
```

### 4. Available Makefile commands

| Command | Description |
|---|---|
| `make` | Compiles the project and creates the static library. |
| `make all` | Same as `make`. |
| `make clean` | Removes object files. |
| `make fclean` | Removes object files and the static library. |
| `make re` | Rebuilds the project from scratch. |

---

## Testing

The implementation was tested by comparing its output and return values against the original C library `printf()`.

The test cases covered:

- Character and string printing.
- Pointer addresses.
- Signed and unsigned integers.
- Lowercase and uppercase hexadecimal conversions.
- Percent sign conversion.
- Empty strings and NULL arguments.
- Return values and different format strings.

The project successfully passed the Moulinette evaluation and was validated at 1337.

## Resources

### Documentation

- [printf(3) — Linux Manual Page](https://man7.org/linux/man-pages/man3/printf.3.html)
- [stdarg.h — Variable Arguments](https://man7.org/linux/man-pages/man3/stdarg.3.html)
- [write(2) — Linux Manual Page](https://man7.org/linux/man-pages/man2/write.2.html)
- [ar — GNU Binary Utilities](https://sourceware.org/binutils/docs/binutils/ar.html)
- [GNU Make Manual](https://www.gnu.org/software/make/manual/make.html)
- [Va list](https://softwareengineering.stackexchange.com/questions/232838/what-is-the-underlying-mechanism-behind-va-list-and-where-is-it-defined)

### AI Usage

AI assistance was used to help structure and document this README, including explanations of the C concepts and build process.

**Implementation:** [Specify whether AI tools were used during development, and if so, describe the tasks and parts involved.]

---

**Status:** Completed — Mandatory part successfully validated at 1337.