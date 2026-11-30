# Lexical Analyzer

A lexical analyser for C source files, written in C. It reads a source file,
splits it into tokens and classifies each token, reporting the line it came
from and flagging malformed input.

## Features

- Classifies reserved data keywords (`int`, `char`, `static`, ...)
- Classifies reserved non-data keywords (`if`, `for`, `return`, ...)
- Detects identifiers and operators
- Reports mismatched or extra characters with line numbers
- Reads any file passed at the prompt

## Build

`test.c` is a deliberately messy **sample input** file, not part of the build,
so compile only the analyser sources:

```bash
gcc main.c functions.c -o lexical_analyzer
```

## Run

```bash
./lexical_analyzer
# Enter the file name with extension: test.c
```

## Project layout

| File | Purpose |
|------|---------|
| `main.c` | prompt and file handling |
| `functions.c` | tokenising and classification |
| `main.h` | shared declarations |
| `test.c` | sample input file |

## Author

Abhiman New
