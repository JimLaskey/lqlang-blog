+++
title = "Sum of Squares"
description = "Map and reduce in two nodes."
weight = 90
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
sum(n * n for n in range(1, 6))
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/sum-of-squares.svg" width="344" height="552" alt="LQ diagram: Sum of Squares"></div>

The first node squares each number in the range `1...5` (the three dots
include the 5).  The second node adds them up.  Its right-hand input is
marked **reduce**: it starts with the `0` connected to it, and on each run
receives what the output produced on the previous run.  After the last
run, the output carries the total.

Output:

```
sum of squares = 55
```
