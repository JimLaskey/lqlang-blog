+++
title = 'Tools'
description = 'lqc, the IDEs, and the build targets.'
weight = 10
+++

## The IDEs

- **LiquidIDE** (macOS): the visual editor.  It reaches the compiler as a
  separate process.
- **LiquidPad** (iPad): the same editor, working with `lqc` on another
  machine.
- **The IDE in a browser**: the same IDE served as a web page by
  `lqc serve`.  Chrome can install it as an app.  Programs run on the
  machine running `lqc`.

```bash
lqc serve --websocket --port 7777 --root ~/Projects --web webide
```

Then open `http://127.0.0.1:7777/`.

## lqc, the compiler

| Command | What it does |
|---|---|
| `lqc run <dir>` | Build and run |
| `lqc build <dir>` | Compile and link (`--target=cli`, `web`, `wasm`, `ios-sim`, `ios`) |
| `lqc compile <dir>` | Compile to LLVM bitcode |
| `lqc verify <dir>` | Validate and type-check without generating code |
| `lqc lqs <file>` | Print a program in canonical `.lqs` form |
| `lqc natural <file.lqs>` | Show or resolve natural-language nodes |
| `lqc import <header.h>` | Import a C library's header |
| `lqc methods` | List the methods available to a project |
| `lqc repl` | Evaluate expressions interactively |
| `lqc serve` | Run as a server for the IDEs |

`lqc` with no arguments lists every command.

## Targets

- **macOS**: native executables through LLVM.
- **iPad and the iOS simulator**: `--target=ios` and `--target=ios-sim`.
- **WebAssembly**: `--target=wasm`, packaged as a single HTML file.
  It needs `brew install wasi-libc wasi-runtimes lld`, and Node to run it
  outside a browser.
