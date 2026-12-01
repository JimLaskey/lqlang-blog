+++
date = '2026-03-07T12:35:51-04:00'
draft = false
title = 'Hello World'
description = 'The smallest program: a string and println.'
weight = 10
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
print("Hello, World!")
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/hello-world.svg" width="251" height="194" alt="LQ diagram: Hello World"></div>

Two nodes.  The first is a string literal; its value leaves through the
output at its bottom.  The connection carries that value to the input of
`println`, which prints it.  The diagram reads top to bottom, in the order
it runs.

Output:

```
Hello, World!
```
