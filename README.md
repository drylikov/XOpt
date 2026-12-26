# XOpt


# XOpt

[![CI](https://github.com/drylikov/XOpt/actions/workflows/ci.yml/badge.svg)](https://github.com/drylikov/XOpt/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![C89](https://img.shields.io/badge/C-C89-blue?logo=c&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey)


> Lightweight ANSI C (C89) command-line options parser supporting GNU-style arguments with clean, minimal semantics.
> Lightweight ANSI C (C89) command-line options parser supporting GNU-style arguments with clean, minimal semantics.

## Features

- Strict ANSI C (`-ansi -pedantic -Wall -Wextra -Werror`) core library
- Supports short (`-i 42`), condensed (`-laF`), and GNU long (`--some-int=42`) flags
- Built-in value parsing for `string`, `int`, `long`, `float`, `double`, and `bool`
- Optional callback handlers per option via `xoptCallback`
- Automatic usage and help text generation via `xopt_autohelp`
- One-shot `XOPT_SIMPLE_PARSE` helper macro for standard CLI programs
- C++ friendly (`extern "C"`) and zero external dependencies

## Build

### Using Make

```bash
make
```

This builds `libxopt.a` and compiles both test binaries in `test/` (`simple-test` and `macro-test`).

To clean build artifacts:

```bash
make clean
```

### Using CMake

```bash
cmake -B build
cmake --build build
```

## Quick Start

```c
#include <stdio.h>
#include <stddef.h>
#include <stdlib.h>
#include "xopt.h"

typedef struct {
  int count;
  bool help;
} Config;

static xoptOption options[] = {
  {"count", 'c', offsetof(Config, count), 0, XOPT_TYPE_INT, "n", "Number of iterations."},
  {"help", '?', offsetof(Config, help), 0, XOPT_TYPE_BOOL, 0, "Show this help message."},
  XOPT_NULLOPTION
};

int main(int argc, const char **argv) {
  const char *err = NULL;
  const char **extras = NULL;
  int extraCount = 0;
  Config config = {0, false};

  XOPT_SIMPLE_PARSE(
    argv[0], options, &config,
    argc, argv, &extraCount, &extras, &err,
    stderr,
    "app [options] [extras...]",
    "Example CLI using XOpt.",
    NULL, 12);

  if (err) {
    fprintf(stderr, "Error: %s\n", err);
    free(extras);
    return 1;
  }

  printf("count = %d (extras = %d)\n", config.count, extraCount);
  free(extras);
  return 0;
xopt_help:
  free(extras);
  return 0;
}
```

## API Overview

| Symbol | Purpose |
| --- | --- |
| `xopt_context()` | Creates a parser context with option definitions and behavior flags |
| `xopt_parse()` | Parses `argc`/`argv` into a config struct and returns non-option extras |
| `xopt_autohelp()` | Prints formatted help output to a `FILE*` stream |
| `XOPT_SIMPLE_PARSE()` | Convenience macro combining context creation, parsing, and help output |

## Option Types & Context Flags

**Option flags (`xoptOptionFlag`):**
`XOPT_TYPE_STRING`, `XOPT_TYPE_INT`, `XOPT_TYPE_LONG`, `XOPT_TYPE_FLOAT`, `XOPT_TYPE_DOUBLE`, `XOPT_TYPE_BOOL`, `XOPT_OPTIONAL`

**Context flags (`xoptContextFlag`):**
`XOPT_CTX_KEEPFIRST`, `XOPT_CTX_POSIXMEHARDER`, `XOPT_CTX_NOCONDENSE`, `XOPT_CTX_SLOPPYSHORTS`, `XOPT_CTX_STRICT`

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
