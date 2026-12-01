+++
title = "Counting"
description = "Iterate over a range of numbers."
weight = 40
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
for i in range(3):
    print("step " + i)
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/counting.svg" width="189" height="283" alt="LQ diagram: Counting"></div>

A range is a collection like any other, so counting is iterating a
range.  `0..3` stops before 3; `0...3` includes it.  The string literal
runs once per number, and its **each** output passes each line on to
`println`.

Output:

```
step 0
step 1
step 2
```
