# Python sets

- Suppose your search step returns document IDs, and two IDs each appear twice. You don’t care how many times they appeared or in what order — you just want to know **which distinct IDs** came back.
- A **set** is a collection of unique items with no fixed order. Duplicates are removed automatically.

```python
doc_ids = {"doc_1", "doc_2", "doc_1", "doc_3", "doc_2"}
print(len(doc_ids))        # 3
print("doc_2" in doc_ids)  # True
print(sorted(doc_ids))     # ['doc_1', 'doc_2', 'doc_3']
```

- Curly braces `{}` hold the items, separated by commas. Even though `"doc_1"` and `"doc_2"` were entered twice, `len(doc_ids)` is 3.
- A set is **unordered**. Python doesn’t guarantee the order you wrote them in, and printing a set directly can display items in a different order from one run to the next. That’s why the examples use `sorted()` whenever we want to print items in a predictable order.
- A set is **mutable**. You can add and remove items after creating it.
- In the examples, `#` starts a comment. The comments beside `print()` show what you should see.

## Creating sets

### How do I create a set?

```python
tags = {"python", "ai", "rag", "python"}
numbers = {10, 20, 30}
empty = set()

print(type(tags))     # <class 'set'>
print(len(tags))      # 3
print(len(empty))     # 0
print(sorted(tags))   # ['ai', 'python', 'rag']
```

- Repeated values inside `{...}` are ignored automatically.
- Use `set()` when you want to start with an empty set and add items as your program runs.

### Why is `{}` not an empty set?

```python
empty_dict = {}
empty_set = set()

print(type(empty_dict))  # <class 'dict'>
print(type(empty_set))   # <class 'set'>
```

- Curly braces are shared by dictionaries and sets. `{}` on its own always creates an empty **dictionary**.
- Write `set()` whenever you need an empty set.

### Why do `set("AI")` and `{"AI"}` give different results?

```python
letters = set("AI")
from_list = set(["gpt", "gemini", "gpt", "claude"])
one_word = {"AI"}

print(sorted(letters))    # ['A', 'I']
print(sorted(from_list))  # ['claude', 'gemini', 'gpt']
print(one_word)           # {'AI'}
```

- `set()` takes items one at a time from something you can loop over. Python calls that an **iterable**. A string supplies individual characters, so `set("AI")` contains `'A'` and `'I'`.
- `{"AI"}` places the whole string inside the set as one item.
- `set(42)` raises `TypeError` because a single integer is not iterable. Write `{42}` for a one-item set containing 42.

### What happens if I pass a dictionary to `set()`?

```python
scores = {"Ana": 90, "Ravi": 80, "Meena": 90}
print(sorted(set(scores)))           # ['Ana', 'Meena', 'Ravi']
print(sorted(set(scores.values())))  # [80, 90]
```

- A dictionary supplies its keys when you loop over it. Here the keys are names. Use `.values()` when you want the scores instead. Two students scored 90, but 90 appears only once in the set.

### Why can’t I put a list inside a set?

```python
valid = {1, "ai", (10, 20), None}
print(len(valid))  # 4

try:
    bad = {[1, 2]}
except TypeError:
    print("Lists cannot go inside a set.")
```

**Output**

```text
4
Lists cannot go inside a set.
```

- Python uses a number called a **hash** to help find an item. A **hashable** value has a hash that stays the same during its lifetime. Values that compare equal must have the same hash. Different values can share a hash, so Python can also check equality.
- Numbers, strings, booleans, `None`, and tuples containing only hashable items work fine. Lists, dictionaries, and regular sets are mutable, so Python refuses to put them inside a set.

### Why does `{1, True, 1.0}` have only one item?

```python
values = {1, True, 1.0}
zeros = {0, False, 0.0}

print(len(values))  # 1
print(len(zeros))   # 1
```

- In Python, `1 == True == 1.0` and `0 == False == 0.0`, and equal numbers share the same hash.
- A set counts each group of equal numbers once. If your data mixes answers like `True` with IDs like `1`, keep them in separate collections.

## Finding and comparing items

### Why does `tags[0]` give an error?

```python
tags = {"python", "ai", "rag"}

try:
    print(tags[0])
except TypeError:
    print("Sets do not support indexing.")
```

**Output**

```text
Sets do not support indexing.
```

- Because a set has no fixed positions, you cannot index (`tags[0]`) or slice (`tags[:2]`) it.
- Instead, check whether an item is present with `in` or `not in`, check whether a set is empty with `if tags:`, and loop over it with `for`.

```python
tags = {"python", "ai", "rag"}

print("ai" in tags)
print("sql" not in tags)

if tags:
    for tag in sorted(tags):
        print(tag)
```

**Output**

```text
True
True
ai
python
rag
```

- You can loop directly with `for tag in tags:` when the display order doesn’t matter. Use `sorted(tags)` when you want consistent output.

### Does `sorted()` put the set itself in order?

```python
numbers = {30, 10, 20}
ordered = sorted(numbers)
print(ordered)        # [10, 20, 30]
print(type(ordered))  # <class 'list'>
print(type(numbers))  # <class 'set'>
```

- `sorted()` gives you a new list. You can read `ordered[0]` because that list has positions. The original set still has none.
- A set can contain both `10` and `"AI"`, but `sorted({10, "AI"})` raises `TypeError`. Python can’t decide which of those two values comes first.

### Are two sets equal if I enter the items in a different order?

```python
a = {1, 2, 3}
b = {3, 2, 1}
print(a == b)             # True
print(a is b)             # False
print([1, 2] == [2, 1])   # False
print((1, 2) == (2, 1))   # False
```

- `==` asks whether the sets contain the same items. `is` asks whether both names refer to the very same set. Here we created two sets.
- Lists and tuples also compare positions. That’s why switching the order changes the last two answers.

### Is a set containing zero empty?

```python
print(bool(set()))   # False
print(bool({0}))     # True
print(bool({None}))  # True
```

- `if not tags:` checks whether there are no items. `{0}` has one item, even though zero on its own counts as false.

## Adding and removing items

### What’s the difference between `add()` and `update()`?

```python
models = {"gpt-4", "claude"}
models.add("gemini")
models.add("gpt-4")  # duplicate — ignored
print(sorted(models))  # ['claude', 'gemini', 'gpt-4']

models.update(["llama", "mistral"])
print(sorted(models))  # ['claude', 'gemini', 'gpt-4', 'llama', 'mistral']
```

- `add(item)` adds **one single item**. If the item is already present, the set stays unchanged.
- `update(iterable)` loops over the iterable and adds **each element individually**.
- Watch out when passing a string to `update()`:

```python
tags = {"ai"}
tags.update("llm")
print(sorted(tags))  # ['ai', 'l', 'm']
```

- Because a string is iterable, `tags.update("llm")` adds `'l'` and `'m'` (and ignores the second `'l'`). Always use `tags.add("llm")` to add one string.

### What if the item is a pair?

```python
pages = set()
pages.add(("Polity.pdf", 42))
print(pages)  # {('Polity.pdf', 42)}

numbers = set()
numbers.update((10, 20))
print(sorted(numbers))  # [10, 20]
```

- `add()` keeps the pair together. `update()` takes the pair apart. If the book and page identify one passage, use `add()`.
- `numbers.add([30, 40])` raises `TypeError` because a list can’t be a set member. `numbers.update([30, 40])` works because each number can be a member.

### What’s the difference between `remove()`, `discard()`, `pop()`, and `clear()`?

```python
models = {"gpt-4", "claude", "gemini"}

models.remove("claude")
models.discard("gemini")
models.discard("unknown")  # safe — no error
print(models)              # {'gpt-4'}

removed = models.pop()
print(removed, models)     # gpt-4 set()

items = {1, 2, 3}
items.clear()
print(items)               # set()
```

| Operation | What it does | If item is missing / set is empty |
| --- | --- | --- |
| `s.remove(x)` | Removes `x` in place | Raises `KeyError` |
| `s.discard(x)` | Removes `x` in place if present | Does nothing (no error) |
| `s.pop()` | Removes and returns an arbitrary item | Raises `KeyError` |
| `s.clear()` | Removes all items in place | Never raises an error |

- Prefer `discard(x)` when the item might not be in the set. Use `remove(x)` when a missing item signals a bug you want to catch.
- Unlike a list’s `pop()`, a set’s `pop()` removes an **arbitrary** item, not the "last" one. Don’t depend on which item it returns.
- Just like lists, `add()`, `update()`, `remove()`, `discard()`, and `clear()` modify the set in place and return `None`. Don’t write `models = models.add("gemini")`.

**Try it** — After `tags = {"ai"}`, what will `result = tags.add("python")` put in `result`?

<details>
<summary>Check your answer</summary>

`result` is `None`. The set itself changed. `sorted(tags)` gives `['ai', 'python']`.

</details>

## Comparing two groups

### How do I choose the right set operation?

- Suppose Ana solved questions 1, 2, 3 and 4. Ravi solved 3, 4, 5 and 6. Before looking at the symbols, separate the questions into three groups.

| Only Ana | Both students | Only Ravi |
| :---: | :---: | :---: |
| 1, 2 | 3, 4 | 5, 6 |

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

print(sorted(a | b))  # [1, 2, 3, 4, 5, 6]
print(sorted(a & b))  # [3, 4]
print(sorted(a - b))  # [1, 2]
print(sorted(b - a))  # [5, 6]
print(sorted(a ^ b))  # [1, 2, 5, 6]
```

| Question | Only Ana | Both | Only Ravi | Expression |
| --- | :---: | :---: | :---: | --- |
| Did at least one solve it? | ✓ | ✓ | ✓ | `a \| b` |
| Did both solve it? | | ✓ | | `a & b` |
| Did Ana alone solve it? | ✓ | | | `a - b` |
| Did Ravi alone solve it? | | | ✓ | `b - a` |
| Did exactly one solve it? | ✓ | | ✓ | `a ^ b` |

- The **union** includes all three groups. The **intersection** keeps only the middle.
- For **difference**, start with the set on the left and cross out anything you find on the right.
- **Symmetric difference** keeps the two outside groups. Questions 3 and 4 disappear because both students solved them.

### How do I find items in either set, both sets, or only one set?

- Suppose two classes share some students. Set operations let you compare them in one line.

```python
python_class = {"Ana", "Ravi", "Meena", "Vikraman"}
ml_class = {"Ravi", "Meena", "Kiran", "Diya"}

print("Either (union):     ", sorted(python_class | ml_class))
print("Both (intersection):", sorted(python_class & ml_class))
print("Only Python:        ", sorted(python_class - ml_class))
print("Only ML:            ", sorted(ml_class - python_class))
print("Exactly one class:  ", sorted(python_class ^ ml_class))
```

**Output**

```text
Either (union):      ['Ana', 'Diya', 'Kiran', 'Meena', 'Ravi', 'Vikraman']
Both (intersection): ['Meena', 'Ravi']
Only Python:         ['Ana', 'Vikraman']
Only ML:             ['Diya', 'Kiran']
Exactly one class:   ['Ana', 'Diya', 'Kiran', 'Vikraman']
```

| Goal | Operator | Method | Meaning |
| --- | --- | --- | --- |
| Union | `a \| b` | `a.union(b)` | Items in `a`, in `b`, or in both |
| Intersection | `a & b` | `a.intersection(b)` | Items in **both** `a` and `b` |
| Difference | `a - b` | `a.difference(b)` | Items in `a` that are **not** in `b` |
| Symmetric difference | `a ^ b` | `a.symmetric_difference(b)` | Items in `a` or `b`, but **not** in both |

- Notice that order matters for difference: `python_class - ml_class` is not the same as `ml_class - python_class`.
- All four operations return a **new set** and leave `python_class` and `ml_class` untouched.

### When should I use the method instead of the operator?

```python
allowed = {"pdf", "txt", "md"}
extra = ["csv", "txt"]

print(sorted(allowed.union(extra)))  # ['csv', 'md', 'pdf', 'txt']

try:
    combined = allowed | extra
except TypeError:
    print("Operators require both sides to be sets.")
```

**Output**

```text
['csv', 'md', 'pdf', 'txt']
Operators require both sides to be sets.
```

- With ordinary Python collections, use the operators between sets or frozen sets. Use a method when the other collection is a list or tuple. Its items still need to be hashable.
- `union()`, `intersection()` and `difference()` accept several collections. `symmetric_difference()` takes exactly one other collection.

### How do I compare three groups?

```python
monday = {1, 2, 3}
tuesday = {2, 3, 4}
wednesday = {3, 4, 5}

print(sorted(monday.union(tuesday, wednesday)))         # [1, 2, 3, 4, 5]
print(sorted(monday.intersection(tuesday, wednesday)))  # [3]
print(sorted(monday.difference(tuesday, wednesday)))    # [1]
```

- Question 3 appeared every day. Question 1 appeared on Monday and neither of the other days.
- Be careful with `a ^ b ^ c`. An item present in all three sets is included too. The “exactly one” rule for `^` is easiest to use with two sets.

**Try it** — With the three days above, which expression finds the questions seen on Wednesday for the first time?

<details>
<summary>Check your answer</summary>

`wednesday - (monday | tuesday)` gives `{5}`. The parentheses collect all earlier questions first.

</details>

## Checking whether one group contains another

### How do I check if one set is inside another or has nothing in common?

```python
basic = {"chat", "export"}
premium = {"chat", "export", "api", "analytics"}
blocked = {"delete_db", "raw_sql"}

print(basic <= premium)             # True
print(basic < premium)              # True
print(premium >= basic)             # True
print(basic <= basic)               # True
print(basic < basic)                # False
print(premium.isdisjoint(blocked))  # True
```

- `a <= b` (`a.issubset(b)`) asks whether **every** item in `a` is also in `b`.
- `a < b` asks whether `a` is a **proper subset** — inside `b` and strictly smaller than `b`.
- `a >= b` (`a.issuperset(b)`) asks whether `a` contains all of `b`.
- `a.isdisjoint(b)` returns `True` when `a` and `b` share **no** items at all. It can stop at the first match without building a new set.

### Does `<` simply mean fewer items?

```python
a = {1, 2}
b = {3, 4, 5}
print(len(a) < len(b))  # True
print(a < b)            # False
print(b > a)            # False
```

- The first set is smaller, but neither 1 nor 2 belongs to the second. A **subset** has to fit completely inside the other set.
- `b > a` asks whether `b` contains everything in `a` and at least one extra item. This is called a **proper superset**.

| Question | Operator | Method |
| --- | --- | --- |
| Same members? | `a == b` | — |
| Is every member of A in B? | `a <= b` | `a.issubset(b)` |
| Does A contain every member of B? | `a >= b` | `a.issuperset(b)` |
| Do they have nothing in common? | — | `a.isdisjoint(b)` |

### How can an empty set be a subset?

```python
empty = set()
questions = {1, 2, 3}
print(empty <= questions)             # True
print(empty < questions)              # True
print(empty <= empty)                 # True
print(empty < empty)                  # False
print(empty.isdisjoint(questions))    # True
```

- Imagine checking a shopping list against what’s in your bag. If the shopping list is empty, there’s nothing missing. That’s why the first check passes.
- An empty set is a proper subset of a nonempty set. Two empty sets are equal, so neither has anything extra.

## Changing a set or making a copy

### How do I change the original set?

- `a | b` gives you a new set. `a |= b` changes the set that `a` already refers to. The same pattern applies to the other three operations.
- Each example below starts with the same two sets so you can compare the answers.

```python
original = {1, 2, 3}
other = {3, 4}

a = original.copy()
a |= other
print(sorted(a))  # [1, 2, 3, 4]

a = original.copy()
a &= other
print(sorted(a))  # [3]

a = original.copy()
a -= other
print(sorted(a))  # [1, 2]

a = original.copy()
a ^= other
print(sorted(a))  # [1, 2, 4]

print(sorted(original))  # [1, 2, 3]
```

| Short form | Method that changes `a` | What stays in `a`? |
| --- | --- | --- |
| `a \|= b` | `a.update(b)` | Everything from both |
| `a &= b` | `a.intersection_update(b)` | Only shared items |
| `a -= b` | `a.difference_update(b)` | Items in A that are missing from B |
| `a ^= b` | `a.symmetric_difference_update(b)` | Items found in exactly one of the two |

- Each method in this table returns `None`. Call it on its own line. The changed items are in `a`.

### How do I make an independent copy of a set?

```python
original = {"gpt-4", "gemini"}
alias = original
cloned = original.copy()  # set(original) does the same thing

cloned.add("claude")
print(sorted(original))  # ['gemini', 'gpt-4']
print(sorted(cloned))    # ['claude', 'gemini', 'gpt-4']
print(original is alias) # True
```

- `alias = original` gives the same set a second name. Use `original.copy()` or `set(original)` when you want an independent copy.
- The copy has its own membership. Adding or removing an item in one set doesn’t change which items are in the other. The items themselves aren’t copied.

### Can a function change the set I give it?

```python
def add_required(tags):
    tags.add("python")

topics = {"ai"}
add_required(topics)
print(sorted(topics))  # ['ai', 'python']
```

- Inside the function, `tags` refers to the same set as `topics`. If you want a new set instead, return the union.

```python
def with_required(tags):
    return tags | {"python"}

topics = {"ai"}
result = with_required(topics)
print(sorted(result))  # ['ai', 'python']
print(sorted(topics))  # ['ai']
```

### Why did removing items during a loop cause an error?

- When you loop over a set, changing its size during that loop can raise `RuntimeError: Set changed size during iteration`. If you need to remove items from the original set, loop over a copy.

```python
numbers = {1, 2, 3, 4}
for number in numbers.copy():
    if number % 2 == 0:
        numbers.remove(number)

print(sorted(numbers))  # [1, 3]
```

- `numbers.copy()` is the set Python reads. `numbers` is the set you edit. If you want to keep the original, build a new set containing only the odd numbers.

```python
numbers = {1, 2, 3, 4}
odd = {n for n in numbers if n % 2 != 0}
print(sorted(odd))      # [1, 3]
print(sorted(numbers))  # [1, 2, 3, 4]
```

## Cleaning text and finding duplicates

### Why did Python keep three copies of the same tag?

```python
tags = {"Python", "python", " python "}
print(len(tags))  # 3
```

- The first two differ by a capital letter. The third has spaces at both ends. Python compares the actual characters.
- If your app treats these as one tag, clean each piece of text before adding it.

```python
raw_tags = ["  Python ", "AI", "python", "  ", "RAG", "ai "]
clean_tags = set()

for tag in raw_tags:
    cleaned = tag.strip().lower()
    if cleaned:
        clean_tags.add(cleaned)

print(sorted(clean_tags))  # ['ai', 'python', 'rag']
```

- `strip()` removes spaces at the ends. `lower()` changes uppercase letters to lowercase. `if cleaned:` skips text that became empty. Adding `"python"` again leaves the set unchanged.
- Only change the case if your data allows it. Two IDs that differ by a capital letter might identify different records.

### How do I build a set with a set comprehension?

```python
raw_tags = ["  Python ", "AI", "python", "  ", "RAG", "ai "]
clean_tags = {tag.strip().lower() for tag in raw_tags if tag.strip()}

print(sorted(clean_tags))  # ['ai', 'python', 'rag']
```

- A **set comprehension** looks like a list comprehension with curly braces `{}` instead of square brackets `[]`.
- Here it strips spaces, converts to lowercase, skips blank entries, and removes duplicates in one step.
- Read `for tag in raw_tags` first. The final `if` decides which values to keep. The expression on the left decides what goes into the set. The loop above is easier to follow if you want to inspect each step.

### How do I remove duplicates from a list — with or without keeping order?

```python
visitors = ["Ana", "Ravi", "Ana", "Meena", "Ravi", "Ana"]

# Order does NOT matter
unique_any_order = list(set(visitors))
print(len(unique_any_order))       # 3

# Keep first-seen order
unique_ordered = list(dict.fromkeys(visitors))
print(unique_ordered)              # ['Ana', 'Ravi', 'Meena']
```

- `list(set(visitors))` removes duplicates quickly, but **doesn’t guarantee the original order**.
- When order matters, use `list(dict.fromkeys(visitors))` (or track a `seen` set while appending to a new list, shown below).
- `dict.fromkeys(visitors)` makes each name a dictionary key. A repeated name keeps its first position. `list(...)` then collects the keys in that order.

### Which numbers appeared more than once?

- There are three separate questions here. Which numbers appeared at all? Which appeared repeatedly? Which appeared exactly once?

```python
numbers = [10, 20, 10, 30, 20, 40]
seen = set()
repeated = set()

for number in numbers:
    if number in seen:
        repeated.add(number)
    else:
        seen.add(number)

print(sorted(seen))             # [10, 20, 30, 40]
print(sorted(repeated))         # [10, 20]
print(sorted(seen - repeated))  # [30, 40]
```

| Number just read | Seen so far | Repeated so far |
| --- | --- | --- |
| 10 | `{10}` | `set()` |
| 20 | `{10, 20}` | `set()` |
| 10 | `{10, 20}` | `{10}` |
| 30 | `{10, 20, 30}` | `{10}` |
| 20 | `{10, 20, 30}` | `{10, 20}` |
| 40 | `{10, 20, 30, 40}` | `{10, 20}` |

- The second 10 is already in `seen`. That’s the first time we add it to `repeated`. A third 10 wouldn’t change either set.
- `seen - repeated` keeps only the values that never appeared a second time.
- If you only need to know whether any duplicate exists, compare lengths.

```python
numbers = [10, 10, 10, 20]
print(len(numbers) != len(set(numbers)))  # True
print(len(numbers) - len(set(numbers)))   # 2
print(numbers.count(10))                  # 3
```

- There are two extra occurrences, but only one value repeats. A set alone can’t tell you whether 10 appeared twice or a thousand times. Keep the original list or store a count for each value in a dictionary.

**Try it** — For `[2, 2, 2, 3, 4, 4]`, which values are distinct, which repeat and which occur exactly once?

<details>
<summary>Check your answer</summary>

The distinct values are `{2, 3, 4}`. The repeated values are `{2, 4}`. Only `3` occurs once.

</details>

## Frozen sets

### How do I put a set inside another set or use it as a dictionary key?

```python
pair_a = frozenset({"python", "ai"})
pair_b = frozenset({"ai", "python"})

print(pair_a == pair_b)  # True

topic_groups = {
    frozenset({"python", "ai"}): "Core Track",
    frozenset({"sql", "rag"}): "Data Track"
}
print(topic_groups[frozenset({"ai", "python"})])  # Core Track
```

- A **frozenset** is an immutable set. Once created, you cannot call `add()`, `remove()`, or `clear()` on it.
- Because it cannot change, a `frozenset` is **hashable** — you can store it inside another set or use it as a dictionary key where item order shouldn’t matter (unlike a tuple, where `("python", "ai") != ("ai", "python")`).
- All read-only set operations (`in`, `len()`, `|`, `&`, `-`, `^`, `<=`, `isdisjoint()`) work on frozensets.

```python
groups = {
    frozenset({"python", "ai"}),
    frozenset({"ai", "python"}),
    frozenset({"sql"})
}
print(len(groups))  # 2
```

- The first two groups contain the same topics. Their order doesn’t matter, so only two distinct groups remain. Use a tuple instead if the first and second positions have different meanings.

## Choosing the right collection

### When should I choose a set instead of a list or a tuple?

| Feature | List (`[]`) | Tuple (`()`) | Set (`set()` / `{...}`) |
| --- | --- | --- | --- |
| Keeps order? | Yes | Yes | No |
| Allows duplicates? | Yes | Yes | No |
| Can add or remove items? | Yes | No | Yes (`frozenset` is no) |
| Indexing (`x[0]`)? | Yes | Yes | No |
| Membership (`x in c`) | O(n) worst case | O(n) worst case | Fast (`O(1)` average) |
| Usable as dict key? | No | Yes (if items are hashable) | No (`frozenset` is yes) |

- Choose a **list** when order matters and items can repeat or change (chat history, batches, ranked results).
- Choose a **tuple** for a fixed record whose positions have specific meanings (`(lat, lng)`, `(doc_id, page)`).
- Choose a **set** when you need unique items, fast membership checks (`in`), or comparisons between two groups (shared tags, missing IDs, permissions).

### Why does a set help when I keep checking the same IDs?

- Searching a list can mean checking every item. A set uses the item’s hash to narrow down where to look. Different values can have matching hashes, so one check isn’t guaranteed to be enough.
- Converting a list to a set takes time and memory. For repeated lookups, build the set once before the loop.

```python
seen = {"doc_1", "doc_3"}
incoming = ["doc_1", "doc_2", "doc_2", "doc_4"]
pending = []

for doc_id in incoming:
    if doc_id not in seen:
        pending.append(doc_id)
        seen.add(doc_id)

print(pending)  # ['doc_2', 'doc_4']
```

- Here we mark an ID as seen as soon as it joins the pending list. In an actual job, keep the IDs you’ve queued separate from those you’ve successfully processed.

### How much work do common operations take?

- In this table, `n` is the size of `a` and `m` is the size of `b`. These are typical estimates for CPython sets when hashing and comparing an item are quick.

| Operation | Typical work | How to read it |
| --- | --- | --- |
| `len(a)` | O(1) | Python already knows the size. |
| `x in a`, `a.add(x)`, `a.discard(x)` | O(1) on average | Usually a small amount of work, even for a large set. |
| `a.copy()` | O(n) | Copy the members of A. |
| `a - b` | O(n) on average | Build the result from A, excluding matches in B. |
| `a & b` | O(min(n, m)) on average | Check members of the smaller set against the larger one. |
| `a \| b`, `a ^ b` | O(n + m) on average | Process members across both sets. |

- `O(n)` means that doubling the input can roughly double the work. These estimates don’t include sorting the result for display.

## Using sets in AI applications

### Which textbooks still need processing?

```python
books = {"Polity.pdf", "History.pdf", "Science.pdf", "Economy.pdf"}
finished = {"History.pdf", "Polity.pdf"}

print(sorted(books - finished))  # ['Economy.pdf', 'Science.pdf']
```

- Start with all the books and remove the completed ones. Save a book in `finished` only after its processing succeeds. If the contents can change under the same filename, track the version too.

### Can the same question appear in both training and testing?

```python
training_ids = {"q1", "q2", "q3", "q4"}
test_ids = {"q4", "q5", "q6"}

print(sorted(training_ids & test_ids))      # ['q4']
print(training_ids.isdisjoint(test_ids))    # False
```

- Question 4 appears in both groups. When a test is meant to measure performance on unseen questions, this overlap can make the score misleading. Information from the test has reached training. This is one form of **data leakage**.
- A clean ID check can still miss the same question stored under a different ID. What if we compare the text itself?

```python
questions = [
    "Who was the first President of India?",
    "Name India's first President.",
    "Who was the first President of India?"
]
print(len(set(questions)))  # 2
```

- The first and third strings match exactly. The second asks for the same fact in different words. A set can detect matching text. Finding a match in meaning needs a separate review or similarity check.

### What did two search methods find?

- A keyword search looks for matching words. A semantic search looks for related meaning. Suppose we want to compare their document IDs.

```python
keyword = {"doc1", "doc2", "doc3"}
semantic = {"doc2", "doc3", "doc4"}

print(sorted(keyword | semantic))  # ['doc1', 'doc2', 'doc3', 'doc4']
print(sorted(keyword & semantic))  # ['doc2', 'doc3']
print(sorted(keyword - semantic))  # ['doc1']
print(sorted(semantic - keyword))  # ['doc4']
```

- The union tells you which documents appeared. It can’t tell you which result should come first. `sorted()` here orders the IDs alphabetically, without considering relevance.

### How do I track seen document IDs while keeping retrieval order?

- Imagine a search lists the most useful document first. You want each ID once, in the order it first appeared. Use a set to remember what you’ve seen and a list to keep the results in order.

```python
retrieved_ids = ["doc_12", "doc_05", "doc_12", "doc_19", "doc_05", "doc_08"]

seen = set()
deduped = []

for doc_id in retrieved_ids:
    if doc_id not in seen:
        seen.add(doc_id)
        deduped.append(doc_id)

print(deduped)  # ['doc_12', 'doc_05', 'doc_19', 'doc_08']
```

- `seen` gives fast duplicate checks on average, while `deduped` keeps the order of the first appearances.
- If you need different passages from the same document, use a pair such as `(doc_id, chunk_index)` in `seen`. Checking only the document ID would discard other passages from that document.

### Does the user have permission for every requested tool?

```python
allowed = {"read_docs", "search_web"}
blocked = {"delete_files"}
requested = {"read_docs", "send_email"}

print(blocked.isdisjoint(requested))  # True
print(requested <= allowed)           # False
print(sorted(requested - allowed))    # ['send_email']

can_run = requested <= allowed and blocked.isdisjoint(requested)
print(can_run)  # False
```

- The first check passes because `"send_email"` isn’t on the blocked list. Nobody granted permission to send email either. The subset check catches that missing permission.
- This example checks tool names. In a real app the service running each tool must also check the user’s permission for the specific action and resource before execution.

### How much vocabulary do two passages share?

- Take the words found in both texts and divide their count by the number of different words across the two texts. This is called **Jaccard similarity**.

| Group | Words in this example |
| --- | --- |
| Shared words | python, sets, remove, duplicates |
| Only in the question | fast |
| Only in the passage | automatically |

```python
def jaccard_similarity(text_a, text_b):
    words_a = set(text_a.lower().split())
    words_b = set(text_b.lower().split())
    union = words_a | words_b
    if not union:
        return 0.0
    return len(words_a & words_b) / len(union)

question = "python sets remove duplicates fast"
passage = "python sets automatically remove duplicates"

print(f"{jaccard_similarity(question, passage):.2f}")  # 0.67
print(f"{jaccard_similarity('', ''):.2f}")            # 0.00
```

- Four shared words divided by six distinct words gives about 0.67. For a nonempty union, 0 means no words match and 1 means the word sets are identical.
- When both texts are empty, the formula would divide zero by zero. We chose 0.0 here because there are no words to compare. Other applications may choose a different rule.
- `lower().split()` handles differences in capital letters and spaces. Punctuation remains attached, so `"sets"` and `"sets?"` count as different words. Repetition and word order disappear. This score alone can’t establish that two answers mean the same thing.

### How do I send a set in JSON or write type hints for sets?

```python
import json

tags: set[str] = {"python", "rag", "ai"}
fixed_roles: frozenset[str] = frozenset({"system", "user", "assistant"})

try:
    json.dumps(tags)
except TypeError:
    print("Sets cannot be converted to JSON directly.")

payload = json.dumps(sorted(tags))
print(payload)
print(len(fixed_roles))
```

**Output**

```text
Sets cannot be converted to JSON directly.
["ai", "python", "rag"]
3
```

- JSON has arrays, not sets, so `json.dumps(tags)` raises `TypeError`. Convert the set with `sorted(tags)` (for predictable order) or `list(tags)` before serializing.
- In Python 3.9 and later, `set[str]` describes a set of strings and `frozenset[str]` describes an immutable set of strings.
- `json.loads(payload)` reads the array back as a Python list. Use `set(json.loads(payload))` if you need a set again. Type hints describe the intended item types for readers and tools. They don’t convert or check the items automatically.

## Putting it together

### Did our search find the right pages?

- Suppose you’re checking a textbook search for one question. You’ve reviewed the pages and decided that A, B, C, D and E are relevant. The search returns A, B, B, C and X.
- We want to count distinct pages. The second B shouldn’t earn another point.

```python
expected = {"A", "B", "C", "D", "E"}
retrieved = set(["A", "B", "B", "C", "X"])

print(sorted(expected & retrieved))  # ['A', 'B', 'C']
print(sorted(expected - retrieved))  # ['D', 'E']
print(sorted(retrieved - expected))  # ['X']
```

| Question | Pages | Count |
| --- | --- | --- |
| Which relevant pages were found? | A, B, C | 3 |
| Which relevant pages were missed? | D, E | 2 |
| Which result was outside our reference list? | X | 1 |

### Why are precision and recall different?

- **Precision** asks “Of the pages we returned, how many were relevant?” We returned four distinct pages. Three match. That’s `3 / 4 = 75%`.
- **Recall** asks “Of all the relevant pages, how many did we find?” We expected five. Three match. That’s `3 / 5 = 60%`.
- The same three matches appear in both calculations. What changes is the number you divide by.
- **F1** combines the two scores. A convenient way to calculate it here is twice the matches divided by the sum of the two set sizes. That’s `6 / (4 + 5)`, or about 66.67%.

### How do I repeat this check for another question?

```python
def audit_retrieval(expected, retrieved):
    expected = set(expected)
    retrieved = set(retrieved)

    matched = expected & retrieved
    missed = expected - retrieved
    extra = retrieved - expected

    hits = len(matched)
    total = len(expected) + len(retrieved)
    precision = hits / len(retrieved) if retrieved else 0.0
    recall = hits / len(expected) if expected else 0.0
    f1 = 2 * hits / total if total else 0.0

    return {
        "matched": sorted(matched),
        "missed": sorted(missed),
        "extra": sorted(extra),
        "precision": precision,
        "recall": recall,
        "f1": f1,
    }

expected_pages = ["A", "B", "C", "D", "E"]
retrieved_pages = ["A", "B", "B", "C", "X"]
report = audit_retrieval(expected_pages, retrieved_pages)

print("Matched:", report["matched"])
print("Missed:", report["missed"])
print("Extra:", report["extra"])
print(f"Precision: {report['precision']:.2%}")
print(f"Recall: {report['recall']:.2%}")
print(f"F1: {report['f1']:.2%}")
```

**Output**

```text
Matched: ['A', 'B', 'C']
Missed: ['D', 'E']
Extra: ['X']
Precision: 75.00%
Recall: 60.00%
F1: 66.67%
```

- Each `if ... else` avoids division by zero. For this report we display 0 when the denominator is zero. If nobody has reviewed a question yet, flag it as unreviewed before calculating scores.
- We’re assuming the reference list contains all relevant pages. If it’s incomplete, X deserves review before you call it irrelevant.
- These scores ignore order. They tell you which pages the search found, but don’t show whether the best result was first or whether an AI answer used the pages correctly.

**Try it** — Keep the same expected pages. Change `retrieved_pages` to `["A", "B", "C"]`. What happens to precision and recall?

<details>
<summary>Check your answer</summary>

All three returned pages are relevant, so precision rises to 100%. We still found only three of the five expected pages, so recall stays at 60%. F1 becomes 75%.

</details>

**Try it** — What happens if the search returns all five relevant pages plus five unrelated pages?

<details>
<summary>Check your answer</summary>

Recall reaches 100% because we found every expected page. Precision falls to 50% because only five of the ten distinct results were relevant. F1 is about 66.67%.

</details>
