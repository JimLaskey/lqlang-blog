+++
title = "Smallest and Largest"
description = "Find the minimum and maximum of an array."
weight = 110
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
lo = min(xs)
hi = max(xs)
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/smallest-and-largest.svg" width="405" height="565" alt="LQ diagram: Smallest and Largest"></div>

`min` and `max` take two values, so the smallest of an array is a fold
seeded with its first element.  `xs[0]` reads that element: indexing
counts from 0, and an index outside the array throws `outOfRange`.  One
seed can feed both folds; each fold keeps its own running value.

Output:

```
min 2, max 9
```
