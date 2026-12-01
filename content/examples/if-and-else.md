+++
title = "If and Else"
description = "Choose between two results."
weight = 160
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
verdict = "pass" if score >= 60 else "fail"
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/if-and-else.svg" width="354" height="725" alt="LQ diagram: If and Else"></div>

Each of the two framed regions is a **closure**: a small diagram with
its own nodes.  The `if` node above them runs the first closure when its
input is true and the second otherwise.  The closure that runs produces
the result, which leaves from the bottom of the stack and goes to
`println`.

Output:

```
pass
```
