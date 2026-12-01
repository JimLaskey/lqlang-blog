+++
date = '2026-03-07T12:35:51-04:00'
draft = false
title = 'Maps'
description = 'Build a map, then get, remove and put keys.'
weight = 200
author = 'Jim Laskey'
tags = ["examples", "basics"]
+++

In a text language you might write:

```python
m = dict(zip(["a", "b", "c"], [1, 2, 3]))
print(m)
print(m["b"])
m2 = dict(m)
del m2["b"]
m3 = dict(m2)
m3["d"] = 44
print(m3)
```

In LQ:

<div class="lq-example-diagram"><img src="/images/examples/maps.svg" width="645" height="798" alt="LQ diagram: Maps"></div>

`map` pairs two arrays, keys and values, by position.  `get` answers the
value stored under a key; its output is declared as the type you expect,
here `i64`.

Maps in LQ are values, like arrays.  `remove` and `put` do not change the
map they are given: each answers a new map, and the original is still
there, unchanged, for any other node that uses it.

Output:

```
[a: 1, b: 2, c: 3]
2
[a: 1, c: 3, d: 44]
```
