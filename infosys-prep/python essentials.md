# Python Essentials for DSA — A Java Developer's Bridge

> A mobile-friendly, example-driven quick reference from first Python submissions to efficient DSA patterns.

<a id="toc"></a>
## Table of Contents

- [How to use this guide](#how-to-use-this-guide)
- [Python vs Java mental model](#python-vs-java-mental-model)
- [Input output and entry point](#input-output-and-entry-point)
- [Core syntax and sequences](#core-syntax-and-sequences)
- [Enumeration zip and boolean scans](#enumeration-zip-and-boolean-scans)
- [Characters strings and parsing](#characters-strings-and-parsing)
- [Functions lambda and argument passing](#functions-lambda-and-argument-passing)
- [Functional programming and map filter reduce](#functional-programming-and-map-filter-reduce)
- [Sorting and ordering](#sorting-and-ordering)
- [Math arithmetic and integer pitfalls](#math-arithmetic-and-integer-pitfalls)
- [Bit operations and XOR](#bit-operations-and-xor)
- [Hash maps sets and counting](#hash-maps-sets-and-counting)
- [Stack queue and deque](#stack-queue-and-deque)
- [Heap and priority queue](#heap-and-priority-queue)
- [Binary search bisect and insertion](#binary-search-bisect-and-insertion)
- [Itertools combinatorics and running values](#itertools-combinatorics-and-running-values)
- [DSA patterns that tie the tools together](#dsa-patterns-that-tie-the-tools-together)
- [Complexity and Python pitfalls](#complexity-and-python-pitfalls)
- [Quick reference and problem tool selector](#quick-reference-and-problem-tool-selector)

---

<a id="how-to-use-this-guide"></a>
## How to use this guide

This is a **DSA-first Python bridge for Java programmers**, not a tour of every Python feature. Read in order once; then use the links as a reference while solving problems.

- **Algorithm first:** identify the invariant, time/space complexity and edge cases before shortening code.
- **Pythonic second:** replace boilerplate only when the shorter expression stays clear and efficient.
- Assume **Python 3.10+** and standard-library modules only. Examples are small and runnable unless marked as fragments.
- The **Java bridge** highlights important differences; it does not imply Python collections have exactly the same implementation as Java's.
- Avoid building a full list when one pass or an iterator suffices. Beware recursion depth and large integer/string conversion costs on competitive-programming platforms.

**Learning sequence:** syntax and I/O → collections → useful built-ins → functions → hashing and ordering → queues and heaps → iteration tools → search and DSA patterns.

[↑ Back to Table of Contents](#toc)

---

<a id="python-vs-java-mental-model"></a>
## Python vs Java mental model

| Java habit | Python equivalent / important distinction |
|---|---|
| `int[] a`, `ArrayList<Integer>` | `list[int]`; flexible/resizable, holds references |
| `HashMap<K,V>`, `HashSet<T>` | `dict`, `set`; average O(1) lookup |
| `PriorityQueue<Integer>` | `heapq` on a list; min-heap |
| `ArrayDeque<Integer>` | `collections.deque` for both ends |
| `Comparator` | `key=` function for `sorted`, `min`, `max` |
| `null`, `true`, `false` | `None`, `True`, `False` |
| Logical AND, OR, NOT (`&&`, `\|\|`, `!`) | `and`, `or`, `not` (AND/OR short-circuit) |
| `a.equals(b)` | `a == b` compares values; `a is b` compares identity |
| Fixed-width `int` overflow | Python integers have arbitrary precision (memory-bound) |
| `for (int i=0; i<n; i++)` | `for i in range(n):` |
| Block braces | Indentation determines blocks |

```python
a = [1, 2]
b = a           # same list object
b.append(3)
print(a)        # [1, 2, 3]

c = a[:]        # shallow copy
print(a == c)   # True
print(a is c)   # False
```

**DSA gotcha:** `[[0] * m] * n` aliases the **same inner row**. Use `[[0] * m for _ in range(n)]` for independent rows.

**Truthiness:** `0`, `None`, `""`, `[]`, `{}`, and `set()` are falsy; most other objects are truthy. Prefer `if value is None` when zero is valid.

[↑ Back to Table of Contents](#toc)

---

<a id="input-output-and-entry-point"></a>
## Input output and entry point

### Reading input: start simple

**For most DSA problems, use `input()`.** It is easy to understand and usually fast enough. Learn the other options for familiarity; switch only if a problem needs to read a lot of data or a different input format.

Imagine the judge sends this exact input (the last line also ends with Enter/newline):

```text
3
10 20 30
hello world
```

Think of stdin as a **stream with a cursor**. Each read consumes data; the next read starts **where the previous one stopped**. The examples below are **independent programs**: restart with the sample input for each one, not all of them in a single run.

### `input()`: one line, without the newline

```python
n = int(input())                     # reads "3" -> 3
numbers = list(map(int, input().split()))  # reads "10 20 30" -> [10, 20, 30]
message = input()                    # reads "hello world"
print(n, numbers, message)
# 3 [10, 20, 30] hello world
```

**Data flow:** stdin line -> `input()` gives a `str` (without `\\n`) -> `.split()` separates on whitespace -> `map(int, ...)` converts tokens to integers -> `list(...)` collects them. `int(input())` converts a *single* numeric line. `input().split()` without conversion gives strings.

**`.strip()`:** use when you deliberately want to remove surrounding whitespace: `"  hi  ".strip() == "hi"`. It does not remove middle spaces. `input()` already removes the line-ending newline; you don't need `.strip()` just for that. `.split()` without arguments already handles extra whitespace (such as `"10   20".split()` -> `["10", "20"]`).

### `sys.stdin.readline()`: one line, keeping the newline

```python
import sys

first = sys.stdin.readline()  # "3\n" (str)
second = sys.stdin.readline() # "10 20 30\n" (str)
third = sys.stdin.readline()  # "hello world\n" (str)
print(repr(first), repr(second), repr(third))
# '3\n' '10 20 30\n' 'hello world\n'
```

Here `repr()` *displays* invisible newlines as `\\n` so you can see them. `int(first)` still works; `second.split()` ignores the newline. At end-of-file, `readline()` returns `""` (unless there is a final line without a newline, which it returns first).

### `sys.stdin.read()`: all remaining input in one string

```python
import sys

raw = sys.stdin.read()
print(repr(raw))
# '3\n10 20 30\nhello world\n'
print(raw.split())
# ['3', '10', '20', '30', 'hello', 'world']
```

**Data flow:** all remaining lines -> one `str`; `.split()` yields individual whitespace-separated tokens. `read()` consumes through EOF, so there is **nothing left** for later reads. It may use significant memory for huge inputs.

### `sys.stdin.readlines()`: all remaining lines in a list

```python
import sys

lines = sys.stdin.readlines()
print(lines)
# ['3\n', '10 20 30\n', 'hello world\n']
print(lines[1].split())
# ['10', '20', '30']
```

Unlike `read()`, you get a **list of strings, one per line**. Use it when line boundaries matter and the entire input comfortably fits in memory.

### What changes with `.buffer`?

Text methods like `sys.stdin.readline()` return **`str`**. `sys.stdin.buffer.readline()`, `.read()` and `.readlines()` read **raw bytes** (`bytes` / `list[bytes]`) and skip text decoding at the read step.

```python
import sys

line = sys.stdin.buffer.readline()  # b'3\n'  (bytes)
print(repr(line))                   # b'3\n'
print(int(line))                    # 3
```

With the same sample input, `sys.stdin.buffer.read()` would return `b'3\n10 20 30\nhello world\n'`. Splitting bytes gives bytes tokens: `b"10 20".split()` -> `[b"10", b"20"]`. **`int(b"10")` works**, so numeric CP input often needs no decoding. For actual text, use `line.decode("utf-8")` to get a string; UTF-8 is an example encoding, not a guarantee about every input source.

**When should you care?** `sys.stdin.buffer` can help with very large input, but it makes string handling less intuitive. You can solve most beginner DSA problems using plain `input()`. If performance becomes a concern, consider `sys.stdin.readline()` first.

### Quick choice guide

- **Default:** `input()` — clear, one line at a time.
- **Read one line with its newline:** `sys.stdin.readline()`.
- **Read everything as one string:** `sys.stdin.read()`.
- **Keep all remaining lines separately:** `sys.stdin.readlines()`.
- **Large, mostly numeric input:** consider `sys.stdin.buffer` (bytes), but only if useful.

These methods read **from the same cursor** within one program. For example, after `input()` consumes `3\n`, `sys.stdin.readline()` would start at `10 20 30\n`, not rewind to `3\n`.

Output basics: `print(*numbers)` prints space-separated values. If you already have a list of output **strings**, `sys.stdout.write("\n".join(lines))` writes them separated by newlines without automatically adding another newline. Learn this later if batching output is useful; `print()` is the simple default.

### `if __name__ == "__main__":`

When a file is run directly, `__name__` is `"__main__"`; when imported, it is normally its module name. Use a guarded entry point to avoid executing a full test-case loop on import.

```python
def solve():
    n = int(input())
    nums = list(map(int, input().split()))
    assert len(nums) == n  # Remove this check if input validity is guaranteed.
    print(sum(nums))

if __name__ == "__main__":
    t = int(input())
    for _ in range(t):
        solve()
```

**Careful:** Not all judges provide `t`; match the statement. `solve()` may receive input via `sys.stdin.buffer.readline` if needed.

[↑ Back to Table of Contents](#toc)

---

<a id="core-syntax-and-sequences"></a>
## Core syntax and sequences

### Indexing, slicing and unpacking

```python
a = [10, 20, 30, 40, 50]
print(a[-1])       # 50, last item
print(a[1:4])      # [20, 30, 40], end exclusive
print(a[::-1])     # reversed COPY
print(a[::2])      # [10, 30, 50]
first, *middle, last = a
x, y = 3, 8
x, y = y, x       # swap
```

**Costs:** Index access O(1); a slice of length k takes O(k) time/space; `a.reverse()` is in-place O(n), while `reversed(a)` is a reverse iterator. Strings are immutable: repeated `s += chunk` can be costly; use `"".join(parts)`.

### Comprehensions and generators

```python
squares = [x * x for x in range(6)]       # materialized list
evens = {x for x in range(10) if x % 2 == 0}
index = {v: i for i, v in enumerate([7, 4, 9])}
total = sum(x * x for x in range(10))     # generator; no extra list
```

Prefer a simple loop when updating complex state or when a comprehension becomes difficult to read.

### `range`, `len`, `in` and `reversed`

`range(start, stop, step)` excludes `stop`; `len` is generally O(1) for built-in containers. Membership on a list is O(n), versus average O(1) for set/dict.

```python
for i in range(len(a) - 1, -1, -1):  # reverse index scan
    print(i, a[i])
if 30 in a:
    print("found")  # Single check: O(n). For many checks, build `seen = set(a)` once.
```

**Other useful helpers:** `sum`, `min`, `max`, `abs`, `pow(a, b, mod)`, `reversed`, `list`, `tuple`, `set`, `dict`. Modular exponentiation via `pow(a, b, mod)` avoids building `a ** b`.

[↑ Back to Table of Contents](#toc)

---

<a id="enumeration-zip-and-boolean-scans"></a>
## Enumeration zip and boolean scans

### `enumerate(iterable, start=0)`

Gives `(index, item)`; `start` only changes the **reported index**, not the data position.

```python
a = [5, 8, 5]
positions = [i for i, x in enumerate(a) if x == 5]  # [0, 2]
for rank, name in enumerate(["A", "B"], start=1):
    print(rank, name)      # 1 A; 2 B
```

### `zip()`

Pairs corresponding items **until the shortest iterable ends** (by default).

```python
weights = [2, 5, 3]
values = [6, 10, 8]
items = list(zip(weights, values))          # [(2, 6), (5, 10), (3, 8)]
dot = sum(x * y for x, y in zip(weights, values))  # 86: 12 + 50 + 24
pairs = list(zip([1, 2, 3], [2, 3, 4]))
```

With Python 3.10+, `zip(a, b, strict=True)` raises `ValueError` for unequal lengths. `zip(*matrix)` transposes rows into tuples. For jagged rows, it silently stops at the shortest row; use a rectangular matrix when you need every element.

### `any()` and `all()`

They short-circuit over **truthy/falsy** elements.

```python
nums = [2, 4, 9]
print(any(x % 2 for x in nums))   # True: an odd number exists
print(all(x > 0 for x in nums))   # True: all positive
print(any([]))                    # False
print(all([]))                    # True (vacuous truth)
print(all(x > 0 for x in [2, 4]))   # True
```

**DSA use:** `all(board[r][c] != '#' for r, c in path)` checks a path; a loop is preferable when you need the first failure's index.

[↑ Back to Table of Contents](#toc)

---

<a id="characters-strings-and-parsing"></a>
## Characters strings and parsing

### `ord()` and `chr()`

`ord(character)` returns a Unicode code point; `chr(codepoint)` converts back. For lowercase Latin letters:

```python
freq = [0] * 26
for ch in "banana":
    freq[ord(ch) - ord("a")] += 1
print(freq[0])                     # 3
print(chr(ord("a") + 2))            # c
```

`ord(ch) - ord('a')` assumes `'a' <= ch <= 'z'`. Use a dict/`Counter` for unrestricted Unicode. Useful string methods: `s.lower()`, `s.upper()`, `s.isdigit()`, `s.startswith(prefix)`, `s.find(sub)`, `"".join(chars)`.

### String problem techniques

```python
s = "racecar"
print(s == s[::-1])  # palindrome; O(n) extra space
left, right = 0, len(s) - 1
while left < right:  # two pointers, O(1) extra space
    if s[left] != s[right]:
        break
    left += 1
    right -= 1
else:
    print("palindrome")
```

For general whitespace-delimited records, prefer `split()` over `split(" ")`. The latter is useful when literal spaces and empty fields matter. `strip("ab")` removes any leading/trailing characters in the set `{'a','b'}`; it does **not** remove the exact prefix/suffix `"ab"`.

[↑ Back to Table of Contents](#toc)

---

<a id="functions-lambda-and-argument-passing"></a>
## Functions lambda and argument passing

### Functions, parameters and return values

Functions are objects; they can be passed to `key=`, `map`, and callbacks. No declared return type is required; a missing `return` produces `None`.

```python
def gcd_pair(a: int, b: int) -> int:
    while b:
        a, b = b, a % b
    return a

def bounds(nums):
    return min(nums), max(nums)

lo, hi = bounds([7, 2, 9])
```

Annotations aid readability and tooling, but are **not automatically enforced** at runtime.

### `lambda`

A lambda is an anonymous **single-expression** function.

```python
pairs = [(2, 9), (1, 4), (2, 3)]
print(sorted(pairs, key=lambda p: (p[0], p[1])))
# [(1, 4), (2, 3), (2, 9)]
# Compare tuples left to right: first field, then tie-break using second.
```

Use `def` for multiple statements, recursion or a nontrivial predicate.

### `*args`, `**kwargs` and unpacking

In a **function definition**, `*args` gathers extra positional arguments into a tuple; `**kwargs` gathers extra named arguments into a dict. At a **call site**, `*` and `**` unpack them.

```python
def score(*args, bonus=0, **kwargs):
    return sum(args) + bonus + kwargs.get("extra", 0)

print(score(2, 3, bonus=4, extra=1))  # 10
numbers = [3, 5]
options = {"bonus": 2}
print(score(*numbers, **options))     # 10
```

The names `args` and `kwargs` are conventions; the `*` and `**` are syntax. `print(*nums)` also uses unpacking.

[↑ Back to Table of Contents](#toc)

---

<a id="functional-programming-and-map-filter-reduce"></a>
## Functional programming and map filter reduce

### Idea: pure functions vs OOP

A **pure function** depends only on inputs, returns a result, and has no observable side effects (no mutation of caller-owned state, printing, file I/O, etc.). That makes reasoning and testing easier. Python supports **functional, imperative and object-oriented styles**; it is not a purely functional language.

- **FP approach:** transform data with functions, immutable values where practical, and function composition.
- **OOP approach:** bundle state and behavior in objects; mutation is possible, but OOP does not *require* impurity.
- For DSA, choose the clearest technique: in-place arrays and hash maps are often efficient, while pure transforms are convenient for straightforward data pipelines.

```python
def square(x):
    return x * x                  # pure

a = [1, 2, 3]
squared = [square(x) for x in a]  # new list; a unchanged
```

### `map()` and `filter()`

Both return **lazy iterators** (single-use), not lists.

```python
tokens = ["10", "20", "30"]
nums = list(map(int, tokens))              # [10, 20, 30]
odds = list(filter(lambda x: x % 2, nums)) # []: all inputs are even
# Often clearer:
odds = [x for x in nums if x % 2]
```

### `functools.reduce()`

Combines a sequence cumulatively into **one** result. For sum, `sum` is simpler; for gcd across all values, reduction fits.

```python
from functools import reduce
from math import gcd

values = [12, 18, 30]
print(reduce(gcd, values))           # 6
print(reduce(lambda a, b: a + b, values, 0))  # 60
```

**Pitfalls:** `reduce(func, [])` without an initializer raises `TypeError`; `map` and `filter` are one-pass iterators. `reduce(gcd, [])` also fails unless you supply an initial value such as `0`. A functional expression does not remove the underlying O(n) work.

[↑ Back to Table of Contents](#toc)

---

<a id="sorting-and-ordering"></a>
## Sorting and ordering

### `sorted()` vs `.sort()`

- `sorted(iterable, key=..., reverse=...)` returns a **new list** and works with any iterable.
- `list.sort(key=..., reverse=...)` mutates a list in place and returns **`None`**.
- Both are **stable** (ties preserve prior relative order), typically O(n log n) time; sorting a list requires auxiliary memory internally.

```python
a = [5, 1, 4]
b = sorted(a)       # a unchanged; b=[1,4,5]
a.sort(reverse=True)
print(a)            # [5,4,1]
# Wrong: a = a.sort()  -> a becomes None
```

### Sorting 2D arrays, intervals and strings using `key=lambda`

```python
intervals = [[2, 6], [1, 5], [2, 3]]
intervals.sort(key=lambda p: (p[0], p[1]))
# [[1, 5], [2, 3], [2, 6]]

# Sort by end time for interval scheduling:
by_finish = sorted(intervals, key=lambda p: p[1])

# Descending score, ascending name for ties:
rows = [("Zoe", 90), ("Ana", 95), ("Bob", 90)]
rows.sort(key=lambda row: (-row[1], row[0]))
# [('Ana',95), ('Bob',90), ('Zoe',90)]

words = ["apple", "kiwi", "pear"]
print(sorted(words, key=len))   # ['kiwi', 'pear', 'apple']
```

The key function is evaluated **once per item** by sorting. Common key patterns: `(row[1], row[0])`, `(-frequency[x], x)`, `abs`, `len`. For objects, `operator.itemgetter(1, 0)` is another option.

**DSA:** For merging intervals sort by starts; for greedy activity selection sort by ends. `reverse=True` requests descending key order while **preserving the original relative order of equal keys** (sorting is stable). For mixed directions, use a tuple key such as `(-score, name)`.

[↑ Back to Table of Contents](#toc)

---

<a id="math-arithmetic-and-integer-pitfalls"></a>
## Math arithmetic and integer pitfalls

### `divmod()`, `//`, `%`

`divmod(a, b)` returns `(a // b, a % b)`. Python's floor division rounds **toward negative infinity**, unlike Java integer division which truncates toward zero.

```python
print(divmod(17, 5))     # (3, 2)
print(-7 // 3)          # -3, not -2
print(-7 % 3)           # 2; -7 == (-3)*3 + 2
print(7 // -3)          # -3
print(divmod(-7, 3))    # (-3, 2)
```

For truncation toward zero with integers (Java-style):

```python
def trunc_div(a, b):
    q = abs(a) // abs(b)
    return -q if (a < 0) != (b < 0) else q
```

Do **not** use `int(a / b)` for huge integers: `/` converts to floating point and may lose precision or overflow.

### `math.floor`, `math.ceil` and exact ceil division

```python
from math import floor, ceil, isqrt, gcd, lcm

print(floor(-2.3), ceil(-2.3))  # -3, -2
print(isqrt(30))               # 5: exact integer sqrt
print(gcd(18, 24), lcm(6, 8))  # 6, 24

# For integer a and NONZERO integer b; works for either sign:
def ceil_div(a, b):
    return -((-a) // b)

print(ceil_div(10, 3))         # 4
```

For **positive integers** `a` and `b`, `(a + b - 1) // b` is common. The `-((-a) // b)` formula also works with negative numerators or denominators (as long as `b != 0`). Python integers do not have fixed-width overflow.

### Infinity sentinels

```python
import math
best = float("inf")   # same numeric value as math.inf
worst = float("-inf")
print(math.inf > 10**1000)   # True
```

Useful for minimum-distance DP or initializing an optimum. `inf - inf` is NaN; `int(math.inf)` raises `OverflowError`. For exact integer-only solutions, `None` or a provably safe bound can sometimes be preferable.

### Modular arithmetic and exponentiation

```python
MOD = 10**9 + 7
print(pow(2, 1000, MOD))      # modular exponentiation, O(log exponent)
print(abs(-7), 5 ** 3)        # 7, 125; ** is exponentiation
```

**Java gotcha:** `^ ` is XOR, **not** exponentiation. `a / b` returns float in Python; use `//` when mathematically appropriate.

[↑ Back to Table of Contents](#toc)

---

<a id="bit-operations-and-xor"></a>
## Bit operations and XOR

Bitwise operators: `&` AND, `|` OR, `^` XOR, `~` NOT, `<<` left shift, `>>` right shift. Python integers have unbounded signed representation; use an explicit mask when a problem asks for fixed-width behavior.

### XOR properties and the single-number pattern

- `x ^ x == 0`
- `x ^ 0 == x`
- XOR is commutative and associative; duplicate pairs cancel.

```python
a = [4, 1, 2, 1, 2]
answer = 0
for x in a:
    answer ^= x
print(answer)  # 4; exactly one item occurs once, others twice
```

### Useful bit tricks

```python
mask = 0b10110
print(mask & (1 << 2)) != 0   # True: bit 2 is set
mask |= 1 << 0                 # set bit 0
mask &= ~(1 << 1)              # clear bit 1
mask ^= 1 << 3                 # toggle bit 3
print((mask & (mask - 1)) == 0) # False: mask has multiple set bits
print((13).bit_count())        # 3 set bits
print((13).bit_length())       # 4
```

Power-of-two check must guard `n > 0`: `n > 0 and (n & (n - 1)) == 0`. For example, `16` passes but `0` does not. For fixed-width XOR/NOT (e.g. 8-bit), use `(~x) & 0xFF`.

**DSA use:** XOR for paired cancellation and prefix XOR; masks for visited subsets or lowercase-letter presence. Prefix XOR range `[l, r]` equals `px[r+1] ^ px[l]`.

[↑ Back to Table of Contents](#toc)

---

<a id="hash-maps-sets-and-counting"></a>
## Hash maps sets and counting

### `dict` and `set`

```python
seen = set()
for x in [2, 3, 2]:
    if x not in seen:   # average O(1)
        seen.add(x)

a = {2, 4, 6}
b = {4, 5}
print(a | b)            # union
print(a & b)            # intersection
print(a - b)            # difference
print(a ^ b)            # symmetric difference
```

DSA two-sum in one pass:

```python
def two_sum(nums, target):
    pos = {}
    for i, x in enumerate(nums):
        if target - x in pos:
            return pos[target - x], i
        pos[x] = i
    return None
```

Avoid modifying dict/set size while iterating over it; iterate over `list(d)` when deletions are needed.

### `defaultdict` with `int`, `list`, `set` or a factory

```python
from collections import defaultdict

freq = defaultdict(int)       # missing key -> 0
groups = defaultdict(list)    # missing key -> new []
neighbors = defaultdict(set)  # missing key -> new set()

for u, v in [(1, 2), (1, 3), (2, 3)]:
    groups[u].append(v)
    neighbors[u].add(v)
    freq[v] += 1

dist = defaultdict(lambda: float("inf"))
print(dist[99])              # inf; accessing creates key 99!
```

**Important:** `defaultdict([])` is wrong: pass a **callable factory**, not an instance. `d.get(k)` does **not** call the factory. For expensive/default-mutable values use `defaultdict(lambda: [0, 0])` or a named factory.

### `Counter()` and its arithmetic

```python
from collections import Counter

a = Counter("banana")            # {'a':3,'n':2,'b':1}
print(a.most_common(2))          # [('a',3), ('n',2)]
b = Counter("band")
print(a + b)                     # positive combined counts
print(a - b)                     # keeps only positive differences
print(Counter("banana")["a"])     # 3, missing keys otherwise read as 0
print(a & b)                     # min counts (intersection)
print(a | b)                     # max counts (union)
```

**Not normal dict arithmetic:** `Counter + Counter` and `Counter - Counter` are defined; `Counter * Counter` and `Counter / Counter` are **not**. A regular `dict` doesn't support `+`, `-`, `*`, `/` with another dict. For counting updates use `a.update(iterable)` or `a.subtract(iterable)`; unlike `a - b`, `subtract` may keep zero/negative counts. `+a` removes nonpositive counts. `Counter` treats a missing key as zero, but `a["missing"]` does not insert it.

**DSA use:** anagram counts `Counter(s) == Counter(t)`; `most_common(k)` for top frequencies (heap/buckets may be better for strict asymptotic control).

[↑ Back to Table of Contents](#toc)

---

<a id="stack-queue-and-deque"></a>
## Stack queue and deque

### Stack with a list

`append(x)` and `pop()` at the end are amortized O(1); do **not** use `pop(0)` on a large list (O(n) shift).

```python
stack = []
stack.append(10)
stack.append(20)
top = stack[-1]     # peek 20
print(stack.pop())  # 20
```

### `collections.deque`

```python
from collections import deque

q = deque([2, 3])
q.append(4)        # right: [2,3,4]
q.appendleft(1)    # left: [1,2,3,4]
print(q.popleft()) # 1
print(q.pop())     # 4
```

Both-end append/pop are O(1). Middle indexing is not constant-time in general. `deque(maxlen=k)` automatically discards an item from the opposite end when full.

### BFS (shortest path in an unweighted graph)

```python
from collections import deque

def bfs_distance(graph, start):
    dist = {start: 0}
    q = deque([start])
    while q:
        u = q.popleft()
        for v in graph.get(u, []):
            if v not in dist:
                dist[v] = dist[u] + 1
                q.append(v)
    return dist

print(bfs_distance({0: [1, 2], 1: [3], 2: [3], 3: []}, 0))
# {0: 0, 1: 1, 2: 1, 3: 2}
```

**DSA use:** queues for BFS; stack for DFS and monotonic stack; deque for sliding-window maxima (keep indices, remove indices outside the window).

[↑ Back to Table of Contents](#toc)

---

<a id="heap-and-priority-queue"></a>
## Heap and priority queue

Python's `heapq` provides a **min-heap** backed by an ordinary list, not a distinct `Heap` class.

```python
import heapq

h = [8, 3, 5]
heapq.heapify(h)            # O(n), in place
heapq.heappush(h, 2)        # O(log n)
print(h[0])                # 2, peek O(1)
print(heapq.heappop(h))    # 2, O(log n)
```

### `heappushpop`, `heapreplace` and top-k

`heappushpop(h, x)` pushes then pops smallest efficiently; it may return **x** immediately when x is the smallest. `heapreplace(h, x)` pops old min **then** pushes x; requires a nonempty heap and may return a value larger than x.

```python
import heapq

def k_largest(nums, k):
    if k <= 0:
        return []
    h = []
    for x in nums:
        if len(h) < k:
            heapq.heappush(h, x)
        elif x > h[0]:
            heapq.heapreplace(h, x)
    return sorted(h, reverse=True)

print(k_largest([7, 1, 9, 4, 8], 3))   # [9, 8, 7]
```

**Complexity:** O(n log k + k log k) time including the final descending sort, O(k) extra heap space (assuming `1 <= k <= n`); for `k > n`, the heap stores all `n` items and the sort costs O(n log n). `heapq.nlargest(k, nums)` is a useful shortcut.

### Max-heap and Dijkstra pattern

For portable numerical max-heaps across Python 3.10+, store negated priorities:

```python
h = []
heapq.heappush(h, -10)
heapq.heappush(h, -3)
print(-heapq.heappop(h))      # 10
```

For graph shortest paths, push tuples `(distance, node)` and skip stale entries:

```python
def dijkstra(graph, start):
    INF = float("inf")
    dist = {start: 0}
    pq = [(0, start)]
    while pq:
        d, u = heapq.heappop(pq)
        if d != dist[u]:
            continue
        for v, w in graph.get(u, []):
            nd = d + w
            if nd < dist.get(v, INF):
                dist[v] = nd
                heapq.heappush(pq, (nd, v))
    return dist
```

Requires **nonnegative edge weights**; this implementation returns distances only to reachable nodes (absent means unreachable). The heap can hold stale entries, giving O((V+E) log(V+E)) time with the duplicate-push approach. Tuple heaps compare second items when priorities tie: for unorderable payloads, include a unique increasing tie-breaker via `itertools.count()`.

[↑ Back to Table of Contents](#toc)

---

<a id="binary-search-bisect-and-insertion"></a>
## Binary search bisect and insertion

The `bisect` module works on a **sorted list**; its binary searches are O(log n), but insertion into a Python list shifts elements and is O(n).

```python
from bisect import bisect_left, bisect_right, insort

a = [1, 2, 2, 2, 5, 8]
print(bisect_left(a, 2))       # 1: first index with value >= 2
print(bisect_right(a, 2))      # 4: first index with value > 2
print(bisect_right(a, 2) - bisect_left(a, 2))  # 3 occurrences
insort(a, 4)                  # keep list sorted, O(n)
print(a)                      # [1,2,2,2,4,5,8]
```

For an ascending-sorted array, count values in the **inclusive** value range `[lo, hi]` (assuming `lo <= hi`):

```python
def count_in_range(a, lo, hi):
    return bisect_right(a, hi) - bisect_left(a, lo)
```

### Longest increasing subsequence length (strict)

```python
from bisect import bisect_left

def lis_length(nums):
    tails = []
    for x in nums:
        i = bisect_left(tails, x)
        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x
    return len(tails)

print(lis_length([10, 9, 2, 5, 3, 7, 101, 18]))  # 4
```

`tails[i]` stores the minimum possible tail of an increasing subsequence of length `i + 1`; the entire `tails` list is **not necessarily a subsequence of the original input**. For nondecreasing LIS, use `bisect_right`. Use `lo` and `hi` arguments to restrict a search region when applicable.

### Binary search on answer

When a predicate is monotone `False ... False True ... True`, find the first feasible value:

```python
def first_true(lo, hi, feasible):  # inclusive [lo, hi] candidate range
    ans = None
    while lo <= hi:
        mid = (lo + hi) // 2
        if feasible(mid):
            ans = mid
            hi = mid - 1
        else:
            lo = mid + 1
    return ans
```

**Always justify monotonicity** before applying binary search.

[↑ Back to Table of Contents](#toc)

---

<a id="itertools-combinatorics-and-running-values"></a>
## Itertools combinatorics and running values

`itertools` iterators are generally **lazy**, but the number of produced combinations/products can still be exponential or factorial.

### `permutations`, `combinations`, `product`

```python
from itertools import permutations, combinations, product

print(list(permutations([1, 2, 3], 2)))
# [(1,2),(1,3),(2,1),(2,3),(3,1),(3,2)]
print(list(combinations([1, 2, 3], 2)))
# [(1,2),(1,3),(2,3)]
print(list(product("01", repeat=3))[:4])
# [('0','0','0'), ('0','0','1'), ('0','1','0'), ('0','1','1')]
```

`permutations` cares about order; `combinations` does not; `product` allows repeated choices. Repeated **input values** can still produce duplicate-looking tuples because positions are distinct.

### `accumulate()` and prefix sums

```python
from itertools import accumulate

a = [2, 3, -1, 4]
prefix = [0, *accumulate(a)]      # [0,2,5,4,8]
print(prefix[4] - prefix[1])      # 6: sum a[1:4]
print(list(accumulate(a, max)))   # [2,3,3,4]: running maximum
```

`accumulate` emits **all intermediate results**, while `functools.reduce` returns one final result. `accumulate(a, initial=0)` includes the leading zero (supported in Python 3.8+, including our Python 3.10+ baseline).

### `groupby()`

Groups **consecutive equal keys**. Sort first if you want to group all equal values regardless of original positions.

```python
from itertools import groupby

s = "aaabbcccc"
runs = [(ch, len(list(group))) for ch, group in groupby(s)]
print(runs)    # [('a',3), ('b',2), ('c',4)]
```

Group iterators share the underlying source; consume/store a group before advancing to the next. Useful for run-length encoding and processing sorted groups.

### Other iterators worth remembering

```python
from itertools import chain, pairwise, repeat, count

print(list(chain([1, 2], [3, 4])))     # [1,2,3,4]
print(list(pairwise([3, 7, 4])))      # [(3,7),(7,4)]
```

`pairwise` needs Python 3.10+. `count()` is infinite. `repeat(x)` is infinite when `times` is omitted; `repeat(x, times)` is finite. Always bound infinite iterators.

[↑ Back to Table of Contents](#toc)

---

<a id="dsa-patterns-that-tie-the-tools-together"></a>
## DSA patterns that tie the tools together

### Prefix sum + hashmap: subarrays summing to k

Works even with negative numbers (unlike the usual positive-only sliding window).

```python
from collections import defaultdict

def subarray_sum_count(nums, k):
    counts = defaultdict(int)
    counts[0] = 1
    prefix = ans = 0
    for x in nums:
        prefix += x
        ans += counts[prefix - k]
        counts[prefix] += 1
    return ans

print(subarray_sum_count([1, 2, 1, 2], 3))  # 3
```

O(n) expected time, O(n) space. **Order matters:** query `counts[prefix-k]` before recording current prefix to avoid counting zero-length subarrays when k=0.

### Two pointers: pair sum on a sorted array

```python
def has_pair_sum(a, target):
    left, right = 0, len(a) - 1
    while left < right:
        total = a[left] + a[right]
        if total == target:
            return True
        if total < target:
            left += 1
        else:
            right -= 1
    return False
```

The two-pointer scan is O(n) time and O(1) extra space **only when `a` is already ascending-sorted**; sorting first costs O(n log n). If original indices are required, use a hashmap or retain `(value, original_index)` pairs before sorting.

### Sliding window: longest substring without repeats

```python
def longest_unique(s):
    last = {}
    left = best = 0
    for right, ch in enumerate(s):
        if ch in last and last[ch] >= left:
            left = last[ch] + 1
        last[ch] = right
        best = max(best, right - left + 1)
    return best

print(longest_unique("abcabcbb"))   # 3
```

O(n) expected time, O(min(n, alphabet_size)) space.

### Monotonic stack: next greater element

```python
def next_greater(nums):
    ans = [-1] * len(nums)
    st = []  # indices; values at indices are decreasing
    for i, x in enumerate(nums):
        while st and nums[st[-1]] < x:
            ans[st.pop()] = x
        st.append(i)
    return ans

print(next_greater([2, 1, 4, 3])) # [4, 4, -1, -1]
```

O(n) time: every index enters and leaves the stack at most once.

### Graph adjacency and traversal

```python
from collections import defaultdict, deque

edges = [(0, 1), (0, 2), (2, 3)]
graph = defaultdict(list)
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)

seen = {0}
queue = deque([0])
while queue:
    u = queue.popleft()
    for v in graph[u]:
        if v not in seen:
            seen.add(v)
            queue.append(v)
```

O(V+E) BFS on an adjacency list. Mark visited **on enqueue** to avoid duplicates. Recursive DFS is concise but can hit Python's recursion limit on a deep graph; iterative stack is safer.

### DP memoization

```python
from functools import cache

@cache
def ways(n):
    if n < 0:
        return 0
    if n <= 1:
        return 1
    return ways(n - 1) + ways(n - 2)

print(ways(5))   # 8
ways.cache_clear()
```

`@cache` memoizes by **hashable arguments**; Python 3.9+ supports it. Here `ways(n)` counts sequences of 1-step and 2-step moves to reach nonnegative `n`. Deep recursion still risks `RecursionError`, and cached states consume memory. For a simple Fibonacci/stairs recurrence, bottom-up DP uses O(1) auxiliary space.

[↑ Back to Table of Contents](#toc)

---

<a id="complexity-and-python-pitfalls"></a>
## Complexity and Python pitfalls

| Operation | Typical complexity | Note |
|---|---|---|
| `list.append / list.pop()` | Amortized O(1) | Right-end append is amortized; right-end pop is O(1) |
| `list.pop(0) / insert(0,x)` | O(n) | Shifts elements |
| `deque.appendleft / popleft` | O(1) | Both ends efficient |
| `x in list` | O(n) | Sequential search |
| `x in set / dict` | Average O(1) | Worst cases may degrade |
| `sorted(a)` | O(n log n) | New list; stable |
| `heapify(a)` | O(n) | Heap list in place |
| `heappush / heappop` | O(log n) | Min-heap |
| `bisect_left / right` | O(log n) | Needs sorted data |
| `insort` | O(n) | List insertion dominates |
| `sum / min / max` | O(n) | Iterate over inputs |
| `a[l:r]` | O(r-l) | Copies slice |
| `Counter(iterable)` | Expected O(n) | Hashable elements |

### Mistakes that change answers

```python
# Bad: repeated inner list references
bad = [[0] * 3] * 2
bad[0][0] = 9
print(bad)               # [[9,0,0],[9,0,0]]

# Good: distinct rows
good = [[0] * 3 for _ in range(2)]

# Bad: mutable default reused between calls
# def add(x, acc=[]): acc.append(x); return acc
def add(x, acc=None):
    if acc is None:
        acc = []
    acc.append(x)
    return acc

# Careful: logical short-circuit returns operands, not always bool
print([] or [1])         # [1]
print(0 and 99)          # 0
```

Also remember:

- `is` is **identity**, not equality; prefer `is None` only for sentinel checks.
- `set` has no meaningful sorted iteration guarantee; sorting results is explicit. `dict` preserves insertion order (Python 3.7+).
- `list.sort()` returns `None`; `map`, `filter`, `zip`, and `reversed(list_or_tuple)` produce iterators, not lists.
- `[[] for _ in range(n)]` avoids aliasing; `dict.get(k, [])` does not insert a key.
- `a == b` compares nested sequences by values; sorting tuples lexicographically compares successive elements.
- `float` is approximate; use integers for exact arithmetic and avoid dividing when comparing fractions (cross-multiply if signs/overflow permit).
- `sys.setrecursionlimit` does not guarantee stack safety; favor iterative traversal for very deep graphs.
- CP speed: localize expensive repeated work, avoid `pop(0)`, don't repeatedly concatenate immutable strings, and profile before replacing readable code.

[↑ Back to Table of Contents](#toc)

---

<a id="quick-reference-and-problem-tool-selector"></a>
## Quick reference and problem tool selector

| Problem cue | Reach for |
|---|---|
| Parse numbers from a line | `list(map(int, input().split()))` |
| Need index + value | `enumerate` |
| Pair parallel lists | `zip` |
| Any / all satisfy predicate | `any` / `all` |
| Alphabet positions | `ord` / `chr` |
| Sort intervals, tie-breaking | `sorted(..., key=lambda ...)` |
| Count occurrences / anagrams | `Counter` |
| Group adjacency or indices | `defaultdict(list)` |
| Missing count starts at zero | `defaultdict(int)` |
| BFS / both-end queue | `deque` |
| Next greater / balanced brackets | `list` stack |
| Top-k / earliest deadline / Dijkstra | `heapq` |
| Rank/count in sorted list | `bisect_left/right` |
| Prefix range sums | `accumulate` |
| Adjacent pairs | `itertools.pairwise` |
| Exhaustive small choices | `product/combinations/permutations` |
| Consecutive runs | `groupby` |
| GCD over array | `reduce(gcd, arr)` |
| Unique item among doubled pairs | XOR |
| Minimum steps in unweighted graph | BFS `deque` |
| Many subarray sums with negatives | Prefix sum + `dict` |
| Memoized DP with hashable states | `functools.cache` |

**Default engineering approach:** solve correctly with a straightforward loop; establish complexity; then choose the appropriate standard-library primitive. Shorter code is not automatically faster or more Pythonic. For DSA, **clarity of invariant + correct complexity > clever syntax**.

**Official references:** [Python tutorial](https://docs.python.org/3/tutorial/), [built-in functions](https://docs.python.org/3/library/functions.html), [collections](https://docs.python.org/3/library/collections.html), [heapq](https://docs.python.org/3/library/heapq.html), [itertools](https://docs.python.org/3/library/itertools.html), [bisect](https://docs.python.org/3/library/bisect.html).

[↑ Back to Table of Contents](#toc)

---
