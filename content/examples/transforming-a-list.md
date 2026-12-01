+++
title = "Transforming a List"
description = "Compute a new array from an old one (map)."
weight = 70
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
withTax = [p * 110 / 100 for p in prices]
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/transforming-a-list.svg" width="245" height="350" alt="LQ diagram: Transforming a List"></div>

An **each** input and an **each** output on the same node is a map.
The expression runs once per price, and the output gathers the results
into a new array, one element per run, in order.  The original array is
unchanged: arrays in LQ are values.

Output:

```
[132, 49, 330]
```
