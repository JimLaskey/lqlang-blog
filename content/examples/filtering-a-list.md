+++
title = "Filtering a List"
description = "Keep only the elements that pass a test."
weight = 80
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
warm = [t for t in temps if t > 0]
```

In LQ:

**`main`**

<div class="lq-example-diagram"><img src="/images/examples/filtering-a-list-main.svg" width="226" height="421" alt="LQ diagram: Filtering a List — method main"></div>

**`aboveZero`**

<div class="lq-example-diagram"><img src="/images/examples/filtering-a-list-above-zero.svg" width="192" height="251" alt="LQ diagram: Filtering a List — method aboveZero"></div>

The test lives in a small method, `aboveZero`, whose body runs once per
element.  The output of `t <= 0` is marked **continue**: when it is true,
that run's outputs are dropped, so the element never reaches the **each**
output in `main`.

Output:

```
[12, 7]
```
