+++
title = "The First Match"
description = "Stop at the first element that passes a test."
weight = 130
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
found = first(x for x in xs if x > 5)
```

In LQ:

**`main`**

<div class="lq-example-diagram"><img src="/images/examples/the-first-match-main.svg" width="227" height="386" alt="LQ diagram: The First Match — method main"></div>

**`firstOverFive`**

<div class="lq-example-diagram"><img src="/images/examples/the-first-match-first-over-five.svg" width="192" height="251" alt="LQ diagram: The First Match — method firstOverFive"></div>

One output carries two marks, fired left to right.  **continueNot** (the
hollow triangle) fires on `false`, dropping the elements that do not
match.  **stop** ends the loop *after* the run it fires in, so the first
match is kept and nothing after it is examined.  The result is an array of
at most one element: `[9]` here, `[]` when nothing matches.

Output:

```
[9]
```
