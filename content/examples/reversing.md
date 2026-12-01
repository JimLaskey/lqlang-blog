+++
title = "Reversing"
description = "Iterate backwards, or build an array in reverse."
weight = 140
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
for x in reversed(xs):
    print(x)
squares = [x * x for x in xs][::-1]
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/reversing.svg" width="354" height="350" alt="LQ diagram: Reversing"></div>

Marking an **each** input **reverse** walks the array from the end, so
`println` prints 3, 2, 1.  Marking an **each** output **reverse** gathers
the results in reverse order.

Output:

```
3
2
1
[9, 4, 1]
```
