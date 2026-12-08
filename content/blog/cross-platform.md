+++
date = '2026-12-08T10:00:00-03:00'
draft = false
title = 'One Diagram, Runs Everywhere'
author = 'Jim Laskey'
tags = ["programming", "dataflow", "languages", "visual-programming", "programming-languages", "webassembly", "ipad", "cross-platform"]
+++

A quick milestone: LQ now runs on all three major desktop platforms, macOS, Windows and Linux. Same IDE. Same compiler. Same runtime. Same Checkers app.

<figure style="text-align: center;">
    <img alt="LQ IDE and the Checkers app running on macOS" width="100%" src="/blog/images/cross-platform-mac.jpg">
    <figcaption>macOS</figcaption>
</figure>

<figure style="text-align: center;">
    <img alt="LQ IDE and the Checkers app running on Windows" width="100%" src="/blog/images/cross-platform-windows.jpg">
    <figcaption>Windows</figcaption>
</figure>

<figure style="text-align: center;">
    <img alt="LQ IDE and the Checkers app running on Linux" width="100%" src="/blog/images/cross-platform-linux.jpg">
    <figcaption>Linux</figcaption>
</figure>

The LQ graph is the same on every platform. The compiler targets LLVM, which handles native code generation for each architecture. The Checkers app, the same dataflow program, runs unchanged.

And the desktop is only part of the story. The same program also runs in a browser, and the IDE runs on an iPad, where you can write on the canvas with an Apple Pencil.

## Three Desktops

On the Mac the IDE is **LiquidIDE**, a native app. On Windows and Linux it is **LiquidWeb**, the same IDE served as a page by the compiler, `lqc serve`, on that machine. It is the Mac's window letter for letter, with one addition: a menu bar across the top, holding the standardized menus with the same quick keys.

Programs adapt the same way. A window draws the same picture with the same graphics library on all three systems. A program's shortcuts are written with `CMD`, which is ⌘ on the Mac and Ctrl on Windows and Linux, so ⌘Z there is Ctrl+Z with nothing in the program changed.

## In the Browser

LQ also compiles to **WebAssembly**. In the IDE, *Open in Browser* (⇧⌘R) builds the program for the browser and opens it. From the command line, `lqc build --target wasm` does the same.

The result is a single HTML page that carries the whole program. There is no server to run and nothing to install: send the page to someone, and it runs in their browser. The program behaves as it does on the desktop, even the parts that have to wait. An `httpGet` or a `yield` parks the program while the browser does its work, then picks up where it left off.

A program running in a page follows the system the page is viewed on, so its shortcuts are ⌘ on a Mac and Ctrl elsewhere.

## On the iPad

**LiquidPad** is the IDE on an iPad. It has no compiler of its own. Instead it connects to a Mac running `lqc serve`, and the project lives on that Mac. The canvas, palette, details pane, console and debugger are all there, adapted for touch. The keys a hand on a Mac would hold (Option to detach a node from its group, Shift to extend a selection, Command to toggle one) become latches in the command bar, tapped on and off.

**Run** runs the program on the iPad itself. A program that opens a window fills the screen, with a Stop button over it. A toggle beside Run sends it to the Mac instead.

### Writing with Apple Pencil

The iPad brings something no desktop has: you can write your program by hand. LiquidPad supports **Scribble**, the iPad's handwriting input for Apple Pencil, directly on the canvas.

- **Write over a node** and the handwriting becomes the node's text. The node opens for editing, and what you write lands in it.
- **Keep writing** to the right of the node, and the next word continues the same expression.
- **Write on empty canvas** and a node is made there, of the palette's current kind, with your writing as its text. Inside a closure, the new node joins that closure.

Once a node is open, everything Scribble does in any text field works: scratch out a word to delete it, draw a line to join or split, and insert text where you write. Each new node is a single undo, just like one made with a tap.

This fits LQ well. A node holds one short expression, such as `x * x` or `sort(xs)`, which is the right size for handwriting. You sketch the graph and write the code in the same place, with the same pencil.

## One Graph

| Where | The IDE | Where the program runs |
|---|---|---|
| **macOS** | LiquidIDE | the Mac |
| **Windows** | LiquidWeb | the Windows machine |
| **Linux** | LiquidWeb | the Linux machine |
| **Browser** | any of the above | the browser, as WebAssembly |
| **iPad** | LiquidPad, with Apple Pencil | the iPad, or the Mac it connects to |

One graph. Five places. Zero porting.
