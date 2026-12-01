+++
title = "Folding a List"
description = "Combine every element into one value."
weight = 100
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
product = 1
for x in xs:
    product = product * x
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/folding-a-list.svg" width="341" height="421" alt="LQ diagram: Folding a List"></div>

The same shape as the sum of squares, with `*` and a starting value of
`1`.  The **reduce** input is seeded with `1`; each run multiplies the
running value by the next element.

Output:

```
120
```
