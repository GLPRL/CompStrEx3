# CompStrEx3: Pstring library in x86-64 assembly

Assignment 3 of the Computer Structure course (Bar-Ilan University, 2022). A small string library written in x86-64 assembly (AT&T syntax) for a length-prefixed string type, called from C.

```c
typedef struct {
    char len;
    char str[255];
} Pstring;
```

## What it practises

- Calling C functions (`scanf`, `printf`) from assembly, following the System V ABI
- Stack frames and allocating local buffers on the stack
- A jump table for the menu (`func_select.s`)

## Menu

The program reads two strings, then an option number:

| Option | Function | Effect |
|---|---|---|
| 31 | `pstrlen` | Prints the length of both strings |
| 32, 33 | `replaceChar` | Replaces a character with another in both strings |
| 35 | `pstrijcpy` | Copies `src[i..j]` into `dst[i..j]` |
| 36 | `swapCase` | Swaps upper and lower case |
| 37 | `pstrijcmp` | Compares `s1[i..j]` with `s2[i..j]` |

Any other option prints `invalid option!`.

## Files

- `run_main.s`: reads the input and calls the menu
- `func_select.s`: the jump table
- `pstring.s`: the library functions
- `pstring.h`: the C interface
- `main.c`: entry point

## Build and run

On x86-64 Linux:

```bash
make
./a.out
```
