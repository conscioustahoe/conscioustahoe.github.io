+++
title = "Python"
description = "Python from memory: 129 questions on the language and its standard library, with answers to reveal."
weight = 1

[extra]
subtitle = "Python from memory: the built-ins and standard library, and how the language works underneath."
status = "22 topics · 129 cards"
+++

Each card is a question to answer before revealing the answer: what a snippet prints, a line to write, or how something works. Answer it yourself first, ideally by typing it into a Python shell. Every snippet was run on Python 3.13 to produce its answer.

**Using Python:** [Lists, tuples and slicing](#lists-tuples-and-slicing) · [dict and set](#dict-and-set) · [Strings](#strings) · [collections](#collections) · [heapq](#heapq) · [bisect](#bisect) · [Sorting](#sorting) · [itertools and functools](#itertools-and-functools) · [dataclasses and enum](#dataclasses-and-enum) · [Classes and errors](#classes-and-errors) · [Gotchas](#gotchas) · [Parsing paths and commands](#parsing-paths-and-commands) · [Threading](#threading)

**Python in depth:** [How dict and set work](#how-dict-and-set-work) · [Cost of common operations](#cost-of-common-operations) · [Iterators and generators](#iterators-and-generators) · [Scope and closures](#scope-and-closures) · [Decorators](#decorators) · [Context managers](#context-managers) · [Classes in depth](#classes-in-depth) · [Memory and identity](#memory-and-identity) · [Concurrency](#concurrency)

## Using Python

### Lists, tuples and slicing

**1.** What does this print?

```python
a = [1, 2, 3, 4, 5]
print(a[-2:], a[::-1][:2], a[1:4:2])
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[4, 5] [5, 4] [2, 4]
```

`[start:stop:step]`; stop is excluded, and a negative step walks backwards.

</details>

**2.** What does this print?

```python
a = [3, 1, 2]
b = a.sort()
print(a, b)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[1, 2, 3] None
```

`list.sort()` sorts in place and returns `None`. `sorted(a)` returns a new list.

</details>

**3.** What does this print?

```python
grid = [[0] * 3] * 3
grid[0][0] = 1
print(grid)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[[1, 0, 0], [1, 0, 0], [1, 0, 0]]
```

The outer `* 3` repeats the same inner list three times. Build rows separately: `[[0] * 3 for _ in range(3)]`.

</details>

**4.** What does this print?

```python
first, *rest = [1, 2, 3]
*init, last = "abc"
print(first, rest, init, last)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
1 [2, 3] ['a', 'b'] c
```

A starred name collects what's left over, always as a list.

</details>

**5.** What does this print?

```python
a = [1, 2]
a.append([3])
a.extend([4])
a.insert(0, 0)
print(a)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[0, 1, 2, [3], 4]
```

`append` adds one item, even a list; `extend` adds each item of an iterable.

</details>

**6.** What does this print?

```python
print([1, 2] < [1, 2, 0], (1, "b") < (1, "c"), [] or "empty")
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
True True empty
```

Sequences compare item by item, and a shorter prefix is smaller. `or` returns the first truthy operand.

</details>

### dict and set

**7.** What does this print?

```python
d = {"a": 1}
print(d.get("b"), d.get("b", 0), d.setdefault("b", []), d)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
None 0 [] {'a': 1, 'b': []}
```

`get` never inserts. `setdefault` inserts the default if the key is missing, and returns the value.

</details>

**8.** What does this print?

```python
d = {"b": 1, "a": 2}
d["c"] = 3
del d["b"]
d["b"] = 4
print(list(d))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
['a', 'c', 'b']
```

Dicts keep insertion order. A deleted and re-added key goes to the end; updating an existing key doesn't move it.

</details>

**9.** What does this print?

```python
x = {"a": 1, "b": 2}
y = {"b": 3}
print(x | y, {**y, **x})
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
{'a': 1, 'b': 3} {'b': 2, 'a': 1}
```

On a clash, the right-hand side wins.

</details>

**10.** What does this print?

```python
d = {}
print(d.pop("k", "none"))
d.pop("k")
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
none
KeyError: 'k'
```

`pop` with a default never raises; without one, a missing key raises `KeyError`.

</details>

**11.** What does this print?

```python
a, b = {1, 2, 3}, {2, 3, 4}
print(a & b, a | b, a - b, a ^ b)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
{2, 3} {1, 2, 3, 4} {1} {1, 4}
```

Intersection, union, difference and symmetric difference (in exactly one).

</details>

**12.** Turn `{"ann": "red", "bo": "blue", "cy": "red"}` into a dict from each team to its list of names.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
from collections import defaultdict

teams = defaultdict(list)
for name, team in members.items():
    teams[team].append(name)
print(dict(teams))
```

It prints:

```text
{'red': ['ann', 'cy'], 'blue': ['bo']}
```

</details>

**13.** What does this print?

```python
d = {"a": 1, "b": 2}
print(max(d, key=d.get))
print(sorted(d.items(), key=lambda kv: -kv[1]))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
b
[('b', 2), ('a', 1)]
```

Iterating a dict gives its keys; `items()` gives `(key, value)` pairs.

</details>

### Strings

**14.** What does this print?

```python
s = " a  b "
print(s.split(), s.split(" "))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
['a', 'b'] ['', 'a', '', 'b', '']
```

With no argument, `split` splits on runs of whitespace and drops empty strings. With a separator, every separator splits, so empty strings appear.

</details>

**15.** What does this print?

```python
print("-".join(["a", "b"]), "x".join("abc"))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
a-b axbxc
```

`join` takes any iterable of strings; a string is an iterable of characters.

</details>

**16.** What does this print?

```python
print("key=val=1".partition("="))
print("a.b.c".rsplit(".", 1))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
('key', '=', 'val=1')
['a.b', 'c']
```

`partition` always returns three parts, split at the first separator. `rsplit(sep, 1)` splits once, from the right.

</details>

**17.** What does this print?

```python
print("xxhixx".strip("x"), "abc".removeprefix("ab"))
print("  hi\n".strip() == "hi")
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
hi c
True
```

`strip(chars)` removes any of those characters from both ends; `removeprefix` removes one exact prefix.

</details>

**18.** What does this print?

```python
x = 3.14159
print(f"{x:.2f}|{7:>3}|{7:03}|{1234567:,}|{'ab':<4}|")
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
3.14|  7|007|1,234,567|ab  |
```

Two decimals, right-aligned in 3, zero-padded to 3, thousands separators, left-aligned in 4.

</details>

**19.** What does this print?

```python
print("abc".find("z"), "abc".index("c"))
"abc".index("z")
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
-1 2
ValueError: substring not found
```

`find` returns -1 when it fails; `index` raises `ValueError`.

</details>

**20.** What does this print?

```python
s = "abc"
s[0] = "z"
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
TypeError: 'str' object does not support item assignment
```

Strings are immutable. Build a new one: `"z" + s[1:]`.

</details>

### collections

**21.** What does this print?

```python
from collections import Counter

c = Counter("banana")
print(c.most_common(2), c["z"])
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[('a', 3), ('n', 2)] 0
```

A missing key counts as 0 and isn't inserted.

</details>

**22.** What does this print?

```python
from collections import Counter

a, b = Counter(a=3, b=1), Counter(a=1, b=2)
print(a - b, a + b)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
Counter({'a': 2}) Counter({'a': 4, 'b': 3})
```

Subtraction drops counts that reach zero or below.

</details>

**23.** What does this print?

```python
from collections import deque

q = deque([1, 2, 3], maxlen=3)
q.append(4)
q.appendleft(0)
print(q)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
deque([0, 2, 3], maxlen=3)
```

A full deque with `maxlen` drops an item from the opposite end.

</details>

**24.** What does this print?

```python
from collections import deque

q = deque([1, 2, 3, 4])
q.rotate(1)
print(list(q))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[4, 1, 2, 3]
```

`rotate(1)` moves the last item to the front.

</details>

**25.** What does this print?

```python
from collections import defaultdict

d = defaultdict(int)
d["a"] += 1
print(d["b"], dict(d))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
0 {'a': 1, 'b': 0}
```

Reading a missing key from a `defaultdict` inserts it. Use `"b" in d` to check without inserting.

</details>

**26.** Using `OrderedDict`, mark key `k` as just used, and evict the least recently used key.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
from collections import OrderedDict

cache = OrderedDict(a=1, b=2, c=3)
cache.move_to_end("a")         # "a" is now the newest
oldest, _ = cache.popitem(last=False)
print(oldest, list(cache))
```

It prints:

```text
b ['c', 'a']
```

That's an LRU cache's two moves. `popitem()` with no argument removes the newest.

</details>

### heapq

**27.** What does this print?

```python
import heapq

h = [5, 1, 4]
heapq.heapify(h)
heapq.heappush(h, 2)
print(h[0], heapq.heappop(h), heapq.heappop(h))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
1 1 2
```

`heapq` is a min-heap on a plain list; `h[0]` is the smallest.

</details>

**28.** What does this print?

```python
import heapq

h = []
for x in [3, 7, 5]:
    heapq.heappush(h, -x)
print(-h[0])
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
7
```

There's no max-heap: push negated values, and negate again on the way out.

</details>

**29.** What does this print?

```python
import heapq

h = []
heapq.heappush(h, (1, "b"))
heapq.heappush(h, (1, "a"))
print(heapq.heappop(h))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
(1, 'a')
```

Tuples compare item by item, so the second item breaks ties.

</details>

**30.** What does this print?

```python
import heapq

h = []
heapq.heappush(h, (1, {"x": 1}))
heapq.heappush(h, (1, {"y": 2}))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
TypeError: '<' not supported between instances of 'dict' and 'dict'
```

On a tie, Python compares the dicts, which can't be ordered. Add a counter as the tie-breaker: `(priority, next(counter), item)`.

</details>

**31.** What does this print?

```python
import heapq

print(heapq.nlargest(2, [5, 1, 9, 3]), heapq.nsmallest(2, "dbca"))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[9, 5] ['a', 'b']
```

Both take a `key=` too.

</details>

**32.** From a `Counter` of words, get the top `k`, breaking ties alphabetically.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
import heapq
from collections import Counter

c = Counter("the cat the dog a cat a".split())
rank = lambda kv: (-kv[1], kv[0])
top = heapq.nsmallest(2, c.items(), key=rank)
print(top)
```

It prints:

```text
[('a', 2), ('cat', 2)]
```

Negate the count so the biggest comes first, then the word itself breaks ties. `sorted(...)[:k]` works too, at O(n log n).

</details>

### bisect

**33.** What does this print?

```python
from bisect import bisect_left, bisect_right

a = [10, 20, 20, 30]
print(bisect_left(a, 20), bisect_right(a, 20))
print(bisect_left(a, 5), bisect_right(a, 99))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
1 3
0 4
```

`bisect_left` gives the first index where the value could go, before any equal items; `bisect_right` goes after them.

</details>

**34.** What does this print?

```python
from bisect import insort

a = [1, 3]
insort(a, 2)
print(a)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[1, 2, 3]
```

The search is O(log n), but inserting shifts items: O(n).

</details>

**35.** Given sorted `times` and matching `values`, find the value in effect at time `t` (the last one at or before `t`), or `None`.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
from bisect import bisect_right

def at(times, values, t):
    i = bisect_right(times, t) - 1
    return values[i] if i >= 0 else None

print(at([10, 30], ["a", "b"], 20), at([10, 30], ["a", "b"], 5))
```

It prints:

```text
a None
```

The same lookup answers a balance at a moment or a versioned key's value.

</details>

**36.** Count the items of a sorted list `a` that lie between `lo` and `hi`, inclusive.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
from bisect import bisect_left, bisect_right

a = [1, 3, 3, 5, 8]
print(bisect_right(a, 5) - bisect_left(a, 3))
```

It prints:

```text
3
```

</details>

**37.** What does this print?

```python
from bisect import bisect_left

a = [("a", 1), ("b", 5)]
print(bisect_left(a, 3, key=lambda p: p[1]))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
1
```

`key=` arrived in Python 3.10. The value you search for is compared with `key(item)`, so pass the bare 3, not a tuple.

</details>

### Sorting

**38.** What does this print?

```python
names = ["b", "C", "a"]
print(sorted(names), sorted(names, key=str.lower))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
['C', 'a', 'b'] ['a', 'b', 'C']
```

Uppercase letters sort before lowercase ones.

</details>

**39.** What does this print?

```python
people = [("bo", 30), ("al", 25), ("cy", 30)]
print(sorted(people, key=lambda p: (-p[1], p[0])))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[('bo', 30), ('cy', 30), ('al', 25)]
```

Age descending, then name ascending. Negating only works for numbers.

</details>

**40.** What does this print?

```python
rows = [("bo", 30), ("al", 25), ("cy", 30)]
rows.sort(key=lambda r: r[0])
rows.sort(key=lambda r: r[1], reverse=True)
print(rows)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[('bo', 30), ('cy', 30), ('al', 25)]
```

Sorting is stable, so sorting by the minor key first, then the major one, mixes directions for any type.

</details>

**41.** What does this print?

```python
names = ["t10", "t2", "a1"]
print(sorted(names))
print(sorted(names, key=lambda s: (s[0], int(s[1:]))))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
['a1', 't10', 't2']
['a1', 't2', 't10']
```

Strings sort character by character, so `"t10" < "t2"`. Parse the number to sort it as a number.

</details>

**42.** Arrange numbers to form the largest number, like `[3, 30, 34]` → `34330`, using a comparison function.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
from functools import cmp_to_key

def cmp(a, b):  # negative means a comes first
    return (b + a > a + b) - (a + b > b + a)

nums = [3, 30, 34]
print("".join(sorted(map(str, nums), key=cmp_to_key(cmp))))
```

It prints:

```text
34330
```

`cmp_to_key` turns an old-style compare function into a key.

</details>

**43.** What does this print?

```python
print(sorted({"b": 1, "a": 2}), min([], default=0), max("abc"))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
['a', 'b'] 0 c
```

`min` and `max` raise `ValueError` on an empty iterable unless given `default=`.

</details>

### itertools and functools

**44.** What does this print?

```python
from itertools import groupby

print([(k, len(list(g))) for k, g in groupby("aabbba")])
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[('a', 2), ('b', 3), ('a', 1)]
```

`groupby` only groups adjacent items. Sort first to group all equal items.

</details>

**45.** What does this print?

```python
from itertools import accumulate

print(list(accumulate([1, 2, 3])))
print(list(accumulate([3, 1, 2], max)))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[1, 3, 6]
[3, 3, 3]
```

Running totals, or a running result of any two-argument function.

</details>

**46.** What does this print?

```python
from itertools import chain, count, islice, pairwise

print(list(pairwise("abc")), list(chain([1], [2, 3])))
print(list(islice(count(5), 3)))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[('a', 'b'), ('b', 'c')] [1, 2, 3]
[5, 6, 7]
```

`count` never ends; `islice` takes a slice of any iterator.

</details>

**47.** What does this print?

```python
from itertools import combinations, permutations, product

print(list(combinations("abc", 2)))
print(len(list(permutations("abc"))))
print(list(product("ab", repeat=2)))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[('a', 'b'), ('a', 'c'), ('b', 'c')]
6
[('a', 'a'), ('a', 'b'), ('b', 'a'), ('b', 'b')]
```

</details>

**48.** What does this print?

```python
from functools import cache

@cache
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(80), fib.cache_info().currsize)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
23416728348467685 81
```

Arguments must be hashable. `lru_cache(maxsize=...)` bounds the memory.

</details>

**49.** What does this print?

```python
from functools import partial, reduce

print(reduce(lambda a, b: a * b, [1, 2, 3, 4]))
print(partial(int, base=2)("101"))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
24
5
```

</details>

### dataclasses and enum

**50.** What does this print?

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int = 0

print(Point(1), Point(1) == Point(1, 0))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
Point(x=1, y=0) True
```

A dataclass writes `__init__`, `__repr__` and `__eq__` for you.

</details>

**51.** What does this print?

```python
from dataclasses import dataclass

@dataclass
class Box:
    items: list = []
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
ValueError: mutable default <class 'list'> for field items is not allowed: use default_factory
```

Write `items: list = field(default_factory=list)` so each instance gets its own list.

</details>

**52.** What does this print?

```python
from dataclasses import dataclass

@dataclass(order=True)
class Version:
    major: int
    minor: int

print(sorted([Version(1, 2), Version(1, 0), Version(0, 9)]))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[Version(major=0, minor=9), Version(major=1, minor=0), Version(major=1, minor=2)]
```

`order=True` compares fields in order, like a tuple.

</details>

**53.** What does this print?

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Key:
    a: int

k = Key(1)
print({k: "v"}[Key(1)])
k.a = 2
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
v
dataclasses.FrozenInstanceError: cannot assign to field 'a'
```

Frozen dataclasses are hashable, so they can be dict keys.

</details>

**54.** What does this print?

```python
from enum import Enum, auto

class State(Enum):
    TODO = auto()
    DONE = auto()

print(State.TODO, State.TODO.name, State.DONE.value)
print(State["DONE"], State.TODO == "TODO")
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
State.TODO TODO 2
State.DONE False
```

Look up by name with `State["DONE"]`, by value with `State(2)`. A plain `Enum` member never equals a string; `StrEnum` members do.

</details>

### Classes and errors

**55.** What does this print?

```python
class A:
    def __init__(self, x):
        self.x = x

print(A(1) == A(1))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
False
```

Without `__eq__`, `==` falls back to identity.

</details>

**56.** What does this print?

```python
class A:
    def __eq__(self, other):
        return True

print({A()})
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
TypeError: unhashable type: 'A'
```

Defining `__eq__` without `__hash__` makes instances unhashable.

</details>

**57.** What does this print?

```python
class A:
    def __repr__(self):
        return "A()"

    def __str__(self):
        return "an A"

print(A(), [A()], f"{A()!r}")
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
an A [A()] A()
```

`print` uses `__str__`; containers show their items with `__repr__`.

</details>

**58.** What does this print?

```python
def f():
    try:
        return "try"
    finally:
        print("finally")

print(f())
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
finally
try
```

`finally` runs on the way out, even after `return`.

</details>

**59.** What does this print?

```python
class NotFound(KeyError):
    pass

try:
    raise NotFound("x")
except KeyError as e:
    print(type(e).__name__, e)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
NotFound 'x'
```

`except` catches subclasses. And a `KeyError`'s message prints with quotes.

</details>

**60.** What does this print?

```python
try:
    int("x")
except ValueError as e:
    print(e)
else:
    print("no error")
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
invalid literal for int() with base 10: 'x'
```

`else` runs only when the `try` block raised nothing.

</details>

### Gotchas

**61.** What does this print?

```python
def add(x, acc=[]):
    acc.append(x)
    return acc

add(1)
print(add(2))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[1, 2]
```

Defaults are evaluated once, when the function is defined. Use `acc=None`, then `if acc is None: acc = []`.

</details>

**62.** What does this print?

```python
d = {"a": 1, "b": 2}
for k in d:
    if k == "a":
        del d[k]
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
RuntimeError: dictionary changed size during iteration
```

Loop over a copy instead: `for k in list(d):`.

</details>

**63.** What does this print?

```python
x = [1, 2, 2, 3]
for v in x:
    if v == 2:
        x.remove(v)
print(x)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[1, 2, 3]
```

Removing shifts the next item into the current index, so the loop skips it. Build a new list: `[v for v in x if v != 2]`.

</details>

**64.** What does this print?

```python
print(-7 // 2, -7 % 2, int(-7 / 2), divmod(7, -2))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
-4 1 -3 (-4, -1)
```

`//` rounds down, toward minus infinity, and `%` takes the sign of the divisor. `int()` truncates toward zero.

</details>

**65.** What does this print?

```python
a = [1, [2]]
b = a.copy()
b[1].append(3)
b[0] = 9
print(a)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[1, [2, 3]]
```

A shallow copy is a new outer list holding the same inner objects.

</details>

**66.** What does this print?

```python
print(0.1 + 0.2 == 0.3, round(2.5), round(3.5))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
False 2 4
```

Floats are binary approximations; compare with `math.isclose`. `round` rounds halves to the even number.

</details>

**67.** What does this print?

```python
print(1 == 1.0, True + True, bool("False"), bool([]))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
True 2 True False
```

`bool` is a subclass of `int`. Any non-empty string is truthy.

</details>

### Parsing paths and commands

**68.** What does this print?

```python
print("/a//b/".split("/"))
print([p for p in "/a//b/".split("/") if p])
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
['', 'a', '', 'b', '']
['a', 'b']
```

A leading, trailing or doubled `/` gives empty parts; filter them out.

</details>

**69.** Normalize a path like `/a/./b/../c` to `/a/c` with a stack.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
def normalize(path):
    parts = []
    for p in path.split("/"):
        if p == "..":
            if parts:
                parts.pop()
        elif p and p != ".":
            parts.append(p)
    return "/" + "/".join(parts)

print(normalize("/a/./b/../c"), normalize("/../x//"))
```

It prints:

```text
/a/c /x
```

</details>

**70.** What does this print?

```python
import posixpath

print(posixpath.normpath("/a/./b/../c"))
print(posixpath.join("/a", "b"), posixpath.join("/a", "/b"))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
/a/c
/a/b /b
```

Joining an absolute path throws away everything before it. Use `posixpath` for `/` paths on any OS.

</details>

**71.** What does this print?

```python
import shlex

print(shlex.split('touch "my file.txt" -p'))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
['touch', 'my file.txt', '-p']
```

`shlex.split` respects quotes; `str.split` doesn't.

</details>

**72.** What does this print?

```python
print("12".isdigit(), "-3".isdigit(), int(" 7 "), int("0x1f", 16))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
True False 7 31
```

`isdigit` is False for a sign. `int()` ignores surrounding whitespace.

</details>

**73.** Run text commands like `"mkdir /a"` by looking up a method per command name.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
class Shell:
    def mkdir(self, path):
        return f"made {path}"

    def run(self, line):
        name, *args = line.split()
        handler = getattr(self, name, None)
        if handler is None:
            return f"unknown command: {name}"
        return handler(*args)

sh = Shell()
print(sh.run("mkdir /a"), "|", sh.run("rm /a"))
```

It prints:

```text
made /a | unknown command: rm
```

A dict from names to functions works the same way, and makes the allowed commands explicit.

</details>

**74.** What does this print?

```python
def handle(line):
    match line.split():
        case ["ls"]:
            return "list cwd"
        case ["ls", path]:
            return f"list {path}"
        case ["cp", src, dst]:
            return f"{src} -> {dst}"
        case _:
            return "?"

for line in ["ls", "ls /a", "cp a b", "cp a"]:
    print(handle(line))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
list cwd
list /a
a -> b
?
```

`match` on a list checks its length and binds the parts.

</details>

### Threading

**75.** Why isn't `count += 1` safe when several threads run it?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

It's three steps: read `count`, add 1, write it back. If another thread switches in between the read and the write, both write the same value and one increment is lost. The GIL makes each bytecode step atomic, not the three together.

</details>

**76.** Make a counter safe to increment from many threads.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
import threading

class Counter:
    def __init__(self):
        self.n = 0
        self.lock = threading.Lock()

    def inc(self):
        with self.lock:
            self.n += 1

c = Counter()
def work():
    for _ in range(1000):
        c.inc()

ts = [threading.Thread(target=work) for _ in range(4)]
for t in ts:
    t.start()
for t in ts:
    t.join()
print(c.n)
```

It prints:

```text
4000
```

`with lock:` releases the lock even if the block raises.

</details>

**77.** What does this print?

```python
import threading

out = []
ts = [threading.Thread(target=out.append, args=(i,))
      for i in range(3)]
for t in ts:
    t.start()
for t in ts:
    t.join()
print(sorted(out))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[0, 1, 2]
```

`start` runs the thread; `join` waits for it to finish. Without the joins, `out` might not be full yet. `list.append` itself is safe across threads.

</details>

**78.** What does this print?

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=4) as ex:
    print(list(ex.map(lambda x: x * x, range(5))))
    f = ex.submit(pow, 2, 10)
    print(f.result())
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[0, 1, 4, 9, 16]
1024
```

`map` returns results in input order. `result()` waits, and re-raises any exception from the task.

</details>

**79.** When do you need an `RLock` instead of a `Lock`?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

When the thread holding the lock may take it again, for example a method that holds the lock and calls another method that also takes it. A `Lock` would wait for itself forever; an `RLock` counts how many times its owner has taken it.

</details>

**80.** Pass work from a producer thread to a consumer thread with `queue.Queue`, and stop the consumer cleanly.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
import queue
import threading

q = queue.Queue()

def consume():
    while (item := q.get()) is not None:  # None means stop
        print("got", item)

t = threading.Thread(target=consume)
t.start()
for i in range(2):
    q.put(i)
q.put(None)
t.join()
```

It prints:

```text
got 0
got 1
```

`Queue` does its own locking. `get` blocks until an item arrives, so a sentinel value tells the consumer to stop.

</details>

**81.** What are `Event` and `Condition` for?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

An `Event` is a flag: threads call `wait()` until another calls `set()`, for example "stop now". A `Condition` lets threads wait until some state is true, like "the queue isn't empty": a waiter calls `cond.wait_for(lambda: items)` while holding it, and the thread that changes the state calls `notify()`.

</details>

## Python in depth

### How dict and set work

**82.** How does a dict find a key?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

It hashes the key to pick a slot in a table. If the slot holds a different key, it probes further slots until it finds a match (same hash, then `==`) or an empty slot. When the table is about two-thirds full it grows and reinserts everything. So a lookup takes O(1) on average. A separate, compact array of entries keeps insertion order.

</details>

**83.** What does this print?

```python
d = {}
d[[1]] = "a"
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
TypeError: unhashable type: 'list'
```

A list can change after it's inserted, and its hash would change with it, so the dict could never find it again. Use a tuple.

</details>

**84.** What does this print?

```python
print({1: "a", 1.0: "b", True: "c"})
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
{1: 'c'}
```

`1`, `1.0` and `True` are equal and hash the same, so they're one key. The first key object stays; the last value wins.

</details>

**85.** What does this print?

```python
print(hash((1, 2)) == hash((1, 2)))
hash((1, [2]))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
True
TypeError: unhashable type: 'list'
```

A tuple is hashable only if everything in it is.

</details>

**86.** What must `__eq__` and `__hash__` agree on?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

Objects that are equal must have equal hashes. And a key's hash mustn't change while it's in a dict or set. That's why defining `__eq__` alone sets `__hash__` to `None`: Python can't assume your old hash still fits.

</details>

### Cost of common operations

**87.** `list.pop(0)` against `deque.popleft()`?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

`pop(0)` shifts every remaining item left: O(n). A `deque` is a linked list of blocks, so both ends are O(1). Use a `deque` for queues and BFS.

</details>

**88.** Why is `list.append` O(1) when the list sometimes has to grow?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

When it's full, the list allocates more space than it needs, proportional to its size, and copies over. Copies get rarer as the list grows, so the average cost per append stays constant: *amortized* O(1).

</details>

**89.** What does `x in items` cost for a list, a set and a dict?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

A list scans every item: O(n). A set or a dict hashes `x`: O(1) on average. A loop that tests `in` against a list is O(n²); convert the list to a set first.

</details>

**90.** `heapify(items)` against pushing the items one by one?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

`heapify` is O(n). Pushing n items is O(n log n). Both pop in O(log n).

</details>

**91.** Why build a string with `"".join(parts)` instead of `s += part` in a loop?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

Strings are immutable, so each `+=` may copy everything so far: O(n²) overall. Appending to a list and joining once is O(n).

</details>

**92.** What does slicing cost?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

`a[i:j]` copies j − i items, so it's O(j − i) in time and memory. Slicing inside a loop, like `a[1:]` in a recursion, quietly turns O(n) into O(n²); pass indexes instead.

</details>

### Iterators and generators

**93.** What does this print?

```python
g = (x * x for x in range(3))
print(list(g), list(g))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[0, 1, 4] []
```

A generator runs once. After that it's exhausted, and stays empty.

</details>

**94.** What does this print?

```python
def gen():
    print("start")
    yield 1
    print("end")

g = gen()
print("made")
print(next(g))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
made
start
1
```

Calling a generator function runs nothing. Each `next` runs up to the next `yield`; `"end"` would print on the following `next`.

</details>

**95.** What does this print?

```python
it = iter([1, 2])
next(it)
next(it)
next(it)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
StopIteration
```

A `for` loop catches `StopIteration` for you. `next(it, None)` returns a default instead.

</details>

**96.** What does this print?

```python
def f():
    yield from range(2)
    yield 9

print(list(f()))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[0, 1, 9]
```

`yield from` hands over every item of another iterable.

</details>

**97.** What's the difference between an iterable and an iterator?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

An iterable has `__iter__`, which returns a new iterator each time, so a list can be looped over many times. An iterator has `__next__`, and its `__iter__` returns itself, so it can be used only once.

</details>

**98.** What does this print?

```python
print(list(zip("ab", [1, 2, 3])), dict(zip("ab", [1, 2])))
r = range(10**12)
print(len(r), 5 in r)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[('a', 1), ('b', 2)] {'a': 1, 'b': 2}
1000000000000 True
```

`zip` stops at the shortest input. A `range` is lazy: it stores start, stop and step, and `in` is arithmetic.

</details>

### Scope and closures

**99.** What does this print?

```python
fs = [lambda: i for i in range(3)]
print([f() for f in fs])
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[2, 2, 2]
```

Closures look up `i` when called, not when created, and by then it's 2. Capture the current value: `lambda i=i: i`.

</details>

**100.** What does this print?

```python
x = 1

def f():
    print(x)
    x = 2

f()
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
UnboundLocalError: cannot access local variable 'x' where it is not associated with a value
```

Assigning to `x` anywhere in a function makes `x` local for the whole function, even before the assignment.

</details>

**101.** What does this print?

```python
def counter():
    n = 0
    def inc():
        nonlocal n
        n += 1
        return n
    return inc

c = counter()
c()
print(c())
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
2
```

`nonlocal` lets an inner function rebind a variable of the enclosing function; each `counter()` gets its own `n`.

</details>

**102.** In what order does Python look up a name?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

LEGB: the Local function, then Enclosing functions, then the module's Globals, then Built-ins. That's why naming a variable `list` or `id` hides the built-in in that scope.

</details>

**103.** What does this print?

```python
x = "outer"
squares = [x for x in range(3)]
print(x)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
outer
```

A comprehension has its own scope, so its loop variable doesn't leak.

</details>

### Decorators

**104.** What does `@dec` above `def f` do?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

It runs `f = dec(f)` once, when the function is defined. Whatever `dec` returns replaces `f`.

</details>

**105.** Write a decorator that prints a function's name each time it's called, keeping the name and docstring.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
import functools

def logged(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        print("calling", fn.__name__)
        return fn(*args, **kwargs)
    return wrapper

@logged
def area(w, h):
    return w * h

print(area(2, 3), area.__name__)
```

It prints:

```text
calling area
6 area
```

Without `functools.wraps`, `area.__name__` would be `"wrapper"`.

</details>

**106.** What does this print?

```python
def a(fn):
    print("a")
    return fn

def b(fn):
    print("b")
    return fn

@a
@b
def g():
    pass
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
b
a
```

Decorators apply bottom up: `g = a(b(g))`. And they run at definition time, before `g` is ever called.

</details>

**107.** Write `@retry(times=3)`, which calls the function again when it raises, up to 3 attempts.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
import functools

def retry(times):
    def decorate(fn):
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            for attempt in range(times):
                try:
                    return fn(*args, **kwargs)
                except Exception:
                    if attempt == times - 1:
                        raise
        return wrapper
    return decorate

calls = []

@retry(times=3)
def flaky():
    calls.append(1)
    if len(calls) < 3:
        raise IOError("again")
    return "ok"

print(flaky(), len(calls))
```

It prints:

```text
ok 3
```

A decorator with arguments is a function that returns a decorator: three levels.

</details>

### Context managers

**108.** What does this print?

```python
class CM:
    def __enter__(self):
        print("enter")
        return "v"

    def __exit__(self, exc_type, exc, tb):
        print("exit")
        return False

with CM() as v:
    print(v)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
enter
v
exit
```

`as` binds what `__enter__` returns, not the manager itself.

</details>

**109.** What does this print?

```python
class Quiet:
    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc, tb):
        return True

with Quiet():
    raise ValueError("boom")
print("after")
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
after
```

`__exit__` returning True swallows the exception.

</details>

**110.** What does this print?

```python
class A:
    def __init__(self, n):
        self.n = n

    def __enter__(self):
        print("enter", self.n)

    def __exit__(self, *exc):
        print("exit", self.n)

with A(1), A(2):
    pass
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
enter 1
enter 2
exit 2
exit 1
```

Several managers exit in reverse order, like nested `with` blocks.

</details>

**111.** Write a timer as a context manager with `contextlib`.

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```python
import time
from contextlib import contextmanager

@contextmanager
def timer(label):
    start = time.perf_counter()
    try:
        yield
    finally:
        ms = (time.perf_counter() - start) * 1000
        print(f"{label}: {ms:.0f} ms")

with timer("sleep"):
    time.sleep(0.01)
```

It prints:

```text
sleep: 13 ms
```

Code before `yield` is `__enter__`, code after is `__exit__`. The `finally` makes it run even if the block raises. The time printed varies from run to run.

</details>

**112.** What does this print?

```python
from contextlib import suppress

with suppress(KeyError):
    {}["x"]
    print("not reached")
print("ok")
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
ok
```

The rest of the block is skipped once the exception is raised.

</details>

### Classes in depth

**113.** What does this print?

```python
class A:
    def f(self): return "A"
class B(A):
    def f(self): return "B" + super().f()
class C(A):
    def f(self): return "C" + super().f()
class D(B, C):
    def f(self): return "D" + super().f()

print(D().f(), [k.__name__ for k in D.__mro__])
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
DBCA ['D', 'B', 'C', 'A', 'object']
```

`super()` means the next class in the method resolution order, not the parent: B's `super()` is C here.

</details>

**114.** What does this print?

```python
class Temp:
    def __init__(self):
        self._c = 0

    @property
    def c(self):
        return self._c

t = Temp()
print(t.c)
t.c = 5
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
0
AttributeError: property 'c' of 'Temp' object has no setter
```

A property without a setter is read-only. Add one with `@c.setter`.

</details>

**115.** What does this print?

```python
class P:
    __slots__ = ("x",)

p = P()
p.x = 1
p.y = 2
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
AttributeError: 'P' object has no attribute 'y' and no __dict__ for setting new attributes
```

`__slots__` replaces the per-instance `__dict__` with fixed fields: less memory, no new attributes.

</details>

**116.** What does this print?

```python
class A:
    items = []

a, b = A(), A()
a.items.append(1)
print(b.items)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[1]
```

A class attribute is shared by every instance. Create per-instance state in `__init__`.

</details>

**117.** What does this print?

```python
class Shape:
    @classmethod
    def make(cls):
        return cls()

class Square(Shape):
    pass

print(type(Square.make()).__name__)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
Square
```

A classmethod receives the class it was called on, so it builds subclasses correctly.

</details>

### Memory and identity

**118.** What does `b = a` do?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

It binds the name `b` to the same object as `a`. Assignment never copies. Changing the object through either name shows through both; rebinding one name doesn't affect the other.

</details>

**119.** What does this print?

```python
a = [1]
b = a
b += [2]
t = (1,)
u = t
u += (2,)
print(a, t)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[1, 2] (1,)
```

`+=` changes a list in place, but builds a new tuple, because tuples are immutable.

</details>

**120.** What does this print?

```python
def f(lst):
    lst.append(1)
    lst = [9]

x = []
f(x)
print(x)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[1]
```

The function gets a reference to the same list. Appending changes it; rebinding `lst` only changes the local name.

</details>

**121.** What does this print?

```python
print([] == [], [] is [], None is None)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
True False True
```

`==` compares values; `is` compares identity. Use `is` only for singletons like `None`.

</details>

**122.** What does this print?

```python
import copy

a = [[1]]
b = copy.deepcopy(a)
b[0].append(2)
print(a)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[[1]]
```

`deepcopy` copies nested objects too.

</details>

**123.** How does CPython free memory?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

Every object counts the references to it; when the count reaches zero it's freed at once. Reference cycles, like two objects pointing at each other, never reach zero, so a cycle collector (`gc`) finds and frees them now and then.

</details>

### Concurrency

**124.** Threads, processes or `asyncio`: which, when?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

Threads for waiting on I/O with blocking libraries. Processes (`ProcessPoolExecutor`) for CPU-heavy Python, since each has its own interpreter. `asyncio` for thousands of concurrent I/O waits in one thread, when the libraries support `await`.

</details>

**125.** What does the GIL do, and what doesn't it do?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

In standard CPython, only one thread runs Python bytecode at a time, so threads don't speed up CPU-bound Python. It's released while waiting on I/O and inside many C extensions. It doesn't make your code thread-safe: a thread can switch between any two steps. Python 3.13 also offers an optional build without the GIL.

</details>

**126.** What does this print?

```python
import asyncio

async def work(n, delay):
    await asyncio.sleep(delay)
    return n

async def main():
    return await asyncio.gather(work(1, 0.02), work(2, 0.01))

print(asyncio.run(main()))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
[1, 2]
```

`gather` runs them concurrently and returns results in argument order, not finishing order.

</details>

**127.** What does this print?

```python
async def f():
    return 1

print(type(f()).__name__)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
coroutine
```

Calling an `async def` function only creates a coroutine; it runs when awaited. Python warns that this one was never awaited.

</details>

**128.** What happens if a coroutine calls `time.sleep(1)`?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

The whole event loop stops for a second, and every other task waits. Use `await asyncio.sleep(1)`, and push blocking calls to a thread with `await asyncio.to_thread(fn)`.

</details>

**129.** What can you pass to a `ProcessPoolExecutor`?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

Only things that can be pickled: arguments, return values and the function itself. So use functions defined at module level, not lambdas or nested functions, and send small data, since everything is copied between processes.

</details>
