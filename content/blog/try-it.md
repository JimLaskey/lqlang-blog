+++
date = '2026-12-08T11:00:00-03:00'
draft = false
title = 'Try It: LQ in Your Browser'
author = 'Jim Laskey'
tags = ["programming", "dataflow", "languages", "visual-programming", "programming-languages", "webassembly", "try-it"]
+++

There is a new item in the menu at the top of this site: **Try It**. Click it, and the full LQ IDE opens in your browser. There is nothing to download and nothing to install. Pick an example, change its diagram, and run it.

## What You Get

Try It is **LiquidWeb**, the same IDE that runs on Windows and Linux (see [One Diagram, Runs Everywhere](/blog/cross-platform/)). It has the canvas, the palette, the details pane and the console. You can edit nodes, rewire them and add new ones, exactly as you would on your own machine.

<figure style="text-align: center;">
    <img alt="The Try It opening screen: Liquid IDE, with cards for the examples, the lessons, New Project and Upload Project" width="80%" src="/blog/images/try-it-landing.jpg">
    <figcaption>the opening screen</figcaption>
</figure>

The opening screen says it in one line: *LQ in your browser, with nothing to install. Open an example, or start your own.*

**Examples** are complete programs from the LQ test suite:

- **First steps:** HelloWorld and MonteCarloPi.
- **Arrays and matrices:** MergeSort, PrimesAPL, LifeAPL, MatrixBasics and TypedMapBasics.
- **Web pages:** WebCounter, WebConverter, WebTodo and WebBarGraph.
- **Apps that draw:** CheckersApp, KanbanApp, SketchApp and LifeApp.

**Lessons** teach one idea each, a step at a time, in a balloon beside what it is about. The first, **APlusB**, starts from nothing: you add two numbers, `a` and `b`, wire them to `println(a + b)`, and run it to see `3`. The rest cover values and wires (**FirstSum**), **Calls**, **Loops**, **Choices**, **Closures** and **Methods**. Each step turns green when you have done it. If you're stuck, **Why Not Done?** tells you what is still missing.

Or start your own. **New Project** gives you an empty project, and **Upload Project…** brings back a `.zip` you downloaded earlier, or a single `.lqs` file.

## How It Works

Editing a diagram is the compiler's work, not the page's. `lqc` reads and writes the program, places nodes, parses expressions and builds. So behind the page is a real `lqc`, running in a **Cloudflare Container** of your own:

```
your browser  ──►  Cloudflare Worker  ──►  your container
 the IDE page       bot check, rate limit     lqc serve --playground
 runs your program                            edits and compiles
```

- **One container per visitor.** Each visitor gets a separate container, and a reload brings you back to the same one, with your work as you left it.
- **The server compiles but never runs.** When you press Run, `lqc` builds your program as **WebAssembly**, and it runs in your browser, not on the server. Console output appears in the console. A program that draws, or a web page, appears in the preview.
- **No internet from the container.** Nothing in it needs the network, so it has none.
- **Work is temporary.** Your projects stay on the server while the page is open, and for a while after it closes. Then the container goes to sleep, and the work in it is erased. To keep a project, **Download** it, and upload it again next time.

A short check that you are a person comes first, and then LQ opens.

## What It Is For

Try It is for deciding whether LQ is worth installing. It shows what a dataflow program looks like, how a diagram reads from top to bottom, and how an edit changes what runs. All of it in a few minutes, without setting anything up.

Some things need the installed IDE: Git, the debugger, tests, and building native programs. Those are on the [Download](/download/) page as installers become available.

LQ is experimental, and so is Try It. If something doesn't work, or you have an idea for an example or a lesson, please [get in touch](/contact/).
