+++
title = "Problems"
description = "Small coding problems in Python, built one part at a time, with tests for each part."
weight = 2

[extra]
subtitle = "Small coding problems in Python, built one part at a time."
status = "2 build · 3 pattern"
+++

Each problem comes in parts, and only part 1 shows at first. Write your code in a file, paste the part's tests under it, and run it. When they pass, open the next part, which builds on what you have. Hints for each part, edge cases and a design that works, stay hidden until you want them.

**Build problems:** [Task tracker](#task-tracker) · [In-memory file system](#in-memory-file-system)

**Pattern problems:** [Task order](#task-order) · [Value at a time](#value-at-a-time) · [Top words](#top-words)

## Build problems

A small system built in parts. Give yourself 30 minutes for the whole problem.

### Task tracker

A tracker for tasks that depend on each other, like the plan of an agent working through a job. 5 parts.

**Part 1 · Tasks**

Write a class `TaskTracker` with:

- `add(task_id, title)`: add a task, with status `"todo"`. Raise `ValueError` if the id is taken.
- `complete(task_id)`: mark it `"done"`. Raise `KeyError` for an unknown id, and `ValueError` if it isn't `"todo"`.
- `status(task_id)`: its status.
- `list_tasks()`: a list of `(id, title, status)`, in the order the tasks were added.

Tests to paste under your code:

```python
def raises(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return True
    return False

t = TaskTracker()
t.add("spec", "Write the spec")
t.add("code", "Write the code")
assert t.status("spec") == "todo"
t.complete("spec")
assert t.status("spec") == "done"
assert t.list_tasks() == [("spec", "Write the spec", "done"),
                          ("code", "Write the code", "todo")]
assert raises(ValueError, t.add, "spec", "Again")
assert raises(KeyError, t.complete, "nope")
assert raises(ValueError, t.complete, "spec")
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- Adding an id twice.
- Completing an unknown task, and completing one twice.
- `list_tasks` on an empty tracker returns `[]`.

**A design that works**

A dict from id to title and one from id to status. Dicts keep insertion order, so `list_tasks` is a loop over the ids.

</details>

<details class="next"><summary><span class="show">Show part 2</span><span class="hide">Hide part 2</span></summary>

**Part 2 · Dependencies**

`add` takes an optional list of ids the task depends on: `add(task_id, title, deps=())`. Every dependency must already exist, or raise `ValueError`.

A `"todo"` task whose dependencies aren't all `"done"` has status `"blocked"`, and completing it raises `ValueError`. Add `ready()`: the ids of tasks that can be done now (status `"todo"`), in the order they were added.

Tests to paste under your code:

```python
t = TaskTracker()
t.add("spec", "Write the spec")
t.add("code", "Write the code", deps=["spec"])
t.add("test", "Write tests", deps=["spec"])
t.add("ship", "Ship it", deps=["code", "test"])
assert t.status("code") == "blocked"
assert t.ready() == ["spec"]
assert raises(ValueError, t.complete, "code")
t.complete("spec")
assert t.ready() == ["code", "test"]
t.complete("code")
assert t.status("ship") == "blocked"
assert raises(ValueError, t.add, "docs", "Docs", ["nope"])
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- A task with several dependencies is ready only when all are done.
- A failed `add` must leave nothing behind: check every dependency before storing anything.
- Is "blocked" stored, or worked out when asked? Storing it means updating it every time something completes.

**A design that works**

Store each task's list of dependencies, and store only `"todo"` or `"done"` as its state. Work out `"blocked"` in `status` by checking the dependencies, so it's never stale.

</details>

<details class="next"><summary><span class="show">Show part 3</span><span class="hide">Hide part 3</span></summary>

**Part 3 · Changing dependencies**

Add `add_dependency(task_id, dep_id)`, which makes an existing task depend on another. Raise `KeyError` if either is unknown. Raise `ValueError` if it would create a cycle, including a task depending on itself, and leave the tracker unchanged.

Tests to paste under your code:

```python
t = TaskTracker()
for name in "abc":
    t.add(name, name.upper())
t.add_dependency("b", "a")
t.add_dependency("c", "b")
assert t.status("c") == "blocked"
assert raises(ValueError, t.add_dependency, "a", "c")
assert raises(ValueError, t.add_dependency, "a", "a")
assert t.ready() == ["a"]
assert raises(KeyError, t.add_dependency, "a", "zz")
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- A cycle can be long: a → b → c → a.
- Adding the same dependency twice.
- Rejecting must not leave a half-added edge.

**A design that works**

Adding "`task` depends on `dep`" makes a cycle exactly when `dep` already depends on `task`, directly or indirectly. Check that with a DFS or BFS from `dep` along dependencies before adding the edge.

</details>

<details class="next"><summary><span class="show">Show part 4</span><span class="hide">Hide part 4</span></summary>

**Part 4 · Failure**

Add `fail(task_id)`, for a task that is `"todo"` or `"blocked"`; otherwise raise `ValueError`. The task becomes `"failed"`, and every task that depends on it, directly or indirectly, and isn't done becomes `"skipped"`. Completing a failed or skipped task raises `ValueError`, and neither is ever ready.

Tests to paste under your code:

```python
t = TaskTracker()
t.add("fetch", "Fetch data")
t.add("clean", "Clean data", deps=["fetch"])
t.add("chart", "Draw chart", deps=["clean"])
t.add("notes", "Write notes")
t.fail("fetch")
assert t.status("fetch") == "failed"
assert t.status("clean") == "skipped"
assert t.status("chart") == "skipped"
assert t.ready() == ["notes"]
assert raises(ValueError, t.complete, "chart")
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- Skipping has to reach indirect dependents too, not just direct ones.
- A done task stays done.
- A task depending on two tasks, one of which failed.

**A design that works**

Dependencies point backwards, from a task to what it needs. To find dependents, either keep a reverse map from each task to the tasks that need it and BFS from the failed task, or repeat a pass over all tasks until nothing changes.

</details>

<details class="next"><summary><span class="show">Show part 5</span><span class="hide">Hide part 5</span></summary>

**Part 5 · Render for a model**

Add `render()`, which returns the tracker as text for a language model to read: one line per task, each task after all of its dependencies, and otherwise in the order added. A line is `MARK id: title`, plus ` (needs a, b)` if it has dependencies, listed in the order they were added. Marks: `[x]` done, `[ ]` ready, `[~]` blocked, `[!]` failed, `[-]` skipped.

Tests to paste under your code:

```python
t = TaskTracker()
t.add("b", "Build")
t.add("a", "Plan")
t.add("c", "Check", deps=["b"])
t.add("d", "Deploy", deps=["c"])
t.add_dependency("b", "a")
t.complete("a")
assert t.render() == "\n".join([
    "[x] a: Plan",
    "[ ] b: Build (needs a)",
    "[~] c: Check (needs b)",
    "[~] d: Deploy (needs c)",
])
t.fail("c")
assert t.render().splitlines()[2:] == [
    "[!] c: Check (needs b)",
    "[-] d: Deploy (needs c)",
]
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- `add_dependency` can make an earlier task depend on a later one, so the order added isn't enough.
- Ties: when several tasks could come next, take the one added first.

**A design that works**

A topological sort. The simple version: repeatedly scan the tasks in the order added and take the first one whose dependencies are all placed. That's O(n²), fine here; Kahn's algorithm with a heap keyed on the order added is the O(n log n) version.

</details>

</details>
</details>
</details>
</details>

### In-memory file system

A file system held in memory, driven first by methods and then by text commands. 5 parts.

**Part 1 · Directories**

Write a class `FileSystem`, starting with an empty root `/`. Paths are absolute.

- `mkdir(path)`: create a directory. Raise `FileExistsError` if it exists, and `FileNotFoundError` if its parent doesn't.
- `ls(path)`: the sorted names inside a directory. Raise `FileNotFoundError` if the path doesn't exist.

Tests to paste under your code:

```python
def raises(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return True
    return False

fs = FileSystem()
fs.mkdir("/a")
fs.mkdir("/a/b")
fs.mkdir("/c")
assert fs.ls("/") == ["a", "c"]
assert fs.ls("/a") == ["b"]
assert raises(FileExistsError, fs.mkdir, "/a")
assert raises(FileNotFoundError, fs.mkdir, "/x/y")
assert raises(FileNotFoundError, fs.ls, "/nope")
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- `/` itself.
- `"/a/"` with a trailing slash, and `"//a"`.
- `mkdir("/")`.

**A design that works**

Nested dicts: a directory is a dict from name to child. Split the path on `/` and drop empty parts, then walk from the root.

</details>

<details class="next"><summary><span class="show">Show part 2</span><span class="hide">Hide part 2</span></summary>

**Part 2 · Files**

Add files:

- `write(path, content)`: create the file or replace its content. Raise `FileNotFoundError` if the parent directory is missing, and `IsADirectoryError` if the path is a directory.
- `read(path)`: its content. Raise `IsADirectoryError` for a directory.
- `ls` on a file returns `[its name]`.
- `mkdir(path, parents=True)` creates missing parents too, and doesn't fail if the directory exists.

Tests to paste under your code:

```python
fs = FileSystem()
fs.mkdir("/a/b/c", parents=True)
fs.write("/a/note.txt", "hi")
assert fs.read("/a/note.txt") == "hi"
fs.write("/a/note.txt", "bye")
assert fs.read("/a/note.txt") == "bye"
assert fs.ls("/a") == ["b", "note.txt"]
assert fs.ls("/a/note.txt") == ["note.txt"]
assert raises(IsADirectoryError, fs.read, "/a")
assert raises(IsADirectoryError, fs.write, "/a/b", "x")
assert raises(FileNotFoundError, fs.write, "/z/f", "x")
fs.mkdir("/a/b", parents=True)
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- `mkdir -p` through a path where one part is a file.
- Walking *through* a file, like `/a/note.txt/x`.

**A design that works**

Let a node be either a dict (directory) or a string (file contents). Every walk checks which one it has. A helper that returns `(parent_dict, last_name)` serves `mkdir`, `write` and the removals.

</details>

<details class="next"><summary><span class="show">Show part 3</span><span class="hide">Hide part 3</span></summary>

**Part 3 · Removing**

Add `rm(path)` for files and `rmdir(path)` for empty directories. `rm` on a directory raises `IsADirectoryError`; `rmdir` on a file raises `NotADirectoryError`, and on a directory that isn't empty raises `OSError`. A missing path raises `FileNotFoundError`.

Tests to paste under your code:

```python
fs = FileSystem()
fs.mkdir("/a/b", parents=True)
fs.write("/a/f", "x")
assert raises(IsADirectoryError, fs.rm, "/a/b")
assert raises(NotADirectoryError, fs.rmdir, "/a/f")
assert raises(OSError, fs.rmdir, "/a")
fs.rm("/a/f")
fs.rmdir("/a/b")
fs.rmdir("/a")
assert fs.ls("/") == []
assert raises(FileNotFoundError, fs.rm, "/a/f")
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- `rmdir("/")`.
- The error checks overlap (`IsADirectoryError` is an `OSError`), so order them from most to least specific.

**A design that works**

Both reuse the parent helper: find the parent dict, check the child's type, then `del parent[name]`.

</details>

<details class="next"><summary><span class="show">Show part 4</span><span class="hide">Hide part 4</span></summary>

**Part 4 · Working directory**

Add `cd(path)` and `pwd()`. Every method now accepts relative paths, resolved from the working directory, and paths may contain `.` and `..`; `..` at the root stays at the root. `ls()` with no argument lists the working directory. `cd` to a file raises `NotADirectoryError`. `rmdir` of the working directory or one of its parents raises `PermissionError`.

Tests to paste under your code:

```python
fs = FileSystem()
fs.mkdir("/home/ann", parents=True)
assert fs.pwd() == "/"
fs.cd("home")
fs.cd("ann")
assert fs.pwd() == "/home/ann"
fs.write("todo.txt", "milk")
assert fs.read("/home/ann/todo.txt") == "milk"
fs.cd("../..")
assert fs.ls() == ["home"]
fs.cd("/home/./ann/../ann")
assert fs.pwd() == "/home/ann"
assert raises(NotADirectoryError, fs.cd, "todo.txt")
fs.cd("/../..")
assert fs.pwd() == "/"
fs.mkdir("/tmp")
fs.cd("/tmp")
assert raises(PermissionError, fs.rmdir, "/tmp")
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- `cd` to a missing directory must leave the working directory unchanged.
- `..` at the root.

**A design that works**

Store the working directory as a list of names. Resolving a path starts from `[]` if it begins with `/`, else from a copy of that list, then applies each part: skip empty and `.`, pop on `..`, append anything else. Every method calls this one function first.

</details>

<details class="next"><summary><span class="show">Show part 5</span><span class="hide">Hide part 5</span></summary>

**Part 5 · Commands**

Add `run(line)`, which runs one text command and returns its output as a string: `mkdir [-p] path`, `ls [path]` (names joined by spaces), `write path text...` (the rest of the line is the content), `cat path`, `rm path`, `rmdir path`, `cd path` and `pwd`. Commands with no output return `""`. Errors don't raise: they return `"error: "` plus the exception's class name, and an unknown command returns `"error: unknown command NAME"`.

Tests to paste under your code:

```python
fs = FileSystem()
out = [fs.run(line) for line in [
    "mkdir -p /docs/old",
    "write /docs/a.txt hello world",
    "cd /docs",
    "ls",
    "cat a.txt",
    "pwd",
    "rmdir /docs",
    "cat missing.txt",
    "frobnicate",
]]
assert out == ["", "", "", "a.txt old", "hello world", "/docs",
               "error: OSError", "error: FileNotFoundError",
               "error: unknown command frobnicate"]
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- Content with spaces: split off the command and path only, not the whole line.
- A command missing its argument.

**A design that works**

`cmd, _, rest = line.partition(" ")`, then a dispatch: a `match`, or a dict from command name to a small handler. Wrap the call in one `try` that turns `OSError` into the error string.

</details>

</details>
</details>
</details>
</details>

## Pattern problems

One technique each. 10 to 15 minutes.

### Task order

Topological sort. One part.

**Part 1 · An order that works**

Write `task_order(n, before)`. Tasks are numbered `0` to `n - 1`, and each pair `(a, b)` in `before` means `a` must come before `b`. Return an order of all tasks that respects every pair, taking the smallest-numbered task whenever there's a choice, or `[]` if no order exists.

Tests to paste under your code:

```python
assert task_order(4, [(0, 1), (0, 2), (1, 3), (2, 3)]) == [
    0, 1, 2, 3]
assert task_order(3, [(2, 0)]) == [1, 2, 0]
assert task_order(2, [(0, 1), (1, 0)]) == []
assert task_order(1, []) == [0]
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- A cycle: you run out of free tasks before placing all n.
- Tasks that appear in no pair.

**A design that works**

Kahn's algorithm: count how many tasks must come before each one, start with every task whose count is 0, and each time you place a task, lower the counts of the tasks after it. A heap of free tasks gives the smallest-numbered one each time. O((n + e) log n).

</details>


### Value at a time

Binary search over sorted times. 2 parts.

**Part 1 · Times in order**

Write a class `TimeMap` with `set(key, value, t)` and `get(key, t)`, which returns the value set at the latest time at or before `t`, or `""` if there's none. For each key, `set` is called with increasing times.

Tests to paste under your code:

```python
m = TimeMap()
m.set("color", "red", 10)
m.set("color", "blue", 20)
assert m.get("color", 5) == ""
assert m.get("color", 10) == "red"
assert m.get("color", 15) == "red"
assert m.get("color", 99) == "blue"
assert m.get("size", 99) == ""
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- A time before the first one.
- A time exactly equal to one that was set.
- An unknown key.

**A design that works**

Per key, a list of times and a list of values, appended in order. `get` is `bisect_right(times, t) - 1`, O(log n).

</details>

<details class="next"><summary><span class="show">Show part 2</span><span class="hide">Hide part 2</span></summary>

**Part 2 · Times out of order**

Now `set` can be called with any time, in any order, and setting a time that already exists replaces its value.

Tests to paste under your code:

```python
m = TimeMap()
m.set("k", "late", 30)
m.set("k", "early", 10)
m.set("k", "middle", 20)
assert m.get("k", 25) == "middle"
m.set("k", "fixed", 20)
assert m.get("k", 25) == "fixed"
assert m.get("k", 10) == "early"
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- Replacing a value must not add a second entry for the same time.

**A design that works**

`insort` the time into the sorted list (O(n) per insert because of the shift), and keep values in a dict keyed by time. If sets far outnumber gets, append unsorted and sort lazily when a `get` arrives.

</details>

</details>

### Top words

Counting, then a heap. One part.

**Part 1 · The k most frequent**

Write `top_k(words, k)`: the `k` most frequent words, most frequent first, with ties in alphabetical order. If there are fewer than `k` distinct words, return them all.

Tests to paste under your code:

```python
words = "the cat and the dog and the bird".split()
assert top_k(words, 2) == ["the", "and"]
assert top_k(words, 4) == ["the", "and", "bird", "cat"]
assert top_k([], 3) == []
assert top_k(["b", "a"], 5) == ["a", "b"]
```

<details class="answer"><summary><span class="show">Show hints</span><span class="hide">Hide hints</span></summary>

**Edge cases**

- `k` larger than the number of distinct words.
- Ties that span the cut-off at position k.

**A design that works**

`Counter`, then `heapq.nsmallest(k, counts.items(), key=lambda kv: (-kv[1], kv[0]))`: O(n log k). Sorting everything is O(n log n) and also fine for small inputs.

</details>

