+++
title = "Calling a Method"
description = "Define a method with inputs and an output, and call it."
weight = 20
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

**`main`**

<div class="lq-example-diagram"><img src="/images/examples/calling-a-method-main.svg" width="293" height="373" alt="LQ diagram: Calling a Method — method main"></div>

**`area`**

<div class="lq-example-diagram"><img src="/images/examples/calling-a-method-area.svg" width="162" height="251" alt="LQ diagram: Calling a Method — method area"></div>

`main` passes a width and a height to `area`, then prints the result
using string interpolation: `\{a}` inside a string literal is replaced by
the value arriving at the terminal named `a`.

`area` is a method of its own.  Its two input parameters sit at the top,
its output parameter at the bottom, and the multiplication between them.
Calling a method you wrote looks exactly like calling one from the
runtime library.

Output:

```
area = 12
```
