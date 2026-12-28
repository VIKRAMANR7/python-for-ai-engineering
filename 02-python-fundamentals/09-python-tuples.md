# Python tuples

- Suppose you want to save Bengaluru’s location. The first number is the latitude and the second is the longitude. Swapping them would point to a different place.
- A **tuple** keeps related values together in a fixed order. Each value has a position.

```python
bengaluru = (12.9716, 77.5946)
print(bengaluru)       # (12.9716, 77.5946)
print(len(bengaluru))  # 2
print(bengaluru[0])    # 12.9716
```

- `len(bengaluru)` counts the two items. `bengaluru[0]` gives the first one because Python counts positions from zero.
- You can read the items whenever you like. Once you’ve made the tuple, you can’t add, remove or replace an item inside it. Python calls this **immutable**.
- In the examples, `#` starts a comment. The comments beside `print()` show what you should see.

## Creating tuples

### What can I put inside a tuple?

```python
coords = (12.9716, 77.5946)
rgb_red = (255, 0, 0)
record = ("Model A", 0.92, True)
empty = ()

print(type(coords))  # <class 'tuple'>
print(len(empty))    # 0
```

- `rgb_red` holds the amounts of red, green and blue in a colour. The two zeros are allowed. A tuple keeps repeated values in the order you enter them.
- In `record`, the first item is a name, the second is a score and the third tells us whether the model passed. A tuple can hold different types together.
- Both `()` and `tuple()` give you an empty tuple.

### Why is `(42)` still a number?

```python
not_a_tuple = (42)
one_item = (42,)
also_not_a_tuple = ("AI")
one_word = ("AI",)

print(type(not_a_tuple))       # <class 'int'>
print(type(one_item))          # <class 'tuple'>
print(type(also_not_a_tuple))  # <class 'str'>
print(type(one_word))          # <class 'tuple'>
```

- Parentheses can simply group a calculation, as in `(2 + 3) * 4`. Putting them around 42 alone doesn’t change the number.
- For **one item**, the comma matters. Write `(42,)` to keep 42 inside a tuple.

### Can I leave out the parentheses?

```python
point = 12.9716, 77.5946
single = "AI",

print(point, type(point))    # (12.9716, 77.5946) <class 'tuple'>
print(single, type(single))  # ('AI',) <class 'tuple'>
```

- Grouping values into one tuple is called **packing**. In an assignment like `point = 12.9716, 77.5946`, the comma groups the two numbers.
- Inside a function call, commas also separate the values you pass to the function. Compare these two calls.

```python
print(10, 20)    # 10 20
print((10, 20))  # (10, 20)
```

- The first call gives `print()` two numbers. The second gives it one tuple. The inner parentheses show which values belong together.

### Why do `tuple("AI")` and `("AI",)` give different results?

```python
letters = tuple("AI")
from_list = tuple([10, 20, 30])
one_word = ("AI",)

print(letters)    # ('A', 'I')
print(from_list)  # (10, 20, 30)
print(one_word)   # ('AI',)
```

- `tuple()` takes items one at a time from something Python can loop over. That kind of value is called an **iterable**. A string supplies individual characters. A list supplies its items.
- `tuple(42)` raises `TypeError` because a single integer doesn’t supply a series of items. Write `(42,)` for a tuple holding one number.

## Reading items and taking slices

### How do I find a value by its position?

```python
student = ("Ana", 32, 95, True)
print(student[0])   # Ana
print(student[2])   # 95
print(student[-1])  # True
```

| What the position means | Name | Age | Score | Passed |
| --- | --- | --- | --- | --- |
| Value | `"Ana"` | `32` | `95` | `True` |
| Index from the beginning | `0` | `1` | `2` | `3` |
| Index from the end | `-4` | `-3` | `-2` | `-1` |

- An **index** is a position. `student[2]` asks for the item at position 2. Its value is 95.
- Counting backwards from the end starts at `-1`. Both `student[2]` and `student[-2]` give the score.

### What’s the difference between `days[1]` and `days[1:2]`?

```python
days = ("Mon", "Tue", "Wed", "Thu", "Fri")

print(days[1])     # Tue
print(days[1:2])   # ('Tue',)
print(days[1:4])   # ('Tue', 'Wed', 'Thu')
print(days[:2])    # ('Mon', 'Tue')
print(days[10:])   # ()
print(days[::2])   # ('Mon', 'Wed', 'Fri')
print(days[::-1])  # ('Fri', 'Thu', 'Wed', 'Tue', 'Mon')
```

- An index gives you the item itself. A **slice** gives you a tuple, even if it contains just one item or no items at all.
- Read `days[1:4]` as “start at 1 and stop before 4.” The selected positions are 1, 2 and 3.
- The third number is the step. `[::2]` takes every second item starting with the first. `[::-1]` starts at the end and moves backwards.
- `days[10]` raises `IndexError` because that position doesn’t exist. A slice takes what’s available. `days[:100]` gives all five days. A step of zero raises `ValueError`.

### How do I check whether there’s a first item?

```python
results = ()
if results:
    print("First result:", results[0])
else:
    print("No results yet")
```

**Output**

```text
No results yet
```

- `if results:` asks whether the tuple has at least one item. `(0,)`, `(False,)` and `(None,)` all have one item, so they pass this check.

## Joining and changing values

### Can I join or repeat tuples?

```python
a = (1, 2)
b = (3, 4)
print(a + b)      # (1, 2, 3, 4)
print(a + (3,))   # (1, 2, 3)
print(a * 3)      # (1, 2, 1, 2, 1, 2)
print(a)          # (1, 2)
```

- `+` joins two tuples. `* 3` repeats the whole sequence three times. Neither operation edits `a`.
- `a + (3)` would try to join a tuple and an integer. That raises `TypeError`. The comma in `(3,)` makes it a tuple.
- A tuple and a list can hold matching values and still compare unequal. To join them, first decide which type you want back.

```python
a = (1, 2)
b = [1, 2]
print(a == b)         # False
print(a == tuple(b))  # True
print(a + tuple(b))   # (1, 2, 1, 2)
print(list(a) + b)    # [1, 2, 1, 2]
```

### Why can’t I replace a coordinate?

```python
coords = (12.9716, 77.5946)

try:
    coords[0] = 13.0
except TypeError as err:
    print(err)
```

**Output**

```text
'tuple' object does not support item assignment
```

- The assignment asks Python to replace the first item. Python raises `TypeError`. The `except` block catches the error and prints its message.
- `del coords[0]` also fails. A tuple has no `append()` or `remove()` method.

### How do I correct one value?

- For a pair, it’s often easiest to write the corrected number and reuse the other number.

```python
coords = (12.9716, 77.5946)
updated = (13.0, coords[1])
print(coords)   # (12.9716, 77.5946)
print(updated)  # (13.0, 77.5946)
```

- For a longer record, you can edit a list and convert it back, or join the part before the change, the replacement and the part after it.

```python
colors = ("red", "green", "blue")

# Option 1: convert to a list, edit, and convert back
as_list = list(colors)
as_list[1] = "yellow"
updated = tuple(as_list)
print(updated)   # ('red', 'yellow', 'blue')

# Option 2: slice and join with +
replaced = colors[:1] + ("yellow",) + colors[2:]
print(replaced)  # ('red', 'yellow', 'blue')
```

- In option 2, `colors[:1]` keeps red and `colors[2:]` keeps blue. The middle piece must also be a tuple. If you make frequent edits, it’s usually simpler to keep a list.

### If a tuple can’t change, why does `+=` work?

```python
a = (1, 2)
old_a = a
a += (3,)
print(a)      # (1, 2, 3)
print(old_a)  # (1, 2)

b = [1, 2]
old_b = b
b += [3]
print(b)      # [1, 2, 3]
print(old_b)  # [1, 2, 3]
```

- `a += (3,)` gives the name `a` a different tuple. The name `old_a` still refers to the original pair.
- `b += [3]` adds to the existing list. Both names still refer to that list, so both show the new item.

## Unpacking tuples

### How do I give each value a meaningful name?

```python
bengaluru = (12.9716, 77.5946)
latitude, longitude = bengaluru
print(latitude)   # 12.9716
print(longitude)  # 77.5946
```

- **Unpacking** gives each item its own name. Python matches positions from left to right. It won’t warn you if you accidentally write `longitude, latitude` instead.
- With ordinary unpacking, the number of names must match the number of values.

| What you write | What happens |
| --- | --- |
| `a, b = (10, 20)` | `a` gets 10 and `b` gets 20. |
| `a, b = (10, 20, 30)` | `ValueError` because there’s an extra value. |
| `a, b, c = (10, 20)` | `ValueError` because there’s no value for `c`. |

### How do I keep the first and last items and collect the rest?

```python
first, *middle, last = (10, 20, 30, 40, 50)
print(first)   # 10
print(middle)  # [20, 30, 40]
print(last)    # 50

first, *middle, last = (10, 20)
print(middle)  # []
```

- Python sets aside the first and last values. The name with `*` collects the remaining items into a **list**, even when the original collection is a tuple.
- You still need two values for `first` and `last`. If you simply want to ignore one known position, use `_`.

```python
name, _, score = ("Model A", "v1", 0.94)
print(name, score)  # Model A 0.94
```

- `_` is an ordinary name. It receives `"v1"` here. Using it tells the reader that you don’t plan to use that value.

### How do I swap two values?

```python
a = "first"
b = "second"

a, b = b, a
print(a, b)  # second first
```

- Python reads both values on the right before assigning either name on the left. That’s why you don’t lose the original value of `a`.

## Using tuples with functions

### How do I pass two values from one tuple into a function?

```python
def area(width, height):
    return width * height

size = (4, 3)
print(area(4, 3))   # 12
print(area(*size))  # 12
```

- `area(size)` supplies one argument, the whole tuple. The function expects two, so Python raises `TypeError`.
- `area(*size)` spreads the items into two arguments. Think of the two uses of `*` together. In `first, *rest = values` it collects items. In a call like `area(*size)` it spreads them out.

### How does a function give me two answers?

```python
def score_range(scores):
    if not scores:
        return None, None
    return min(scores), max(scores)

bounds = score_range([72, 85, 60, 90])
print(bounds)        # (60, 90)
print(type(bounds))  # <class 'tuple'>

low, high = bounds
print(low, high)        # 60 90
print(score_range([]))  # (None, None)
```

- `return min(scores), max(scores)` packs the two results into one tuple. You can keep it under one name or unpack it immediately.
- `min([])` and `max([])` raise `ValueError`. Here we chose to give back two missing values when there are no scores. That way the caller can always unpack two items.
- `(None, None)` has two items, so `if bounds:` alone won’t detect missing scores. After unpacking, check `if low is None:`.

## Working with groups of records

### How do I read a tuple inside another tuple?

```python
students = (
    ("Ana", 85),
    ("Ravi", 92),
    ("Vikraman", 95)
)

print(students[1])     # ('Ravi', 92)
print(students[1][0])  # Ravi
print(students[2][1])  # 95
```

- A **nested tuple** contains another tuple. Read `students[2][1]` from left to right. The first brackets select `("Vikraman", 95)`. The second select 95.

### Can I unpack both levels at once?

```python
student = ("Ana", (85, 90, 95))
name, (maths, science, english) = student
print(name, science)  # Ana 90
```

- The outer pair contains a name and a group of three marks. The parentheses on the left show which three names belong to that inner group.

### Should I use a list of tuples or a tuple of lists?

```python
students = [("Ana", 85), ("Ravi", 92)]
students.append(("Meena", 95))
students[0] = ("Ana", 88)
print(students)  # [('Ana', 88), ('Ravi', 92), ('Meena', 95)]
```

- The outer list lets you add a student or replace an entire record. `students[0][1] = 88` would fail because the first record is a tuple.
- Now look at a tuple holding a fixed model name and a list of scores.

```python
record = ("Model A", [0.88, 0.91])
record[1].append(0.94)

print(record)  # ('Model A', [0.88, 0.91, 0.94])
```

- `record[1]` still refers to the same list. `append()` changes that list. Replacing the list with `record[1] = [0.95]` would raise `TypeError`.

| Structure | Replace an outer item? | Replace an item inside a row? |
| --- | --- | --- |
| List of lists | Yes | Yes |
| List of tuples | Yes | No |
| Tuple of lists | No | Yes |
| Tuple of tuples | No | No |

### Do I need to copy a tuple?

- With a tuple of numbers or strings, giving the tuple another name is usually enough. If there’s a list inside, decide whether you want to share it.

```python
record = ("Model A", [80, 90])
shared = record
separate = (record[0], record[1].copy())

shared[1].append(95)
print(record)    # ('Model A', [80, 90, 95])
print(separate)  # ('Model A', [80, 90])
```

- We copied the list of marks because that’s the part we plan to edit. `tuple(record)` or `record[:]` wouldn’t copy that inner list.
- To keep the scores fixed too, use `("Model A", (80, 90))`. For a record that must stay unchanged throughout, check what the inner groups contain as well.

## Where pairs appear in everyday Python

### What does `enumerate()` give me?

```python
models = ["Model A", "Model B"]
print(list(enumerate(models)))  # [(0, 'Model A'), (1, 'Model B')]
```

- `enumerate()` supplies a pair each time, the position and the item. `list()` collects the pairs so you can see them together.

### How do I read a list of model results?

```python
results = [("Model A", 0.92), ("Model B", 0.87), ("Model C", 0.95)]

for model, score in results:
    print(f"{model}: {score:.2f}")

for number, (model, score) in enumerate(results, start=1):
    print(f"{number}. {model} ({score:.2f})")
```

**Output**

```text
Model A: 0.92
Model B: 0.87
Model C: 0.95
1. Model A (0.92)
2. Model B (0.87)
3. Model C (0.95)
```

- The first loop unpacks `("Model A", 0.92)` into `model` and `score`.
- In the second loop, the first item supplied by `enumerate` is `(1, ("Model A", 0.92))`. Match that shape with `number, (model, score)`.
- `start=1` changes the numbering. It doesn’t sort the scores. Model C still appears third even though its score is the highest.

### Why can I use the same loop with `zip()` and `dict.items()`?

```python
models = ["A", "B"]
scores = [0.92, 0.87]
by_model = {"A": 0.92, "B": 0.87}

print(list(zip(models, scores)))
print(list(by_model.items()))

for model, score in by_model.items():
    print(model, score)
```

**Output**

```text
[('A', 0.92), ('B', 0.87)]
[('A', 0.92), ('B', 0.87)]
A 0.92
B 0.87
```

- `zip()` matches items by position. The dictionary already stores each name beside its score. `items()` gives you those key and value pairs.
- By default, `zip()` stops when the shorter input ends. If every model needs a score, check the lengths first. In Python 3.10 and later, `list(zip(models, scores, strict=True))` raises `ValueError` for unequal lengths.

## Finding, comparing and sorting values

### Which methods belong to a tuple?

```python
tags = ("ai", "python", "ai", "rag")

print("python" in tags)      # True
print("sql" not in tags)     # True
print(tags.count("ai"))      # 2
print(tags.index("ai"))      # 0
print(tags.index("ai", 1))   # 2
```

- The two public tuple methods are `count()` and `index()`. For a missing tag, `tags.count("sql")` gives 0, while `tags.index("sql")` raises `ValueError`.
- `tags.index("ai", 1)` starts looking at position 1. The next match is at position 2.
- A tuple has no `sort()`, `reverse()` or `pop()` method. You can use built-in functions without changing the tuple.

```python
scores = (72, 85, 60, 90)
print(len(scores))         # 4
print(sum(scores))         # 307
print(min(scores))         # 60
print(max(scores))         # 90
print(any((False, True)))  # True
print(all((False, True)))  # False
```

### How do I remove repeated tags and keep the first occurrence?

```python
tags = ("ai", "python", "ai", "rag")
unique = tuple(dict.fromkeys(tags))
print(unique)  # ('ai', 'python', 'rag')
```

- `dict.fromkeys(tags)` uses each tag as a dictionary key. The second `"ai"` doesn’t create another key. `tuple()` collects the keys in the order they first appeared. This works for strings. We’ll see below why lists can’t be keys.

### How do I sort or reverse a tuple?

```python
nums = (42, 7, 19, 3)

as_list = sorted(nums)
as_tuple = tuple(sorted(nums))
rev_tuple = nums[::-1]

print(as_list)    # [3, 7, 19, 42]
print(as_tuple)   # (3, 7, 19, 42)
print(rev_tuple)  # (3, 19, 7, 42)
```

- `sorted(nums)` gives a list. Wrap the result in `tuple()` if you want a tuple back. `nums[::-1]` reads the original items backwards without comparing their sizes.

### How does Python decide which tuple comes first?

```python
print((1, 9) < (2, 0))        # True
print((1, 5) < (1, 8))        # True
print((1, 2) < (1, 2, 0))     # True
print((3, 12) > (3, 9))       # True
print("3.12" > "3.9")         # False
```

- Compare from left to right. In `(1, 9) < (2, 0)`, the first numbers already decide the answer. In `(1, 5) < (1, 8)`, the first numbers tie, so Python compares 5 with 8.
- When one tuple matches the beginning of a longer tuple, the shorter one comes first.
- For these two version numbers, comparing pairs of integers compares 12 with 9. Comparing the strings reaches the character `"1"` before it reaches `"2"`, so `"3.12"` sorts before `"3.9"`.

### Why doesn’t `(x * 2 for x in nums)` give a tuple?

```python
nums = [1, 2, 3]
gen = (x * 2 for x in nums)
doubled = tuple(x * 2 for x in nums)

print(type(gen))  # <class 'generator'>
print(doubled)    # (2, 4, 6)
```

- This expression makes a **generator**, which supplies one answer at a time when asked. `tuple(...)` collects the answers together.
- If you already have `gen`, you can also write `tuple(gen)`. Once you use up its values, asking that same generator for more gives nothing.

```python
gen = (x * 2 for x in [1, 2, 3])
print(tuple(gen))  # (2, 4, 6)
print(tuple(gen))  # ()
```

## Choosing how to store a record

### When can a tuple be a dictionary key?

- Imagine you need to look up a passage. Page 42 alone isn’t enough because several books can have a page 42. Use the book and page number together.

```python
pages = {
    ("Polity.pdf", 42): "Fundamental Rights",
    ("History.pdf", 42): "Early kingdoms"
}
print(pages[("Polity.pdf", 42)])  # Fundamental Rights
```

- A dictionary needs a reliable way to find each key again. Python calls a value **hashable** when it has a stable lookup number, called a hash, and equal values have the same hash. Dictionary keys and set members must be hashable.
- A tuple works as a key only if **every item inside it is hashable**. Strings and integers work. An ordinary list or dictionary doesn’t, even inside a tuple.

```python
bad_key = ("Model A", [1, 2])
try:
    cache = {bad_key: "saved"}
except TypeError:
    print("The key contains a list.")

good_key = ("Model A", (1, 2))
cache = {good_key: "saved"}
print(cache[good_key])
```

**Output**

```text
The key contains a list.
saved
```

- We chose our own message in `except` because Python’s exact wording can vary by version. Converting the pair of integers to a tuple makes this particular key usable.

### What if I keep forgetting what `run[2]` means?

```python
from collections import namedtuple

ModelRun = namedtuple("ModelRun", ["name", "score", "latency_ms"])
run = ModelRun("Model A", 0.94, 180)

print(run.name, run.score, run.latency_ms)  # Model A 0.94 180
print(run[0], run[1])                       # Model A 0.94

name, score, latency = run
print(f"{name}: {latency} ms")              # Model A: 180 ms
```

- `namedtuple` lets you name the fields. The first line after the import defines a record called `ModelRun`. The next line makes one record.
- `run.latency_ms` tells you that 180 is the response time in milliseconds. You can still read `run[2]` or unpack the record. The same rule about hashable fields applies if you use it as a key.

### Should I choose a tuple or a list?

| When you need to… | A useful choice | Why |
| --- | --- | --- |
| Add messages as a chat grows | List | You can append each message. |
| Keep a document beside its score | Tuple | Each position has a known job. |
| Collect search results | List of tuples | The collection can grow while each pair stays together. |
| Identify one page in a book | Tuple of a filename and page number | It can be a dictionary key. |
| Read a record with several named fields | Named tuple | You can use names instead of remembering positions. |

- Ask what needs to change. A fixed pair and a growing collection of pairs serve different purposes.

## Using tuples in AI applications

### Why do `(3,)`, `(1, 3)` and `(3, 1)` mean different things?

- A **shape** tells you how values are arranged. NumPy is a Python library for working with numerical data. Its arrays have a `shape` attribute that gives you a tuple.
- The next example uses NumPy. Compare the brackets around the same three numbers.

```python
import numpy as np

values = np.array([10, 20, 30])
row = np.array([[10, 20, 30]])
column = np.array([[10], [20], [30]])

print(values.shape)  # (3,)
print(row.shape)     # (1, 3)
print(column.shape)  # (3, 1)
print(column.size)   # 3
```

| Shape | How to read it | Number of values |
| --- | --- | --- |
| `(3,)` | One dimension containing three values. No separate row or column dimension. | 3 |
| `(1, 3)` | One row with three columns | 3 |
| `(3, 1)` | Three rows with one column each | 3 |

- The comma in `(3,)` is the same one-item tuple rule you saw with `(42,)`. There’s no missing second number.
- Each item in the shape tells you the size of one dimension. `len(column.shape)` gives 2 because there are two dimensions. `column.size` gives 3 because there are three numbers.

### What does a shape of `(32, 768)` tell me?

- An **embedding** is a sequence of numbers a model uses to represent something such as a piece of text. Imagine a collection with one embedding per row.

```python
shape = (32, 768)
rows, values_per_row = shape
print(rows)                   # 32
print(values_per_row)         # 768
print(rows * values_per_row)  # 24576
```

- Under that arrangement, there are 32 pieces of text and 768 numbers for each one. The shape describes the arrangement. It doesn’t contain the embeddings themselves.
- A colour image might use `(224, 224, 3)` for height, width and three colour channels. A group of 32 such images might use `(32, 224, 224, 3)`. Some libraries put the colour channels before the height and width. Always check what each position represents.

### How do I keep a training example beside its answer?

```python
examples = [
    ("The book was excellent", "positive"),
    ("The pages were torn", "negative"),
    ("The parcel arrived", "neutral")
]

for text, label in examples:
    print(text, "→", label)
```

**Output**

```text
The book was excellent → positive
The pages were torn → negative
The parcel arrived → neutral
```

- A **label** is the answer assigned to a training example. Here each tuple keeps a sentence and its label together. If you rearrange the list, move the whole records so the labels stay with the correct sentences.

### How do I return a decision and explain it?

```python
def validate_reply(reply):
    if reply is None:
        return False, "No reply received"
    if not reply.strip():
        return False, "Reply is empty"
    return True, "Reply contains text"

print(validate_reply(None))  # (False, 'No reply received')
print(validate_reply("  "))  # (False, 'Reply is empty')
valid, reason = validate_reply("New Delhi")
print(valid, reason)         # True Reply contains text
```

- This function expects text or `None`. `strip()` removes spaces at the ends. If nothing remains, the reply was blank.
- The check establishes only that some text arrived. A short reply can be correct. To judge accuracy, you need to check the answer against the question and a reliable source.

### How do I avoid showing the same passage twice?

- Suppose you split each textbook into smaller passages called **chunks**. A pair such as `("policy_v2", 1)` identifies chunk 1 in a particular version of a document. In this example, each document version has its own ID and its chunks are numbered from zero.

```python
retrieved = [
    ("policy_v2", 0),
    ("policy_v2", 1),
    ("faq_v1", 0),
    ("policy_v2", 1),  # duplicate chunk
]

seen = set()
unique_chunks = []

for chunk_key in retrieved:
    if chunk_key not in seen:
        seen.add(chunk_key)
        unique_chunks.append(chunk_key)

print(unique_chunks)  # [('policy_v2', 0), ('policy_v2', 1), ('faq_v1', 0)]
```

- `seen` is a set. It helps us check whether we’ve encountered a pair before. `unique_chunks` is a list. It keeps the order in which the pairs first arrived.
- The second copy of `("policy_v2", 1)` is skipped. Both documents can have a chunk numbered 0, so we keep both. This removes repeated IDs. It doesn’t compare the actual text.

### How do I rank passages with equal scores?

- Suppose a search returns these example scores. We want higher scores first. If two scores tie, we’ll put their titles in alphabetical order.

```python
passages = [
    ("History", 0.89),
    ("Economy", 0.95),
    ("Geography", 0.89)
]

def sort_key(passage):
    title, score = passage
    return -score, title

ranked = sorted(passages, key=sort_key)
for title, score in ranked:
    print(f"{title}: {score:.2f}")
```

**Output**

```text
Economy: 0.95
Geography: 0.89
History: 0.89
```

- `sorted()` asks `sort_key` what to compare for each record. The first pair it receives is `(-0.89, "History")`. Economy comes first because `-0.95` is smaller than `-0.89`.
- Geography and History tie on the first number. Python then compares their titles. The scores printed above are still positive because the minus sign was used only for sorting.
- You may see the same rule written as `key=lambda item: (-item[1], item[0])`. Here `lambda` is a short way of writing the same function without giving it a name.

### How can a tuple help me reuse a previous answer?

- A **cache** saves a result so you can look it up again. Here’s a small example for one local study session.

```python
cache = {}
key = ("Model A", "What is a tuple?", "short")
cache[key] = "An ordered group of items with fixed positions."

print(cache[key])                                           # An ordered group of items with fixed positions.
print(("Model A", "What is a tuple?", "detailed") in cache) # False
```

- Asking for a detailed explanation changes the key. In a real app, also account for other inputs that can change the answer, such as the model version, conversation and retrieved documents. Keep private answers separate for each user.

### How do I keep a fixed set of choices?

```python
ALLOWED_ROLES = ("system", "user", "assistant")

def is_valid_role(role):
    return role in ALLOWED_ROLES

print(is_valid_role("user"))   # True
print(is_valid_role("admin"))  # False
```

- These are the roles our example app accepts. The tuple prevents someone from appending a role by accident. The capital letters signal that we intend to keep this setting fixed.

## Sending records between programs

### Why did a tuple come back as a list?

```python
import json

original = ("Model A", 0.92)
text = json.dumps(original)
restored = json.loads(text)

print(text)             # ["Model A", 0.92]
print(restored)         # ['Model A', 0.92]
print(type(restored))   # <class 'list'>
print(tuple(restored))  # ('Model A', 0.92)
```

- JSON is a text format used to exchange data. JSON has an array type, but no separate tuple type. Python writes lists and tuples as JSON arrays and reads arrays back as lists by default.
- `tuple(restored)` converts the outer list. If the record contains other lists, those stay lists. Convert them separately only when you know which fields should be tuples.

### How do I read `tuple[str, float]` in Python code?

```python
result: tuple[str, float] = ("Model A", 0.94)
shape: tuple[int, ...] = (32, 224, 224, 3)
print(result[0])   # Model A
print(len(shape))  # 4
```

- These **type hints** describe what you expect. `tuple[str, float]` means exactly two items, text first and a float second. `tuple[int, ...]` means any number of integers. The three dots allow the length to vary.
- This spelling works in Python 3.9 and later. An editor can flag mistakes, but Python doesn’t automatically check the items when you assign the value.

## Putting it together

### How do I find the best passage for a study question?

- Imagine your search for “Which rights are protected by the Constitution?” has already produced a list of results. Each record contains a reference and a score. The reference itself is a tuple holding the book, page and chunk number.

```python
results = [
    (("Polity.pdf", 42, 3), 0.94),
    (("History.pdf", 18, 1), 0.76),
    (("Polity.pdf", 44, 0), 0.89)
]

def best_passage(records, cutoff):
    best = None
    for reference, score in records:
        if score < cutoff:
            continue
        if best is None or score > best[1]:
            best = (reference, score)
    return best

match = best_passage(results, 0.85)
if match is None:
    print("No match")
else:
    (book, page, chunk), score = match
    print(f"{book}, page {page}, chunk {chunk} ({score:.2f})")
```

**Output**

```text
Polity.pdf, page 42, chunk 3 (0.94)
```

- `best` starts as `None`. The first score, 0.94, qualifies, so the program saves the whole pair. Because `best is None` is true on that first turn, Python skips the check of `best[1]`.
- The next score, 0.76, is below the cutoff. `continue` moves straight to the next record. The last score, 0.89, qualifies but doesn’t beat 0.94.
- `(book, page, chunk), score = match` unpacks the winning pair and its reference in one line.
- With `best_passage([], 0.85)` or `best_passage(results, 0.99)`, the function returns `None` and the program prints `No match`. When two qualifying scores tie, the first stays because the comparison uses `>`.
