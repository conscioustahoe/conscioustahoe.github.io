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

`a[-2:]` starts two from the end and runs to the end. `a[::-1]` is a reversed copy, so its first two items are 5 and 4. `a[1:4:2]` takes indexes 1 and 3: the stop is excluded, and the step is 2.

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

`sort()` changes `a` itself and returns `None`, so `b` is `None`. Use `sorted(a)` when you want a new list back.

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

`[0] * 3` builds one row, and the outer `* 3` copies the *reference* to it three times. All three rows are the same list, so one change shows in all of them. Build rows separately: `[[0] * 3 for _ in range(3)]`.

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

Plain names take one item each from their end, and the starred name takes whatever is left, always as a list. So `rest` is `[2, 3]`; from `"abc"`, `init` is `['a', 'b']` and `last` is `'c'`.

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

`append([3])` adds the list as a single item, so `[3]` appears nested. `extend([4])` adds each item, so `4` appears flat. `insert(0, 0)` puts 0 at the front.

</details>

**6.** What does this print?

```python
print([1, 2] < [1, 2, 0], (1, "b") < (1, "c"), [] or "empty")
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
True True empty
```

Lists compare item by item, and `[1, 2]` runs out first: a shorter prefix is smaller. The tuples tie on 1, so `"b" < "c"` decides. `[]` is falsy, so `or` returns its right side.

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

`get("b")` returns `None` and `get("b", 0)` returns 0, and neither inserts anything. `setdefault` finds `"b"` missing, inserts `[]` and returns it, so the dict printed last has `"b"`.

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

Dicts keep insertion order. Deleting `"b"` removes it, and setting it again adds it at the end: a, c, b. Changing the value of an existing key wouldn't move it.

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

`x | y` starts from `x` and overwrites with `y`, so `"b"` is 3. `{**y, **x}` starts from `y` and overwrites with `x`, so `"b"` is 2, and keys keep the order they first appeared in.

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

With a default, `pop` returns it when the key is missing, so it prints `none`. Without one, a missing key raises `KeyError`.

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

`&` keeps items in both sets, `|` items in either, `-` items in `a` but not `b`, and `^` items in exactly one of them.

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

`defaultdict(list)` creates an empty list the first time a team is seen, so the loop can append without checking first.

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

`max(d, key=d.get)` loops over the keys and compares their values, so it returns `"b"`, the key with the biggest value. `items()` gives `(key, value)` pairs, and sorting by `-value` puts the larger value first.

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

With no argument, `split` treats any run of whitespace as one separator and ignores it at the ends. With `" "`, every single space splits, so the leading, doubled and trailing spaces leave empty strings.

</details>

**15.** What does this print?

```python
print("-".join(["a", "b"]), "x".join("abc"))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
a-b axbxc
```

`join` puts the separator between items. `"x".join("abc")` loops over the string's characters, so `x` goes between `a`, `b` and `c`.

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

`partition` splits at the first `=` only and always returns three parts: before, the separator, after. `rsplit(".", 1)` splits once, starting from the right, so only the last dot counts.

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

`strip("x")` removes `x` characters from both ends until it meets something else. `removeprefix("ab")` removes that exact prefix once, leaving `"c"`. `strip()` with no argument removes whitespace, `\n` included.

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

`.2f` rounds to two decimals. `>3` right-aligns in a width of 3, `03` pads with zeros to a width of 3, `,` adds thousands separators, and `<4` left-aligns in a width of 4.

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

`find` returns -1 because `"z"` isn't there, and `"c"` is at index 2. `index` does the same search, but raises `ValueError` instead of returning -1.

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

Strings are immutable, so assigning to an index raises `TypeError`. Build a new string instead: `"z" + s[1:]`.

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

"banana" has three a's, two n's and one b, and `most_common(2)` returns the top two. A missing key reads as 0, and isn't added.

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

`a - b` subtracts per key: `a` becomes 3 − 1 = 2, and `b` becomes 1 − 2 = −1, which is dropped, since subtraction keeps only positive counts. `a + b` adds per key.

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

The deque holds at most 3. `append(4)` adds on the right and drops 1 from the left: `[2, 3, 4]`. `appendleft(0)` adds on the left and drops 4 from the right: `[0, 2, 3]`.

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

`rotate(1)` shifts everything one step to the right, so the last item wraps around to the front. `rotate(-1)` goes the other way.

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

`d["a"] += 1` reads 0 for the missing key, then stores 1. Reading `d["b"]` also creates it, with 0, so the dict ends up with both keys. Use `"b" in d` to check without inserting.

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

`move_to_end` marks a key as the most recent by moving it to the back. `popitem(last=False)` removes from the front: the least recently used. Those are an LRU cache's two moves.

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

`heapify` arranges the list so the smallest item is at `h[0]`. After pushing 2, pops come out smallest first: 1, then 2. The rest of the list isn't sorted, only arranged as a heap.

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

`heapq` only has a min-heap. Pushing −3, −7 and −5 puts −7 on top, and negating it again gives 7, the largest original value.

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

Both tuples have priority 1, so Python compares their second items, and `"a" < "b"`.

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

The priorities tie, so Python compares the dicts next, and dicts have no order. Add a counter as a tie-breaker so the items are never compared: `(priority, next(counter), item)`.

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

`nlargest(2, ...)` gives the two biggest, biggest first. `nsmallest(2, "dbca")` loops over the characters and gives the two smallest, `a` and `b`. Both take a `key=` too.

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

The key `(-count, word)` sorts by count, biggest first, then alphabetically. Here `the`, `cat` and `a` all appear twice, so `a` and `cat` win on the alphabet. `sorted(...)[:k]` works too, at O(n log n).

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

`bisect_left(a, 20)` is 1, the index of the first 20; `bisect_right(a, 20)` is 3, just after the last one. 5 would go at the front, index 0, and 99 at the end, index 4.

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

`insort` finds the spot with a binary search, then inserts there. The search is O(log n), but inserting shifts every item after it: O(n).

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

`bisect_right(times, t)` counts the times at or before `t`, so 1 less is the index of the last of them. For 20 that's index 0, `"a"`; for 5 it's −1, so there's no value yet.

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

`bisect_right(a, 5)` is 4, the number of items at or below 5. `bisect_left(a, 3)` is 1, the number below 3. The difference, 3, counts the items from 3 to 5: 3, 3 and 5.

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

The key turns the list into `[1, 5]`, and 3 would go between them, at index 1. The value you search for is compared with `key(item)`, so pass the bare 3, not a tuple. `key=` needs Python 3.10 or later.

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

Strings compare by character code, and every uppercase letter comes before every lowercase one, so `"C"` sorts first. With `key=str.lower`, they compare as `"b"`, `"c"` and `"a"`.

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

The key is `(-age, name)`: older first, because of the minus, then names in order for the two people aged 30. Negating only works for numbers.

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

Sorting is stable: items that tie keep their current order. Sorting by name first, then by age descending, leaves the two 30-year-olds in name order. This mixes directions for any type, even strings.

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

Plain sorting compares strings character by character, and `"1" < "2"`, so `"t10"` comes before `"t2"`. The key separates the letter and turns the rest into a number, so 2 comes before 10.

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

Comparing `a + b` with `b + a` decides which order gives the bigger number: `"34" + "3"` beats `"3" + "34"`. `cmp_to_key` turns that old-style compare function into a key.

</details>

**43.** What does this print?

```python
print(sorted({"b": 1, "a": 2}), min([], default=0), max("abc"))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
['a', 'b'] 0 c
```

`sorted` on a dict sorts its keys. `min([])` would raise on an empty list, but `default=0` gives 0. `max("abc")` compares characters, and `"c"` is the largest.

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

`groupby` starts a new group whenever the value changes, so the a's at the start and the end are separate groups. Sort first to group all equal items together.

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

`accumulate` gives running totals: 1, then 1 + 2, then 1 + 2 + 3. With `max`, it gives the running maximum, which stays 3 after the first item.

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

`pairwise` gives each item with the next one. `chain` joins iterables end to end. `count(5)` counts up from 5 forever, and `islice` takes just its first 3 items.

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

`combinations` picks 2 without caring about order, so it has ab but not ba. `permutations` counts every order of 3 items: 3 × 2 × 1 = 6. `product(repeat=2)` allows repeats and order: all 2 × 2 = 4 pairs.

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

`@cache` stores each `fib(n)` the first time it's computed, so the recursion runs once per n: 81 entries, for 0 to 80. Without it, `fib(80)` would take billions of calls. Arguments must be hashable.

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

`reduce` folds the list with the function: ((1 × 2) × 3) × 4 = 24. `partial` fixes `base=2`, so the new function reads `"101"` as binary: 5.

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

`y` defaults to 0, so `Point(1)` is `Point(x=1, y=0)`. The generated `__eq__` compares the fields, so the two points are equal. A dataclass writes `__init__`, `__repr__` and `__eq__` for you.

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

A list default would be shared by every instance, so dataclasses refuse it when the class is defined. `field(default_factory=list)` creates a new list for each instance.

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

`order=True` compares instances like tuples of their fields: `major` first, then `minor`. So (0, 9) comes before (1, 0), which comes before (1, 2).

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

`frozen=True` makes instances immutable, so they can be hashed safely. `Key(1)` equals `k` and hashes the same, so it finds the dict entry. Assigning to a field raises.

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

A member prints as `State.TODO`; its `.name` is `"TODO"`, and `auto()` numbers from 1, so `DONE.value` is 2. `State["DONE"]` looks a member up by name. A plain `Enum` member never equals a string; `StrEnum` members do.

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

Without `__eq__`, `==` falls back to `is`, and these are two different objects. A dataclass would compare the fields instead.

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

Defining `__eq__` sets `__hash__` to `None`, because the default hash, based on identity, would no longer agree with your `==`. A set needs hashes, so this raises.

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

`print(A())` uses `__str__`. A list shows its items with `__repr__`, and `!r` in an f-string asks for `__repr__` explicitly.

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

The return value is ready, but `finally` runs on the way out, so `finally` prints first. Then `print` gets the returned `"try"`.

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

`except KeyError` catches subclasses, so it catches `NotFound`. Printing a `KeyError` shows its argument in quotes, because its message is the repr of the missing key.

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

`int("x")` raises, so the `except` block prints the error's message, and `else` is skipped. `else` runs only when the `try` block raised nothing.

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

The default list is created once, when `def` runs, and every call without `acc` reuses it. The first call left 1 in it. Use `acc=None`, then `if acc is None: acc = []`.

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

A dict can't change size while it's being iterated, so Python stops with `RuntimeError`. Loop over a copy of the keys instead: `for k in list(d):`.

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

When the first 2 is removed, the second 2 moves into its index, and the loop moves on past it, so one 2 survives. Build a new list instead: `[v for v in x if v != 2]`.

</details>

**64.** What does this print?

```python
print(-7 // 2, -7 % 2, int(-7 / 2), divmod(7, -2))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
-4 1 -3 (-4, -1)
```

`//` rounds down, toward minus infinity, so −7 // 2 is −4, and `%` gives 1, since −4 × 2 + 1 = −7. `int(-3.5)` truncates toward zero: −3. `divmod(7, -2)` also rounds down, to −4, leaving −1.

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

`copy()` makes a new outer list holding the same inner objects. Setting `b[0]` changes only `b`, but `b[1]` and `a[1]` are the same list, so the append shows in `a`.

</details>

**66.** What does this print?

```python
print(0.1 + 0.2 == 0.3, round(2.5), round(3.5))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
False 2 4
```

0.1 and 0.2 have no exact binary form, and their sum is 0.30000000000000004. `round` sends halves to the even neighbor: 2.5 to 2, 3.5 to 4. Compare floats with `math.isclose`.

</details>

**67.** What does this print?

```python
print(1 == 1.0, True + True, bool("False"), bool([]))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
True 2 True False
```

`1 == 1.0` compares values. `bool` is a subclass of `int`, so `True + True` is 2. Any non-empty string is truthy, even `"False"`; an empty list is falsy.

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

Splitting `"/a//b/"` on `/` cuts before `a`, between the two slashes and after `b`, leaving empty strings in those places. Filter them out before walking a path.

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

Empty parts and `.` change nothing, `..` pops the last name (but never past the root), and any other name is pushed. So the results are `/a/c` and `/x`.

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

`normpath` resolves `.` and `..` as text, without looking at a disk. `join` adds a separator, but when a later part is absolute, it throws away everything before it. Use `posixpath` for `/` paths on any OS.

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

`shlex.split` follows shell rules, so the quoted `"my file.txt"` stays one argument, without its quotes. `str.split` would cut it at the space.

</details>

**72.** What does this print?

```python
print("12".isdigit(), "-3".isdigit(), int(" 7 "), int("0x1f", 16))
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
True False 7 31
```

`isdigit` checks for digit characters only, so the minus sign makes it False. `int()` ignores surrounding whitespace, and base 16 accepts the `0x` prefix: `0x1f` is 31.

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

`getattr(self, name, None)` finds the method with the command's name, or `None` for an unknown command, which becomes an error message. A dict from names to functions works the same way, and makes the allowed commands explicit.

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

Each `case` matches the list's shape: `["ls"]` only a one-item list, `["ls", path]` exactly two items, binding the second. `"cp a"` has two items, so it misses `["cp", src, dst]` and falls through to `_`.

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

Four threads each add 1,000. The lock makes each read, add and write happen as one step, so the total is exactly 4,000. `with lock:` releases the lock even if the block raises.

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

Each thread appends its number, and the `join`s wait until all three are done before printing. The threads may finish in any order, which is why the result is sorted. `list.append` itself is safe across threads.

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

`map` returns results in input order, whatever order the threads finish in. `submit` returns a future at once; `result()` waits for it, and re-raises any exception from the task.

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

The consumer blocks on `get` until an item arrives, prints it, and stops when it gets the `None` sentinel. `Queue` does its own locking, so neither side needs a lock.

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

A dict finds a key by its hash. A list can change after it's inserted, and its hash would change with it, so lists aren't hashable at all. Use a tuple as the key.

</details>

**84.** What does this print?

```python
print({1: "a", 1.0: "b", True: "c"})
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
{1: 'c'}
```

`1`, `1.0` and `True` are equal and hash the same, so they're one key. The first key object, `1`, stays; each later assignment replaces the value, so the last one, `"c"`, wins.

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

Equal tuples hash the same. A tuple's hash combines the hashes of its items, so a list inside makes the whole tuple unhashable.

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

The first `list(g)` runs the generator to the end. A generator can't restart, so the second `list(g)` gets nothing.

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

Calling `gen()` only creates the generator, so `made` prints first. `next(g)` runs the body up to the first `yield`, printing `start` and returning 1. `end` would print on the next `next`.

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

Two `next` calls use up both items, and the third finds nothing left, so it raises `StopIteration`. A `for` loop catches it for you; `next(it, None)` returns a default instead.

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

`yield from range(2)` yields 0 and 1, one at a time, and then the function continues to `yield 9`.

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

`zip` stops at the shortest input, so the 3 is dropped. A `range` stores only its start, stop and step, so a trillion-item range costs nothing, and `in` is a quick calculation.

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

Each lambda looks up `i` when it's called, not when it was created, and by then the loop has finished with `i` at 2. Capture the current value as a default: `lambda i=i: i`.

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

Because `f` assigns to `x`, Python treats `x` as local for the whole function, so `print(x)` reads a local that has no value yet. Add `global x` if you mean the module's `x`.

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

`nonlocal n` lets `inc` change the `n` of the `counter()` call that created it, and that `n` lives on between calls. So the two calls to `c()` return 1, then 2.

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

A comprehension runs in its own scope, so its loop variable `x` doesn't overwrite the outer `x`.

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

The decorator's `wrapper` replaces `area`: it prints, then calls the original. `functools.wraps` copies the original's name and docstring onto it; without it, `area.__name__` would be `"wrapper"`.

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

Decorators apply bottom up, `g = a(b(g))`, so `b` runs first. Both print when `g` is defined, before it's ever called.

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

`retry(times=3)` returns the decorator, which wraps `flaky`. The wrapper catches the first two failures and returns on the third try, so `calls` reaches 3. A decorator with arguments is a function that returns a decorator: three levels.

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

`with` calls `__enter__` and binds what it returns, `"v"`, to the `as` name. The block prints it, and leaving the block calls `__exit__`.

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

An exception in the block is passed to `__exit__`, and returning `True` tells Python it's handled, so it's swallowed and the code goes on.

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

`with A(1), A(2)` is the same as nesting `A(2)` inside `A(1)`: they're entered in order and exited in reverse.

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

Code before `yield` runs on entering the block, and code after it runs on leaving. The `finally` makes the timing print even if the block raises. The time printed varies from run to run.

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

`{}["x"]` raises `KeyError`, which skips the rest of the block. `suppress` swallows it at the end of the `with`, so `ok` prints.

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

`D.__mro__` lists the order Python searches: D, B, C, A. Each `super()` moves to the next class in that list, so B's `super()` is C, not A, and the strings join up as DBCA.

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

Reading `t.c` calls the getter and returns 0. The property has no setter, so assigning to it raises `AttributeError`. Add one with `@c.setter`.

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

`__slots__` gives instances fixed fields instead of a `__dict__`. `x` is a slot, so setting it works; `y` isn't, and there's nowhere to put it.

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

`items` belongs to the class, so `a.items` and `b.items` are the same list. Create lists for each instance in `__init__`.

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

Called on `Square`, the classmethod receives `Square` as `cls`, so `cls()` builds a `Square`, not a `Shape`.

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

For a list, `+=` changes the list in place, and `a` and `b` are the same list. A tuple can't change, so `+=` builds a new tuple and rebinds only `u`.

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

`lst` and `x` start as the same list, so the append shows in `x`. `lst = [9]` then points the local name at a new list, which `x` never sees.

</details>

**121.** What does this print?

```python
print([] == [], [] is [], None is None)
```

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

```text
True False True
```

Two empty lists are equal in value but are separate objects, so `==` is True and `is` is False. There's only one `None`, so `is` is True.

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

`deepcopy` copies the inner list too, so appending to `b[0]` leaves `a` alone.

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

`gather` runs both at once. `work(2, 0.01)` finishes first, but results come back in argument order: `[1, 2]`. The whole thing takes about 0.02 s, not 0.03 s.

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

Calling an `async def` function doesn't run its body; it creates a coroutine object, which runs only when awaited. Python warns that this one was never awaited.

</details>

**128.** What happens if a coroutine calls `time.sleep(1)`?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

The whole event loop stops for a second, and every other task waits. Use `await asyncio.sleep(1)`, and push blocking calls to a thread with `await asyncio.to_thread(fn)`.

</details>

**129.** What can you pass to a `ProcessPoolExecutor`?

<details class="answer"><summary><span class="show">Show answer</span><span class="hide">Hide answer</span></summary>

Only things that can be pickled: arguments, return values and the function itself. So use functions defined at module level, not lambdas or nested functions, and send small data, since everything is copied between processes.

</details>
