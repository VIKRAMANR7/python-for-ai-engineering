# Python lists

- Suppose you want to keep the marks from three tests. You could give each mark a separate name. With a **list**, you can keep all three under one name and add the next mark when it arrives.

```python
scores = [72, 85, 72]
print(scores)       # [72, 85, 72]
print(len(scores))  # 3

scores.append(90)
print(scores)       # [72, 85, 72, 90]
```

- The square brackets `[]` hold the items. Commas separate them. `len(scores)` counts the items, including both copies of 72.
- A list is **ordered**. Python keeps the marks in the order you enter them. Ordered doesn’t mean sorted.
- A list is **mutable**. You can change its contents after creating it. Here, `append(90)` adds one more mark at the end.
- In the examples, `#` starts a comment. We’ll use it to show the result beside short lines of code.

## Creating lists

### How do I create a list?

```python
models = ["Model A", "Model B", "Model C"]
scores = [0.92, 0.87, 0.95]
empty = []
mixed = ["Model C", 2.5, True, None]

print(type(models))  # <class 'list'>
print(len(empty))    # 0
```

- A list can hold items of the same type or mixed types, though keeping one kind of data per list makes your code much easier to work with.
- An empty list `[]` is useful when you want to start with nothing and collect items as your program runs.
- Every list keeps items in the exact order you put them in.

### Why do `list("AI")` and `["AI"]` give different results?

```python
letters = list("AI")
numbers = list(range(4))

print(letters)  # ['A', 'I']
print(numbers)  # [0, 1, 2, 3]
```

- An **iterable** is something Python can take items from one at a time. A string supplies characters. `range(4)` supplies the numbers from 0 up to, but excluding, 4.
- `list("AI")` takes the two letters separately. `["AI"]` holds one whole word, so its length is 1. Both `list()` and `[]` create an empty list.

## Reading and changing items

### What’s the difference between a position and a value?

```python
scores = [72, 85, 60, 90]
print(scores[0])   # 72
print(scores[1])   # 85
print(scores[-1])  # 90
print(scores[-2])  # 60
```

| How you count | First | Second | Third | Fourth |
| --- | --- | --- | --- | --- |
| Value | 72 | 85 | 60 | 90 |
| Index from the beginning | `0` | `1` | `2` | `3` |
| Index from the end | `-4` | `-3` | `-2` | `-1` |

- An **index** is a position. In `scores[1]`, the index is 1 and the value is 85.
- From the beginning, count from zero. From the end, count backwards from `-1`. That’s why `scores[3]` and `scores[-1]` both give 90.

### Why does `scores[len(scores)]` give an error?

```python
scores = [72, 85, 60]
print(len(scores))              # 3
print(scores[len(scores) - 1])  # 60
```

- Three items occupy positions 0, 1 and 2. The last index from the beginning is the length minus one. `scores[3]` and `scores[-4]` both raise `IndexError` because those positions don’t exist.

### How do I read the last item when the list might be empty?

```python
scores = []
if scores:
    print(scores[-1])
else:
    print("No scores yet")
```

**Output**

```text
No scores yet
```

- `if scores:` asks whether the list contains at least one item. Use `if not scores:` to check for an empty list.
- `[0]`, `[False]` and `[None]` each have one item. The test looks at the list’s length, not the value inside it.

### Can I add a new item by assigning to the next index?

```python
scores = [72, 85, 60]
scores[1] = 88
print(scores)  # [72, 88, 60]

scores.append(90)
print(scores)  # [72, 88, 60, 90]
```

- `scores[1] = 88` replaces an existing mark **in place**, meaning the same list now contains the new mark. Strings don’t let you replace individual characters this way.
- Before the append, `scores[3] = 90` would raise `IndexError`. Use `append()` to create that fourth position.

## Taking part of a list

### How do I read `nums[1:4]`?

```python
nums = [10, 20, 30, 40, 50, 60]

print(nums[1:4])   # [20, 30, 40]
print(nums[:3])    # [10, 20, 30]
print(nums[3:])    # [40, 50, 60]
print(nums[-2:])   # [50, 60]
print(nums[::2])   # [10, 30, 50]
print(nums[::-1])  # [60, 50, 40, 30, 20, 10]
```

- A **slice** gives you a new list containing selected items. Read `nums[1:4]` as “start at index 1 and stop just before index 4.” That selects indexes 1, 2 and 3.
- In `nums[start:stop:step]`, the step tells Python how far to move each time. With a positive step, missing limits let you start at the beginning or continue to the end. `nums[::2]` takes indexes 0, 2 and 4.
- A negative step moves backwards. `nums[::-1]` starts at the last item and goes all the way back to the first. `nums[4:1:-1]` takes indexes 4, 3 and 2, giving `[50, 40, 30]`.
- `nums[4:1]` gives `[]`. The default step moves forward, so it can’t reach an earlier stop.

### Why can I ask for the first 100 items when I only have three?

```python
nums = [10, 20, 30]

print(nums[:100])  # [10, 20, 30]
print(nums[100:])  # []
```

- An index asks for one particular item. A slice asks for whatever is available in a range. `nums[:100]` returns all three items. `nums[100:]` starts beyond the end and gives an empty list.
- `nums[::0]` raises `ValueError` because a step of zero can’t move to another position.

### Can I change several items at once?

```python
nums = [10, 20, 30, 40, 50]

nums[1:3] = [200, 300]  # replace two items with two items
print(nums)             # [10, 200, 300, 40, 50]

nums[1:3] = [99]        # replace two items with one item
print(nums)             # [10, 99, 40, 50]

nums[1:1] = [15, 18]    # insert without deleting anything
print(nums)             # [10, 15, 18, 99, 40, 50]

nums[1:3] = []          # delete a range of items
print(nums)             # [10, 99, 40, 50]
```

- Follow the two middle positions after each change. A continuous slice can grow or shrink. In `nums[1:1]` the start and stop are equal, so nothing is removed before the new items go in.
- If you select every second item, the replacement must have exactly as many items as the positions you selected.

```python
nums = [10, 20, 30, 40, 50]
nums[::2] = [1, 2, 3]
print(nums)  # [1, 20, 2, 40, 3]
```

- The selected positions are 0, 2 and 4. Supplying only two replacements here raises `ValueError`.

## Adding and joining items

### What is the difference between `append()` and `extend()`?

```python
a = [1, 2]
a.append([3, 4])
print(a)  # [1, 2, [3, 4]]

b = [1, 2]
b.extend([3, 4])
print(b)  # [1, 2, 3, 4]
```

- `append(item)` adds **one single item** to the end of the list. If you pass another list, that entire list becomes one nested element.
- `extend(iterable)` loops through the iterable you pass and adds **each element individually** to the end of the list.

### Why did `extend("llm")` add three separate letters?

```python
tags = ["ai"]
tags.extend("llm")

print(tags)  # ['ai', 'l', 'l', 'm']
```

- Strings are iterable, so `extend()` unpacks `"llm"` into `'l'`, `'l'`, and `'m'`.
- To add a single string to a list, always use `tags.append("llm")` (or `tags.extend(["llm"])`).

### How do I insert an item at a specific position?

```python
letters = ["a", "c"]
letters.insert(1, "b")
print(letters)  # ['a', 'b', 'c']

letters.insert(100, "z")
print(letters)  # ['a', 'b', 'c', 'z']

letters.insert(-1, "y")
print(letters)  # ['a', 'b', 'c', 'y', 'z']
```

- `insert(index, item)` places `item` **before** the given index and shifts later items to the right.
- If the positive index is past the end of the list, Python simply places the item at the end without raising an error.
- `insert(-1, "y")` puts `"y"` before the last item. Use `append()` when you want it after the last item.

### Why did `items = items.append("c")` turn my list into `None`?

```python
items = ["a", "b"]
items = items.append("c")

print(items)  # None
```

- These methods change the list and return `None` — `append()`, `extend()`, `insert()`, `remove()`, `clear()`, `sort()`, and `reverse()`. The exception to remember is `pop()`, which gives you the removed item.
- Call `items.append("c")` on its own line without assigning the result back.

### What’s the difference between `+` and `+=`?

```python
a = [1, 2]
alias_a = a
a = a + [3]
print(a, alias_a)  # [1, 2, 3] [1, 2]

b = [1, 2]
alias_b = b
b += [3]
print(b, alias_b)  # [1, 2, 3] [1, 2, 3]
```

- Read `alias_a = a` as “give this list a second name.” The `+` in `a = a + [3]` creates a new list. Only `a` is given that new list.
- With `b += [3]`, Python adds to the existing list, so both names show the change. `+=` is an instruction, like `=`. You can’t save a return value from it.

| Goal | Example | What changes? |
| --- | --- | --- |
| Add one item | `a.append(x)` | The original list |
| Add each item separately | `a.extend(items)` | The original list |
| Insert before an index | `a.insert(i, x)` | The original list |
| Join two lists | `a + b` | You get a new list |
| Add several items to the same list | `a += items` | The original list |

### What does multiplying a list do?

```python
numbers = [1, 2, 3]
print(numbers * 2)  # [1, 2, 3, 1, 2, 3]
print([0] * 4)      # [0, 0, 0, 0]
```

- `* 2` repeats the whole list twice. To double each number, you need to work with the items one at a time.

## Removing items

### What is the difference between `remove()`, `pop()`, `del`, and `clear()`?

```python
items = ["a", "b", "c", "b"]
items.remove("b")
print(items)  # ['a', 'c', 'b']

stack = ["step1", "step2", "step3"]
last = stack.pop()
first = stack.pop(0)
print(last, first, stack)  # step3 step1 ['step2']

nums = [10, 20, 30, 40, 50]
del nums[1]
del nums[1:3]
print(nums)  # [10, 50]

nums.clear()
print(nums)  # []
```

- Use `remove(value)` when you know the **value** you want gone. It deletes only the **first** match.
- Use `pop()` when you want to remove an item by **position** and **keep the removed value** (by default it removes the last item).
- Use `del` when you want to delete an index or a whole slice without needing the removed values back.
- Use `clear()` when you want to empty the entire list in place.

| Operation | Targets by | Returns removed item? | Error if missing / out of range |
| --- | --- | --- | --- |
| `a.remove(val)` | First matching value | No (`None`) | `ValueError` |
| `a.pop()` / `a.pop(i)` | Last item or index `i` | Yes | `IndexError` |
| `del a[i]` / `del a[i:j]` | Index or slice | No (statement) | `IndexError` (index only) |
| `a.clear()` | All items | No (`None`) | Never |

### How do I avoid an error when there’s nothing to remove?

```python
items = ["a", "b"]

if "z" in items:
    items.remove("z")

empty = []
if empty:
    empty.pop()
```

- `remove("z")` raises `ValueError` when there’s no `"z"`. Check membership first if a missing value is expected.
- `[].pop()` raises `IndexError: pop from empty list`. On a nonempty list, `[10, 20].pop(5)` raises `IndexError: pop index out of range`. Checking `if items:` makes `pop()` safe but doesn’t guarantee an arbitrary index exists.

### Why is `items.clear()` different from `items = []`?

```python
a = [1, 2, 3]
b = a
a.clear()
print(a, b)  # [] []

x = [1, 2, 3]
y = x
x = []
print(x, y)  # [] [1, 2, 3]
```

- `a.clear()` empties the existing list object, so `b` becomes empty too.
- `x = []` creates a new empty list and points `x` at it, leaving `y` with the original `[1, 2, 3]`.

## Finding items

### How do I check if an item is in a list or count it?

```python
fruits = ["apple", "banana", "apple", "cherry"]

print("banana" in fruits)       # True
print("mango" not in fruits)    # True
print(fruits.count("apple"))    # 2
print(fruits.index("apple"))    # 0
print(fruits.index("apple", 1)) # 2
```

- `in` and `not in` check membership and return `True` or `False`.
- `count(value)` returns how many times a value appears (`0` if it is not there).
- `index(value)` returns the position of the **first** match. You can pass a starting index like `fruits.index("apple", 1)` to search further in the list. If the item is missing, `index()` raises `ValueError`.
- `"app" in ["apple"]` gives `False` because a list checks whole items. `"app" in "apple"` gives `True` because a string can contain a smaller piece of text.

### How do I find the highest score and its position?

```python
scores = [78, 92, 85, 92]
highest = max(scores)
print(highest)               # 92
print(scores.index(highest)) # 1
print(scores.index(min(scores)))  # 0
```

- Two students scored 92. `index()` gives only the first matching position. To collect both positions, we’ll use `enumerate()` below.

## Sorting and reversing

### What is the difference between `sort()` and `sorted()`?

```python
nums = [42, 7, 19, 3]
nums.sort()
print(nums)  # [3, 7, 19, 42]

nums.sort(reverse=True)
print(nums)  # [42, 19, 7, 3]

original = [42, 7, 19, 3]
ordered = sorted(original)
print(original)  # [42, 7, 19, 3]
print(ordered)   # [3, 7, 19, 42]
```

- `nums.sort()` rearranges the list **in place** and returns `None`.
- `sorted(original)` leaves `original` untouched and returns a **new** sorted list.
- Both accept `reverse=True` to sort from highest to lowest.

### How do I sort by length or ignore uppercase and lowercase?

```python
words = ["banana", "apple", "Cherry"]

print(sorted(words))                 # ['Cherry', 'apple', 'banana']
print(sorted(words, key=str.lower))  # ['apple', 'banana', 'Cherry']

models = ["gemini", "gpt", "claude"]
print(sorted(models, key=len))       # ['gpt', 'gemini', 'claude']
```

- For ordinary English letters, Python places A–Z before a–z when comparing characters, which is why `"Cherry"` comes before `"apple"`.
- Passing `key=str.lower` tells Python to compare lowercase versions without changing the actual strings in the list.
- Passing `key=len` sorts items from shortest to longest.
- Both `"gemini"` and `"claude"` have six letters. They keep their original order because their lengths tie. Python calls this a **stable sort**.
- Write `key=len` instead of `key=len()`. You give Python the function so it can call it once for each item.

### Why does `"10"` come before `"2"`?

```python
marks = ["10", "2", "30", "4"]
print(sorted(marks))           # ['10', '2', '30', '4']
print(sorted(marks, key=int))  # ['2', '4', '10', '30']
print(sorted(map(int, marks))) # [2, 4, 10, 30]
```

- As text, `"10"` starts with `"1"`, which comes before `"2"`. With `key=int`, Python uses numbers to decide the order but keeps the original strings. `map(int, marks)` converts the items themselves before sorting.
- `sorted([1, "a", 2])` raises `TypeError` because Python can’t order a string and an integer this way. A mixture of integers and floats, such as `[2, 1.5]`, sorts normally.

### How do I reverse a list?

```python
nums = [1, 2, 3]
nums.reverse()
print(nums)                 # [3, 2, 1]

original = [1, 2, 3]
copy_rev = original[::-1]
print(original, copy_rev)   # [1, 2, 3] [3, 2, 1]

for n in reversed(original):
    print(n, end=" ")       # 3 2 1
```

- `nums.reverse()` reverses the list **in place** and returns `None`.
- `original[::-1]` creates a **new** reversed list and keeps `original` unchanged.
- `reversed(original)` gives you items in reverse order one by one inside a loop without building a full copy in memory.
- Reversing changes the direction, not the size order. Reversing `[3, 1, 2]` gives `[2, 1, 3]`. Sorting it with `reverse=True` gives `[3, 2, 1]`.

## Working through a list

### How do I loop over a list with and without positions?

```python
models = ["Model A", "Model B", "Model C"]

for model in models:
    print(model)

for i, model in enumerate(models, start=1):
    print(f"{i}. {model}")
```

**Output**

```text
Model A
Model B
Model C
1. Model A
2. Model B
3. Model C
```

- Loop directly over the list (`for model in models:`) when you only need the values.
- Use `enumerate()` when you need both the position and the value. Passing `start=1` is handy for human-friendly numbering.
- Without `start=1`, `enumerate()` starts at zero. Use that default when you need actual list indexes. Starting at 1 changes the labels you print, not the positions in the list.

### Why didn’t my loop double the numbers?

```python
numbers = [1, 2, 3]
for number in numbers:
    number = number * 2

print(numbers)  # [1, 2, 3]
```

- The first time through, `number` refers to 1. The assignment makes that name refer to 2. It never writes anything back to `numbers[0]`.
- To change the list itself, use the index to say which position should receive the new value.

```python
numbers = [1, 2, 3]
for i, number in enumerate(numbers):
    numbers[i] = number * 2

print(numbers)  # [2, 4, 6]
```

## Building a new list

### How can I double each number and keep the original list?

```python
numbers = [1, 2, 3]
doubled = []

for number in numbers:
    doubled.append(number * 2)

print(numbers)  # [1, 2, 3]
print(doubled)  # [2, 4, 6]
```

- Start with `[]`. After the first turn, `doubled` contains `[2]`. Next it becomes `[2, 4]`, and finally `[2, 4, 6]`.
- A **list comprehension** gives you a shorter way to build the same list.

```python
numbers = [1, 2, 3]
doubled = [number * 2 for number in numbers]
print(doubled)  # [2, 4, 6]
```

- Read `for number in numbers` first. Take one number at a time. Then read `number * 2` to see what goes into the new list. The square brackets collect the answers.

### Why does `if` sometimes go at the end and sometimes before `for`?

```python
scores = [-5, 3, -2, 8]
kept = [s for s in scores if s >= 0]
fixed = [s if s >= 0 else 0 for s in scores]

print(kept)   # [3, 8]
print(fixed)  # [0, 3, 0, 8]
```

- An `if` at the end decides **whether to include the item**. Only two scores qualify.
- The `if ... else` before `for` decides **what to put in each position**. We still have four scores. This matters if each position belongs to a particular student.

### How do I find every position of a repeated value?

```python
scores = [78, 92, 85, 92]
positions = [i for i, score in enumerate(scores) if score == 92]
print(positions)  # [1, 3]
```

- `enumerate` gives you a position and a score. Check the score, then keep the position. That’s why the first item inside the brackets is `i`.

### Why does removing items while looping skip elements?

```python
nums = [2, 4, 6, 7]
for n in nums:
    if n % 2 == 0:
        nums.remove(n)

print(nums)  # [4, 7]  <-- 4 was skipped!
```

- When Python removes `2` at index `0`, every remaining item shifts one slot to the left, so `4` moves into index `0`. The loop then steps forward to index `1` (`6`) and never checks `4`.
- Build a new list of the numbers you want to keep. Here `n % 2 != 0` keeps the odd numbers.

```python
nums = [2, 4, 6, 7]
nums = [n for n in nums if n % 2 != 0]

print(nums)  # [7]
```

- Replacing an item at its current index keeps the positions in place. Removing an item shifts what comes after it. That’s why these two loops behave differently.

## Unpacking and pairing items

### How do I unpack a list into variables?

```python
first, second, third = ["Model A", "Model B", "Model C"]
print(first, second, third)  # Model A Model B Model C

head, *middle, tail = [10, 20, 30, 40, 50]
print(head)    # 10
print(middle)  # [20, 30, 40]
print(tail)    # 50
```

- Regular unpacking assigns each item to its own variable, as long as the counts match (otherwise Python raises `ValueError`).
- Putting `*` before one variable collects any leftover items into a list — great for grabbing the first and last items while keeping everything in between.
- With `head, *middle, tail = [10, 20]`, the middle is `[]`. You still need at least two items for `head` and `tail`.

### How do I keep each model beside its score?

```python
models = ["A", "B", "C"]
scores = [0.92, 0.87, 0.95]
pairs = list(zip(models, scores))
print(pairs)  # [('A', 0.92), ('B', 0.87), ('C', 0.95)]
```

- `zip()` takes the first item from each list, then the second from each, and so on. Each pair is a **tuple**, a group of values written together here in parentheses.
- `list()` saves the pairs for later. If you only need them once, you can loop directly with `for model, score in zip(models, scores):`.

### What happens when one score is missing?

```python
models = ["A", "B", "C"]
scores = [0.92, 0.87]
print(list(zip(models, scores)))  # [('A', 0.92), ('B', 0.87)]
```

- `zip()` stops when either list runs out. Model C disappears from the result without a warning.
- If every model needs a score, compare the lengths before pairing. On Python 3.10 or later, `list(zip(models, scores, strict=True))` raises `ValueError` for this mismatch.
- Matching lengths alone can’t tell you whether the order is right. Keep the names and scores together before sorting or filtering. Sorting only the scores could give model A someone else’s result.

### How do I remove duplicates without changing the order?

```python
tags = ["python", "ai", "llm", "python", "ai", "rag"]
unique = []
for tag in tags:
    if tag not in unique:
        unique.append(tag)

print(unique)                       # ['python', 'ai', 'llm', 'rag']
print(list(dict.fromkeys(tags)))    # ['python', 'ai', 'llm', 'rag']
```

- The loop adds a tag only on its first appearance. The shortcut builds a dictionary using each tag as a key. A key appears only once and keeps its first position. `list()` collects those keys.
- This works for strings and integers. Lists and dictionaries can’t be dictionary keys, so don’t use the shortcut directly on rows or chat messages.

## Summarising a list

### Which built-in helpers work directly on lists?

```python
scores = [0.92, 0.87, 0.95, 0.78]

print(len(scores))             # 4
print(min(scores))             # 0.78
print(max(scores))             # 0.95
print(f"{sum(scores):.2f}")    # 3.52
print(any([False, True]))      # True
print(all([True, False]))      # False
```

- `len()`, `min()`, `max()`, and `sum()` summarize numeric lists quickly. The `:.2f` format shows the total to two decimal places without changing the stored numbers.
- `any()` returns `True` if **at least one** item counts as true; `all()` returns `True` only if **every** item counts as true.

### What if no scores have arrived?

```python
scores = []
print(len(scores))  # 0
print(sum(scores))  # 0
print(any(scores))  # False
print(all(scores))  # True

if scores:
    average = sum(scores) / len(scores)
else:
    average = None

print(average)  # None
```

- `min([])` and `max([])` raise `ValueError`. Dividing by the length of an empty list raises `ZeroDivisionError`. Check the list first.
- `None` means there’s no average yet. An average of zero would mean we received scores.
- `any([])` finds no item that passes. `all([])` finds no item that fails. If you need at least one score and everyone must pass, use `bool(scores) and all(s >= 40 for s in scores)`.

## Sharing and copying lists

### Do two equal lists have to be the same list?

```python
a = [1, 2]
b = [1, 2]
c = a
print(a == b)     # True
print(a is b)     # False
print(a is c)     # True
print(a == [2, 1])  # False
```

- `==` compares the items in order. `is` checks whether both names refer to one list. We created `b` separately. We gave `a` another name, `c`.

### Why did changing `b` also change `a`?

```python
a = [1, 2, 3]
b = a
b.append(4)

print(a)       # [1, 2, 3, 4]
print(b)       # [1, 2, 3, 4]
print(a is b)  # True
```

- `b = a` does **not** copy the list. Both `a` and `b` are names pointing to the exact same list in memory (called **aliasing**).
- Any change made through `b` immediately shows up in `a`.

### How do I make an independent copy of a flat list?

```python
a = [1, 2, 3]
b = a.copy()    # a[:] and list(a) do the same thing
b.append(4)

print(a)       # [1, 2, 3]
print(b)       # [1, 2, 3, 4]
print(a is b)  # False
```

- `a.copy()`, `a[:]`, and `list(a)` all create a new outer list. For a flat list of numbers or strings, `a.copy()` is clear, readable, and safe.

### Can a function change the list I give it?

```python
def add_tag(tags):
    tags.append("python")

topics = ["ai"]
add_tag(topics)
print(topics)  # ['ai', 'python']
```

- Inside the function, `tags` refers to the same list as `topics`. Adding an item changes that list. There’s no need to assign the result of the call to `topics`.
- To leave the original alone, build and return a new list.

```python
def with_tag(tags):
    return tags + ["python"]

topics = ["ai"]
updated = with_tag(topics)
print(topics)   # ['ai']
print(updated)  # ['ai', 'python']
```

## Lists inside lists

### How do I read a row and then a column?

- A **nested list** is a list that contains other lists. Here each inner list represents one student’s marks in three subjects.

```python
marks = [
    [72, 80, 91],
    [65, 88, 76]
]

print(marks[1])     # [65, 88, 76]
print(marks[1][2])  # 76
print(len(marks))   # 2
print(len(marks[0]))  # 3
```

| Row | Maths (0) | English (1) | Science (2) |
| --- | --- | --- | --- |
| Ana (0) | 72 | 80 | 91 |
| Ravi (1) | 65 | 88 | 76 |

- Read `marks[1][2]` from left to right. The first pair of brackets selects Ravi’s row. The second selects his science mark.
- `len(marks[0])` counts only the first row. It assumes a first row exists. Python lets different rows have different lengths.

### How do I collect one subject or correct one mark?

```python
marks = [[72, 80, 91], [65, 88, 76]]
english = [row[1] for row in marks]
print(english)  # [80, 88]

marks[1][2] = 79
print(marks[1])  # [65, 88, 79]
```

- Each row must have a second item for `row[1]` to work. Changing Ravi’s science mark leaves his English mark alone.

### Why did changing one row change every row?

```python
zeros = [0] * 4
zeros[0] = 9
print(zeros)  # [9, 0, 0, 0]

bad_grid = [[0] * 3] * 3
bad_grid[0][0] = 1
print(bad_grid)  # [[1, 0, 0], [1, 0, 0], [1, 0, 0]]

good_grid = [[0] * 3 for _ in range(3)]
good_grid[0][0] = 1
print(good_grid)  # [[1, 0, 0], [0, 0, 0], [0, 0, 0]]
```

- With `[0] * 4`, replacing the first number changes one position. With `[[0] * 3] * 3`, Python makes one row, then puts that same row into the outer list three times. Editing the first cell shows up in every row.
- In `[[0] * 3 for _ in range(3)]`, Python builds a fresh row on each turn. The underscore means we don’t need the turn number.

### Why does a copied list still share its rows?

```python
import copy

original = [[10, 20], [30, 40]]
shallow = original.copy()
deep = copy.deepcopy(original)

shallow[0][0] = 99
print(original)  # [[99, 20], [30, 40]]
print(deep)      # [[10, 20], [30, 40]]
```

- A **shallow copy** creates a new outer list. The rows inside still belong to both lists. Appending a new row to `shallow` affects only `shallow`, but editing a shared row affects both.
- A **deep copy** also copies the rows in this example. We made it before changing the first cell, so it still shows 10.

| What you write | New outer list? | Separate inner lists in this example? |
| --- | --- | --- |
| `b = a` | No | No |
| `b = a.copy()`, `b = a[:]` or `b = list(a)` | Yes | No |
| `b = copy.deepcopy(a)` | Yes | Yes |

## Choosing a list operation

### How do I undo the most recent action?

```python
actions = []
actions.append("Add title")
actions.append("Add image")
print(actions.pop())  # Add image
print(actions)        # ['Add title']
```

- A **stack** takes out the last item you put in. Here `pop()` tells you which action to undo. The application still has to undo that action.
- If you need the oldest item first, `pop(0)` works. For a large queue with frequent removals from the front, Python’s `collections.deque` has a method called `popleft()` that avoids shifting the other items.

### Why does removing the first item take more work?

- Imagine removing 10 from `[10, 20, 30, 40]`. The three remaining items move one position to the left. Removing 40 from the end leaves the other positions alone.
- The table describes how the work usually grows in CPython, the most common Python implementation. `n` is the length of the list and `k` is the number of items copied. We assume that comparing two items is quick.

| Operation | Work as the list grows | Why |
| --- | --- | --- |
| `len(a)`, `a[i]` | O(1) | Python knows the length and can go straight to a position. |
| `a.append(x)`, `a.pop()` | O(1) on average over many calls | Most changes at the end take little work. Occasionally Python adjusts the storage. |
| `a.insert(0, x)`, `a.pop(0)` | O(n) | Other items have to move. |
| `x in a`, `a.index(x)`, `a.remove(x)` | O(n) in the worst case | The search may reach the end. Removing an item can also shift others. |
| `a.copy()` | O(n) | Copy every position into another list. |
| `a[start:stop]` | O(k) for a nonempty slice | Copy the selected positions. |
| `a.sort()` | O(n log n) in the worst case | Ordering items can take several rounds of comparisons. |

- Read `O(1)` as roughly the same work even when the list grows. With `O(n)`, twice as many items can mean about twice the work. `O(n log n)` grows faster than a single pass through the list.

## Using lists in an AI app

### How do I clean text extracted from a textbook?

- Imagine that you’ve split a textbook into short pieces of text, often called **chunks**. Some pieces contain only spaces.

```python
chunks = ["  Indian Constitution  ", "", "   ", "Fundamental Rights", " Parliament "]
cleaned = []

for chunk in chunks:
    text = chunk.strip()
    if text:
        cleaned.append(text)

print(cleaned)  # ['Indian Constitution', 'Fundamental Rights', 'Parliament']
```

- `strip()` removes spaces at the ends. If nothing is left, `if text:` skips that piece. A piece containing several words stays together as one item.

### How do I process three documents at a time?

```python
documents = ["A", "B", "C", "D", "E", "F", "G"]
batch_size = 3

for start in range(0, len(documents), batch_size):
    batch = documents[start:start + batch_size]
    print(batch)
```

**Output**

```text
['A', 'B', 'C']
['D', 'E', 'F']
['G']
```

- A **batch** is a group you process together. Use a positive whole number for the group size. Here `range(0, 7, 3)` supplies the starting positions 0, 3 and 6.
- The last slice is `documents[6:9]`. Only one document remains. Slicing keeps it without asking you to add two empty items.

### How do I change a test prompt without editing the real chat?

- Think of a chat as a list of messages in the order they were sent. In this example each message is a dictionary. The key `"role"` tells us who sent it and `"content"` holds the text.
- Read `messages[0]["content"]` in two steps. First select the first message. Then look up its text.

```python
import copy

messages = [
    {"role": "system", "content": "Answer in one sentence."},
    {"role": "user", "content": "What is a Python list?"}
]

# Test a variation on an independent deep copy
test_messages = copy.deepcopy(messages)
test_messages[0]["content"] = "Answer in three bullet points."

# Add the assistant's reply to the real conversation
messages.append({
    "role": "assistant",
    "content": "A Python list is an ordered, changeable collection of items."
})

print("Real system prompt:", messages[0]["content"])
print("Test system prompt:", test_messages[0]["content"])
print("Total real messages:", len(messages))
```

**Output**

```text
Real system prompt: Answer in one sentence.
Test system prompt: Answer in three bullet points.
Total real messages: 3
```

- With `messages.copy()`, changing the text inside the first dictionary would change the real prompt too. Here `deepcopy()` keeps the two dictionaries separate from their originals.
- If you only wanted to append another message to a copy, copying the outer list would be enough.

### How do I rank models when two scores tie?

- Suppose each model has one score. These are made-up numbers for the example. Keep scores of at least 0.85 and show the highest first. When two scores tie, keep the original order.

```python
models = ["Model B", "Model A", "Model C", "Model D"]
scores = [0.92, 0.92, 0.95, 0.73]

def get_score(pair):
    return pair[1]

if len(models) != len(scores):
    print("Check the data. Each model needs one score.")
elif not scores:
    print("No scores yet.")
else:
    passing = []
    for model, score in zip(models, scores):
        if score >= 0.85:
            passing.append((model, score))

    ranked = sorted(passing, key=get_score, reverse=True)
    if not ranked:
        print("No model reached 0.85.")

    for rank, pair in enumerate(ranked, start=1):
        model, score = pair
        print(f"{rank}. {model} ({score:.2f})")

    average = sum(scores) / len(scores)
    print(f"Average across all models: {average:.2f}")
```

**Output**

```text
1. Model C (0.95)
2. Model B (0.92)
3. Model A (0.92)
Average across all models: 0.88
```

- Each pair looks like `("Model B", 0.92)`. The name is at index 0 and the score at index 1. `key=get_score` tells Python to use only the score. That’s why B stays ahead of A when they tie.
- Sorting `(score, model)` pairs directly would let the names decide a tie. Choose the field that should decide the order.
- The average includes all four scores, even though only three appear in the ranking. The two checks at the start prevent a missing score from silently dropping a model or an empty list causing division by zero.

### How do I keep the two most relevant documents?

- Suppose a search system gives each document a score. In this example a higher score means a closer match. Store the title and score together from the start.

```python
documents = [
    ("Polity", 0.82),
    ("Economy", 0.95),
    ("History", 0.71),
    ("Geography", 0.89)
]

def get_score(document):
    return document[1]

ranked = sorted(documents, key=get_score, reverse=True)
print(ranked[:2])  # [('Economy', 0.95), ('Geography', 0.89)]
```

- Sorting puts the closest matches first. `[:2]` keeps up to two results. With one match you get one item. With no matches you get `[]`.

## Python lists and NumPy arrays

### Why do the same symbols give different answers in NumPy?

- A Python list works well for messages, document titles and groups of records. **NumPy** is a separate Python library for working with numbers. Its arrays let you calculate with many values at once.
- Compare the same three numbers in a list and a NumPy array. This example requires NumPy.

```python
import numpy as np

numbers = [1, 2, 3]
array = np.array(numbers)

print(numbers * 2)             # [1, 2, 3, 1, 2, 3]
print((array * 2).tolist())    # [2, 4, 6]
print(numbers + numbers)       # [1, 2, 3, 1, 2, 3]
print((array + array).tolist())  # [2, 4, 6]
```

- With lists, `*` repeats and `+` joins. With these arrays, `* 2` doubles each value and `+` adds the values in matching positions.
- `.tolist()` turns each answer back into a Python list so you can compare the results in the same format.
