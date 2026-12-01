+++
title = "Doing Something N Times"
description = "Repeat a method a fixed number of times."
weight = 150
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
for _ in range(3):
    print("hello")
```

In LQ:

**`main`**

<div class="lq-example-diagram"><img src="/images/examples/doing-something-n-times-main.svg" width="162" height="194" alt="LQ diagram: Doing Something N Times — method main"></div>

**`greet`**

<div class="lq-example-diagram"><img src="/images/examples/doing-something-n-times-greet.svg" width="219" height="267" alt="LQ diagram: Doing Something N Times — method greet"></div>

A range `0..3` drives `greet` through an **each** input, so `greet` runs
three times.  The number it receives is not used; the range only says how
many times.

Output:

```
hello
hello
hello
```
