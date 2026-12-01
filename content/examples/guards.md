+++
title = "Guards"
description = "Run a node only when a condition holds."
weight = 170
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
if temp > 30:
    print("too hot")
```

In LQ:

**`guarded`**

<div class="lq-example-diagram"><img src="/images/examples/guards.svg" width="250" height="373" alt="LQ diagram: Guards — method guarded"></div>

A connection that ends in an arrowhead is a **guard**: the node runs only
when the value arriving there is true.  Here `println` runs because 38 is
above 30.  No closure or branch is needed for a single guarded node.

Output:

```
too hot
```
