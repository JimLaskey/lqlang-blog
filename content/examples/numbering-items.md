+++
title = "Numbering Items"
description = "Get the position of each element as you go."
weight = 50
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
for i, name in enumerate(names):
    print(i + ": " + name)
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/numbering-items.svg" width="362" height="530" alt="LQ diagram: Numbering Items"></div>

There is no index variable to ask for.  When the position matters,
iterate a range of the array's length alongside the array itself.  Two
**each** inputs on one node move in step.

Output:

```
0: ada
1: grace
2: barbara
```
