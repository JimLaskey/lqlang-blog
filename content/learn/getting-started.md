+++
title = 'Getting Started'
description = 'Install LQ on a Mac and run your first program.'
weight = 10
+++

LQ runs on macOS today.  Linux and Windows are on the
[Roadmap](/roadmap/).

## Install

Download the installer from the [Download](/download/) page and run it.
When it finishes you have:

| What | Where |
|---|---|
| The compiler, `lqc` | `~/Library/LiquidIDE/bin/lqc` |
| The IDE | `/Applications/LiquidIDE.app` |
| Starter programs | `~/Documents/LQ Projects/` |

Installing a newer version leaves your own projects alone.

## Your first program

Open **LiquidIDE** and open the **HelloWorld** starter project, or run it
from the terminal:

```bash
~/Library/LiquidIDE/bin/lqc run ~/Documents/LQ\ Projects/HelloWorld
```

Hello World is two nodes: a text node and a call to `println`.  See it in
the [Examples](/examples/hello-world/).

## Next

- Take the [Guided Tour](/learn/tour/), which builds the language up one
  idea at a time.
- Read the [User Manual](/docs/), starting with Part I, Orientation.
