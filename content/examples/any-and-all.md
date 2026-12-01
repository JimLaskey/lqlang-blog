+++
title = "Any and All"
description = "Ask whether any, or every, element passes a test."
weight = 120
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
anyBig      = any(x > 8 for x in xs)
allPositive = all(x > 0 for x in xs)
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/any-and-all.svg" width="546" height="565" alt="LQ diagram: Any and All"></div>

"Any" is a fold with `||` seeded with `false`; "all" is a fold with `&&`
seeded with `true`.  Both visit every element.  To stop as soon as the
answer is known, use the shape in [The First Match](/examples/the-first-match/).

With other arrays the folds answer differently:

| `xs` | any over 8 | all positive |
|---|---|---|
| `[4, 9, 2, 7]` | true | true |
| `[1, 2, 3]` | false | true |
| `[-1, 20, 3]` | true | false |
| `[4, -9, 2, 7]` | false | false |

Output:

```
any over 8: true, all positive: true
```
