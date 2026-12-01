+++
title = "Each Element"
description = "Run a node once for every element of an array."
weight = 30
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
for color in colors:
    print(color)
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/each-element.svg" width="194" height="261" alt="LQ diagram: Each Element"></div>

There is no loop node.  The input of `println` is marked **each**, so
`println` runs once per element of the table above it, in order.

Output:

```
red
green
blue
```
