+++
title = "Two Lists Together"
description = "Walk two arrays in step (zip)."
weight = 60
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
for name, score in zip(names, scores):
    print(name + ": " + score)
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/two-lists-together.svg" width="373" height="315" alt="LQ diagram: Two Lists Together"></div>

Two **each** inputs on one node iterate in step: the first run gets the
first element of each, the second run the second.  The loop ends when the
shorter array runs out.

Output:

```
ada: 91
grace: 87
```
