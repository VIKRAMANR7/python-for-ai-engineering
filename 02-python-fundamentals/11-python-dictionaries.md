# Python dictionaries

- Suppose a café sells tea for ₹20 and coffee for ₹35. You want to ask “How much is coffee?” without remembering where coffee appears in a list.
- A **dictionary** lets you look up one value using another. Here the drink is the **key** and its price is the **value**.

```python
prices = {"tea": 20, "coffee": 35}
print(prices["coffee"])  # 35
print(len(prices))       # 2
```

| Key | Value | How to look it up |
| --- | --- | --- |
| `"tea"` | `20` | `prices["tea"]` |
| `"coffee"` | `35` | `prices["coffee"]` |

- The braces `{}` hold the dictionary. A colon joins each key to its value. A comma separates one pair from the next. `len()` counts pairs.
- The comments after `#` show the results of short examples.

## Creating dictionaries

### Why doesn’t `prices[0]` give me the first price?

```python
amounts = [20, 35]
prices = {"tea": 20, "coffee": 35}
rooms = {0: "Lobby", 1: "Reception"}

print(amounts[0])         # 20
print(prices["tea"])      # 20
print(rooms[0])           # Lobby
```

- In a list, `0` means the first position. In a dictionary, `0` means “find the key 0.” The dictionary `prices` has no such key, so `prices[0]` raises `KeyError`.
- `rooms[0]` works because we actually used 0 as a key.

### How do I create a dictionary?

- Start with braces when you know the keys. Start empty when you’ll collect entries later. The last two examples build a dictionary from named settings or from two matching lists.

```python
# 1. Curly braces (most common)
student = {"name": "Ana", "age": 22, "passed": True}

# 2. Empty dictionary
empty_a = {}
empty_b = dict()

# 3. Keyword arguments (keys must be valid Python variable names)
config = dict(model="Model B", temperature=0.2, max_tokens=500)

# 4. Pairing two lists with zip()
names = ["Ana", "Ravi", "Meena"]
grades = ["A", "B", "A+"]
grade_book = dict(zip(names, grades))

print(student)     # {'name': 'Ana', 'age': 22, 'passed': True}
print(empty_a)     # {}
print(empty_b)     # {}
print(config)      # {'model': 'Model B', 'temperature': 0.2, 'max_tokens': 500}
print(grade_book)  # {'Ana': 'A', 'Ravi': 'B', 'Meena': 'A+'}
```

- Notice that `{}` always creates an empty **dictionary**, never an empty set (use `set()` for an empty set).
- `dict(zip(keys, values))` stops at the shorter list if the two lists have different lengths.

### How do I turn pairs into a dictionary?

```python
pairs = [("tea", 20), ("coffee", 35)]
prices = dict(pairs)
print(prices)  # {'tea': 20, 'coffee': 35}
```

- The first item in each pair becomes the key. The second becomes its value. `zip()` creates pairs like these as you read from two lists. If both lists must match, check their lengths or use `dict(zip(names, grades, strict=True))` on Python 3.10 or later.

### What happens if I repeat a key?

```python
settings = {
    "model": "Model C",
    "temperature": 0.7,
    "temperature": 0.2,
}

print(settings)       # {'model': 'Model C', 'temperature': 0.2}
print(len(settings))  # 2
```

- Every key in a dictionary must be unique. If you write the same key twice, Python does not raise an error — the **last value silently overwrites** the earlier one.

### Do capital letters and spaces matter?

```python
user = {"name": "Ana", "Name": "Sam", "name ": "Lee"}
print(len(user))       # 3
print(user["name "])   # Lee
```

- All three keys are distinct. The last one ends in a space. Use `repr(key)` to spot a space you can’t easily see. Before cleaning keys, decide what to do if two spellings become the same key.

### What can be a key, and what can be a value?

- A **value** can be anything: a number, string, boolean, `None`, list, tuple, set, or another dictionary.
- A **key** must be **hashable** so Python can find it again. This means its lookup number, called a **hash**, stays stable and equal keys have equal hashes. Strings, integers, floats, booleans, and tuples containing only hashable items work as keys. Lists, dictionaries, and regular sets cannot be keys.

```python
valid_keys = {
    "name": "Model A",
    101: "room number",
    ("Setup.pdf", 42): "Account settings",
}
print(valid_keys[("Setup.pdf", 42)])

try:
    bad = {["a", "b"]: 1}
except TypeError:
    print("Lists cannot be dictionary keys.")
```

**Output**

```text
Account settings
Lists cannot be dictionary keys.
```

- Watch out for `1`, `1.0`, and `True` (and `0`, `0.0`, `False`) used as keys in the same dictionary. Because `1 == True == 1.0` in Python and they share the same hash, Python treats them as the **same key**:

```python
tricky = {1: "integer one", True: "boolean true"}
print(tricky)       # {1: 'boolean true'}
print(len(tricky))  # 1
```

- The key stays `1`, while its value gets overwritten with `"boolean true"`. Avoid mixing booleans and numbers as keys in the same dictionary.

## Reading values safely

### Why does `response["content"]` crash when a key is missing?

```python
response = {"tokens": 120}

try:
    print(response["content"])
except KeyError:
    print("No 'content' key found in the response.")
```

**Output**

```text
No 'content' key found in the response.
```

- Square brackets `d[key]` assume the key is definitely there. If it is missing, Python raises `KeyError`.
- Use `d[key]` when a missing key is a genuine bug you want to catch. When a key might be optional (like fields in an API response), use `.get()` instead.

### How does `.get()` prevent `KeyError`?

```python
response = {"tokens": 120}

print(response.get("tokens"))                   # 120
print(response.get("content"))                  # None
print(response.get("content", "no content"))    # no content
print(response.get("tokens", 0))                # 120
```

- `d.get(key)` returns `None` if the key is missing.
- `d.get(key, default)` returns your chosen fallback value if the key is missing, without adding the key to the dictionary.

### What if the key exists, but its value is `None` or `0`?

- This is one of the most common real-world bugs with `.get()`. The default value is used **only when the key is absent**, not when the key is present with value `None`.

```python
config = {"temperature": 0.0, "max_tokens": None}

print(config.get("temperature", 0.7))  # 0.0
print(config.get("max_tokens", 500))   # None

# Careful: using 'or' breaks valid zero values!
print(config.get("temperature") or 0.7)  # 0.7

# Safe way to replace only None:
max_tokens = config.get("max_tokens")
if max_tokens is None:
    max_tokens = 500
print(max_tokens)  # 500
```

- `config.get("temperature") or 0.7` treats `0.0` as false and silently replaces your deliberate `0.0` setting with `0.7`. Check `if value is None:` whenever `0`, `0.0`, `""`, or `False` is a valid setting.

**Try it** — If `reply = {"text": "", "tokens": 0}`, what do `reply.get("text", "empty")` and `reply.get("tokens", 100)` return?

<details>
<summary>Check your answer</summary>

`reply.get("text", "empty")` returns `""` and `reply.get("tokens", 100)` returns `0`. Both keys already exist in `reply`, so the fallback defaults are ignored.

</details>

### Is a dictionary with a zero score empty?

```python
print(bool({}))               # False
print(bool({"score": 0}))     # True
print(bool({"reply": None}))  # True
```

- `if data:` checks whether there’s at least one pair. It tells you nothing about the contents of that pair.

### How do I check if a key or value is in a dictionary?

```python
response = {"role": "assistant", "tokens": 45}

print("role" in response)                # True
print("assistant" in response)           # False
print("assistant" in response.values())  # True
print("error" not in response)           # True
```

- `x in d` checks **keys only**, not values. Checking a key is fast (`O(1)` on average) because Python uses the key’s hash.
- Checking `x in d.values()` scans through the values one by one (`O(n)`), just like searching a list.

### How do I check that a particular key has a particular value?

```python
order = {"tea": 2, "coffee": 1}
print("tea" in order)              # True
print(1 in order.values())         # True
print(("tea", 1) in order.items()) # False
print(("tea", 2) in order.items()) # True
```

- Tea is present and the number 1 is present, but 1 belongs to coffee. Checking the pair keeps those two facts connected.

## Adding and removing entries

### How do I add or change a key?

```python
model_info = {"name": "Model A", "max_tokens": 4096}

# Add a new key
model_info["cost_per_call"] = 0.012

# Update an existing key
model_info["max_tokens"] = 8192

print(model_info)  # {'name': 'Model A', 'max_tokens': 8192, 'cost_per_call': 0.012}
```

- Assignment `d[key] = value` does both jobs. It creates the pair if the key is new, and replaces the value if the key already exists.
- A dictionary is **mutable**. You can change the entries in the same dictionary. To rename a key, first check that the new name is free.

```python
user = {"name": "Ana"}
if "name" in user and "display_name" not in user:
    user["display_name"] = user.pop("name")
print(user)  # {'display_name': 'Ana'}
```

### How do I remove an item — `pop()`, `del`, `popitem()`, or `clear()`?

```python
model_info = {
    "name": "Model A",
    "provider": "Provider A",
    "is_available": True,
    "beta": False,
}

# pop() removes a key and returns its value
removed = model_info.pop("is_available")
print(removed)  # True

# pop() with a default never crashes if the key is missing
missing = model_info.pop("deprecated", None)
print(missing)  # None

# del removes a key without returning it
del model_info["beta"]

# popitem() removes and returns the last inserted (key, value) pair
last_pair = model_info.popitem()
print(last_pair)   # ('provider', 'Provider A')
print(model_info)  # {'name': 'Model A'}

model_info.clear()
print(model_info)  # {}
```

| Operation | What it does | If key is missing / dict is empty |
| --- | --- | --- |
| `d.pop(k)` | Removes `k` and returns its value | Raises `KeyError` |
| `d.pop(k, default)` | Removes `k` and returns its value | Returns `default` (no error) |
| `del d[k]` | Removes `k` (returns nothing) | Raises `KeyError` |
| `d.popitem()` | Removes and returns the last `(key, value)` pair | Raises `KeyError` |
| `d.clear()` | Removes all items in place | Never raises an error |

- Prefer `d.pop(key, None)` when removing an optional key that might not be present.
- If `None` is a valid stored value, `pop(key, None)` alone can’t tell you whether the key existed. Check `key in data` first if that difference matters.

## Looping through a dictionary

### How do I loop over keys, values, or both?

```python
scores = {"Model C": 0.92, "Model A": 0.95, "Model B": 0.89}

# Default loop gives keys
for model in scores:
    print(model)

# .values() gives values only
for score in scores.values():
    print(score)

# .items() gives (key, value) pairs
for model, score in scores.items():
    print(f"{model}: {score:.2f}")
```

**Output**

```text
Model C
Model A
Model B
0.92
0.95
0.89
Model C: 0.92
Model A: 0.95
Model B: 0.89
```

- `.keys()`, `.values()`, and `.items()` return **live views**, not frozen snapshots. If you add a key to the dictionary, an existing view sees it right away:

```python
scores = {"Model C": 0.92}
keys_view = scores.keys()
saved_keys = list(keys_view)
scores["Model B"] = 0.89
print(list(keys_view))  # ['Model C', 'Model B']
print(saved_keys)       # ['Model C']
```

- The view follows later changes. The saved list keeps the keys you saw when you made it.
- Dictionary keys also support set-like operations directly, which is handy for comparing fields between two dicts:

```python
expected = {"role": "user", "content": "Hi", "model": "Model B"}
received = {"role": "user", "content": "Hi"}

missing_keys = expected.keys() - received.keys()
print(missing_keys)  # {'model'}
```

### What happens if I pass a dictionary to `list()`?

```python
user = {"name": "Ana", "age": 25}
print(list(user))          # ['name', 'age']
print(list(user.values())) # ['Ana', 25]
print(list(user.items()))  # [('name', 'Ana'), ('age', 25)]
print(tuple(user))         # ('name', 'age')
print(sorted(set(user)))   # ['age', 'name']
```

- A dictionary supplies its keys when you loop over it. `list()` and `tuple()` keep their order. A set doesn’t guarantee that order. Here `sorted()` puts the keys in alphabetical order for display.

### Do dictionaries remember order, and does order affect `==`?

```python
a = {"first": 1, "second": 2}
b = {"second": 2, "first": 1}

print(list(a.keys()))  # ['first', 'second']
print(a == b)          # True
print(a is b)          # False
```

- Dictionaries preserve insertion order when you loop over or print them. Updating an existing key keeps its original position. Deleting a key and adding it back moves it to the end.
- `==` checks whether both dictionaries have the exact same key–value pairs, **regardless of order**.

```python
prices = {"tea": 20, "coffee": 35}
prices["tea"] = 25
print(list(prices))  # ['tea', 'coffee']
price = prices.pop("tea")
prices["tea"] = price
print(list(prices))  # ['coffee', 'tea']
```

### Can I update prices while looping?

```python
prices = {"tea": 20, "coffee": 35}
for drink in prices:
    prices[drink] += 5
print(prices)  # {'tea': 25, 'coffee': 40}
```

- Each drink remains in the dictionary. Only its price changes. Removing a drink changes the keys the loop is reading.

### Why did deleting keys during a loop cause an error?

- Adding or deleting keys while looping directly over a dictionary can raise `RuntimeError` or cause you to miss entries.
- To delete keys safely, loop over `list(d.keys())` (a snapshot copy) or build a new dictionary with a comprehension.

```python
scores = {"Ana": 85, "Ravi": 42, "Meena": 91, "Kiran": 38}

# Option 1: edit in place by iterating over a list of keys
for name in list(scores.keys()):
    if scores[name] < 50:
        del scores[name]

print(scores)  # {'Ana': 85, 'Meena': 91}

# Option 2: build a new filtered dictionary (leaves original untouched)
original = {"Ana": 85, "Ravi": 42, "Meena": 91, "Kiran": 38}
passing = {name: score for name, score in original.items() if score >= 50}
print(passing)  # {'Ana': 85, 'Meena': 91}
```

## Building a new dictionary

### How do I turn a loop into a dictionary comprehension?

```python
numbers = [1, 2, 3, 4]
squares = {}
for n in numbers:
    squares[n] = n ** 2

print(squares)  # {1: 1, 2: 4, 3: 9, 4: 16}
```

- When `n` is 3, the assignment becomes `squares[3] = 9`. We use the number as the key and its square as the value.
- A **dictionary comprehension** writes that same loop in one expression.

```python
numbers = [1, 2, 3, 4]
squares = {n: n ** 2 for n in numbers}
print(squares)  # {1: 1, 2: 4, 3: 9, 4: 16}
```

- Read `for n in numbers` first. Then look at the colon. The left side is the key and the right side is its value.

| Expression | What you get |
| --- | --- |
| `[n ** 2 for n in numbers]` | A list of squares |
| `{n ** 2 for n in numbers}` | A set of distinct squares |
| `{n: n ** 2 for n in numbers}` | A dictionary matching each number to its square |
| `(n ** 2 for n in numbers)` | A generator that supplies one square at a time |
| `tuple(n ** 2 for n in numbers)` | A tuple of squares |

### How do I build, transform, or filter a dictionary in one line?

- A **dictionary comprehension** builds a new dictionary from an iterable using `{key_expr: value_expr for item in iterable}`.

```python
# 1. Pair two lists into a dictionary
models = ["Model C", "Model A", "Model B"]
scores = [0.92, 0.95, 0.88]
model_scores = {name: score for name, score in zip(models, scores)}
print(model_scores)  # {'Model C': 0.92, 'Model A': 0.95, 'Model B': 0.88}

# 2. Transform values (USD to INR using a fictional rate)
prices_usd = {"apple": 1.20, "banana": 0.50, "cherry": 3.00}
prices_inr = {fruit: round(price * 83, 2) for fruit, price in prices_usd.items()}
print(prices_inr)  # {'apple': 99.6, 'banana': 41.5, 'cherry': 249.0}

# 3. Filter items (keep only passing scores)
all_scores = {"Ana": 85, "Ravi": 42, "Meena": 91, "Kiran": 55}
passing = {name: score for name, score in all_scores.items() if score >= 80}
print(passing)  # {'Ana': 85, 'Meena': 91}

# 4. Transform keys and values together (Celsius to Fahrenheit)
celsius = [0, 20, 37, 100]
c_to_f = {c: (c * 9 / 5) + 32 for c in celsius}
print(c_to_f)  # {0: 32.0, 20: 68.0, 37: 98.6, 100: 212.0}
```

- You can also swap keys and values (`{v: k for k, v in d.items()}`), as long as the values are hashable and unique. If two keys share the same value, the later key overwrites the earlier one:

```python
codes = {"IN": "India", "US": "United States"}
by_country = {country: code for code, country in codes.items()}
print(by_country)  # {'India': 'IN', 'United States': 'US'}
```

**Try it** — Given `scores = {"A": 0.84, "B": 0.93, "C": 0.91}`, write a dictionary comprehension that keeps only models with a score of `0.90` or higher.

<details>
<summary>Check your answer</summary>

`{model: score for model, score in scores.items() if score >= 0.90}` produces `{'B': 0.93, 'C': 0.91}`.

</details>

### What does `dict.fromkeys()` do — and when is it dangerous?

- `dict.fromkeys(keys, default)` builds a dictionary where every key starts with the same value.

```python
models = ["Model C", "Model A", "Model B"]
call_counts = dict.fromkeys(models, 0)
print(call_counts)  # {'Model C': 0, 'Model A': 0, 'Model B': 0}
```

- This works safely for immutable defaults like `0`, `""`, or `None`. If each key needs its own collection, avoid using `[]` or `{}` as the default, because every key will share the **same object**:

```python
# Dangerous: all keys share one list
bad_logs = dict.fromkeys(["Model C", "Model B"], [])
bad_logs["Model C"].append("ok")
print(bad_logs)  # {'Model C': ['ok'], 'Model B': ['ok']}

# Safe: create a fresh list for each key
good_logs = {name: [] for name in ["Model C", "Model B"]}
good_logs["Model C"].append("ok")
print(good_logs)  # {'Model C': ['ok'], 'Model B': []}
```

## Sorting and finding results

### How do I sort a dictionary by key or by value?

- A dictionary has no `.sort()` method. Use `sorted()` on `.items()` and wrap the result in `dict()` if you want a new sorted dictionary.

```python
scores = {"Model B": 0.89, "Model C": 0.92, "Model A": 0.95}

# Sort alphabetically by key
by_key = dict(sorted(scores.items()))
print(by_key)  # {'Model A': 0.95, 'Model B': 0.89, 'Model C': 0.92}

# Sort by value (highest score first)
by_score = dict(sorted(scores.items(), key=lambda pair: pair[1], reverse=True))
print(by_score)  # {'Model A': 0.95, 'Model C': 0.92, 'Model B': 0.89}

# Find the single best key without sorting everything
best_model = max(scores, key=scores.get)
print(best_model, scores[best_model])  # Model A 0.95
```

- In `key=lambda pair: pair[1]`, each `pair` is a `(key, value)` tuple such as `("Model B", 0.89)`, so `pair[1]` tells `sorted()` to compare the scores.
- `max(scores, key=scores.get)` compares each key by its value and returns the winning key directly.

### What if two people share the highest score?

```python
scores = {"Ana": 95, "Sam": 85, "Lee": 95}
if scores:
    highest = max(scores.values())
    lowest = min(scores.values())
    winners = [name for name, score in scores.items() if score == highest]
    print(winners)
    print("Lowest:", lowest)
else:
    print("No scores yet")
```

**Output**

```text
['Ana', 'Lee']
Lowest: 85
```

- `max(scores, key=scores.get)` returns just the first winner, Ana. The list above keeps every matching name. Change `highest` to `lowest` in the condition to collect everyone tied for the lowest score.
- `max(scores)` by itself compares the keys. Guard against an empty dictionary because `max()` and `min()` need at least one item unless you supply a default.

## Merging and copying dictionaries

### How do I merge two dictionaries?

- Suppose you have default settings and want to apply a user’s custom overrides.

```python
defaults = {"model": "Model B", "temperature": 0.7, "max_tokens": 500}
overrides = {"temperature": 0.2, "stream": True}

# Option 1: | operator creates a NEW dictionary (Python 3.9+)
merged = defaults | overrides
print(merged)    # {'model': 'Model B', 'temperature': 0.2, 'max_tokens': 500, 'stream': True}
print(defaults)  # {'model': 'Model B', 'temperature': 0.7, 'max_tokens': 500}

# Option 2: unpacking with ** also creates a NEW dictionary
merged_alt = {**defaults, **overrides}
print(merged_alt == merged)  # True

# Option 3: update() or |= modifies the left dictionary IN PLACE
settings = defaults.copy()
settings.update(overrides)
print(settings)  # {'model': 'Model B', 'temperature': 0.2, 'max_tokens': 500, 'stream': True}
```

- When both dictionaries have the same key (`"temperature"`), the **right-hand dictionary wins**.
- Like list’s `.append()`, `d.update(other)` modifies `d` in place and returns `None`. Do not write `settings = settings.update(overrides)`.

```python
settings = {"theme": "light", "volume": 5}
settings |= {"volume": 0}
print(settings)  # {'theme': 'light', 'volume': 0}
```

| Expression | What happens to `a`? |
| --- | --- |
| `merged = a \| b` | Stays unchanged. Python 3.9 or later. |
| `merged = {**a, **b}` | Stays unchanged. Each `**` brings the pairs into the new dictionary. |
| `a.update(b)` | Changes in place. The method returns `None`. |
| `a \|= b` | Changes in place. Python 3.9 or later. |

### Why did a setting disappear after a merge?

```python
defaults = {"model": "A", "settings": {"temperature": 0.7, "max_tokens": 500}}
custom = {"settings": {"temperature": 0.2}}

merged = defaults | custom
print(merged["settings"])  # {'temperature': 0.2}

merged["settings"] = defaults["settings"] | custom["settings"]
print(merged["settings"])  # {'temperature': 0.2, 'max_tokens': 500}
```

- The first merge sees one repeated key, `"settings"`. Its entire value gets replaced. The second merge goes one level deeper and combines the two settings dictionaries. This version assumes both contain a settings dictionary.

### Why did changing a copy also change the original?

- Assigning `alias = original` does **not** copy the dictionary — both names point to the same object.
- A **shallow copy** uses `.copy()`. It creates a new outer dictionary, but nested lists or inner dictionaries inside it are still shared! Use `copy.deepcopy()` when you need completely independent nested data.

```python
import copy

template = {"model": "Model B", "tags": ["rag", "v1"]}

# 1. Alias — same dictionary
alias = template

# 2. Shallow copy — new outer dict, SHARED inner list
shallow = template.copy()
shallow["model"] = "Model A"      # changes only shallow
shallow["tags"].append("prod")     # changes BOTH shallow and template!

print(template)  # {'model': 'Model B', 'tags': ['rag', 'v1', 'prod']}
print(shallow)   # {'model': 'Model A', 'tags': ['rag', 'v1', 'prod']}

# 3. Deep copy — completely independent
deep = copy.deepcopy(template)
deep["tags"].append("test")
print(template["tags"])  # ['rag', 'v1', 'prod']
print(deep["tags"])      # ['rag', 'v1', 'prod', 'test']
```

## Reading nested data

### How do I update a value inside another dictionary?

```python
profile = {"name": "Ana", "settings": {"theme": "light"}}
profile["settings"]["theme"] = "dark"
profile["settings"]["alerts"] = False
print(profile["settings"])  # {'theme': 'dark', 'alerts': False}
```

- Read the brackets from left to right. `profile["settings"]` gives the inner dictionary. The next pair of brackets selects one setting. If `"settings"` is missing, you must create it before adding entries inside it.

### How do I work with lists of dictionaries and nested dictionaries?

- Most real-world datasets, databases, and JSON APIs combine lists and dictionaries.
- A **list of dictionaries** works like a table: each dictionary is one row with named columns.

```python
students = [
    {"name": "Ana", "age": 21, "score": 92},
    {"name": "Ravi", "age": 22, "score": 85},
    {"name": "Meena", "age": 20, "score": 95},
]

# Read one field from one student
print(students[1]["name"])  # Ravi

# Sort students by score (highest first)
ranked = sorted(students, key=lambda s: s["score"], reverse=True)
for rank, student in enumerate(ranked, start=1):
    print(f"{rank}. {student['name']} — {student['score']}")
```

**Output**

```text
Ravi
1. Meena — 95
2. Ana — 92
3. Ravi — 85
```

- For deeply nested API responses, chain `.get()` with `{}` fallbacks, or use `try / except (KeyError, IndexError, TypeError)` when lists are mixed in:

```python
def get_response_text(api_response):
    try:
        return api_response["content"][0]["text"]
    except (KeyError, IndexError, TypeError):
        return "Could not read response"

good = {"content": [{"text": "Hello!"}], "usage": {"total_tokens": 24}}
empty = {"content": []}
broken = {}

print(get_response_text(good))    # Hello!
print(get_response_text(empty))   # Could not read response
print(get_response_text(broken))  # Could not read response

# Chaining .get() for nested dicts
tokens = good.get("usage", {}).get("total_tokens", 0)
missing_tokens = broken.get("usage", {}).get("total_tokens", 0)
print(tokens, missing_tokens)  # 24 0
```

### How do I read a reply without guessing which brackets to use?

```python
response = {
    "choices": [{"message": {"role": "assistant", "content": "Hello"}}],
    "usage": {"total_tokens": 24}
}
choices = response["choices"]
first = choices[0]
message = first["message"]
print(message["content"])               # Hello
print(response["usage"]["total_tokens"]) # 24
```

| Step | What you have now |
| --- | --- |
| `response["choices"]` | A list |
| `choices[0]` | The first dictionary in the list |
| `first["message"]` | Another dictionary with a role and some text |
| `message["content"]` | The string `"Hello"` |

- Check the structure your API actually sends. A list needs a position. A dictionary needs a key.
- `response.get("usage", {})` gives an empty dictionary only when the key is missing. If the key exists and contains `None`, calling `.get()` on that value raises `AttributeError`.

```python
def read_tokens(response):
    usage = response.get("usage")
    if not isinstance(usage, dict):
        return None
    total = usage.get("total_tokens")
    if type(total) is int and total >= 0:
        return total
    return None

print(read_tokens({"usage": {"total_tokens": 0}}))  # 0
print(read_tokens({"usage": None}))                 # None
print(read_tokens({"usage": "unknown"}))            # None
print(read_tokens({}))                              # None
```

- A reported count of zero is different from an unavailable count. `type(total) is int` also keeps `True` and `False` out of the count.

## Working with functions

### Can a function change the dictionary I give it?

```python
def mark_read(message):
    message["read"] = True

email = {"subject": "Welcome", "read": False}
mark_read(email)
print(email["read"])  # True
```

- The names `message` and `email` refer to the same dictionary during the call. To keep this original message unchanged, pass `email.copy()` and keep the copy under a separate name.

### How do I pass dictionary entries as function arguments with `**`?

```python
def create_prompt(topic, tone="clear", max_words=100):
    return f"Explain {topic} in a {tone} tone (max {max_words} words)."

options = {"topic": "dictionaries", "tone": "beginner-friendly", "max_words": 50}
print(create_prompt(**options))
```

**Output**

```text
Explain dictionaries in a beginner-friendly tone (max 50 words).
```

- `**options` unpacks each `"key": value` pair into a named keyword argument (`topic="dictionaries", tone="beginner-friendly", max_words=50`).
- For this function, the keys must match its parameter names. A misspelling like `"max_words_count"` raises `TypeError`. A function can also accept extra named values with `**kwargs`.

### Why does `**` appear in both a function definition and a call?

```python
def show_options(**kwargs):
    print(kwargs)

options = {"theme": "dark", "volume": 0}
show_options(**options)
show_options(theme="dark", volume=0)
```

**Output**

```text
{'theme': 'dark', 'volume': 0}
{'theme': 'dark', 'volume': 0}
```

- At the call, `**options` spreads the entries into named arguments. Inside the definition, `**kwargs` collects extra named arguments into a dictionary. You can choose another name for `kwargs`.
- Keys used this way must be strings. Passing the same argument twice, as in `show_options(theme="light", **options)`, raises `TypeError`.

## Counting and grouping

### How does a dictionary remember a running count?

```python
words = ["ai", "python", "ai", "rag", "ai"]
counts = {}
for word in words:
    previous = counts.get(word, 0)
    counts[word] = previous + 1

print(counts)  # {'ai': 3, 'python': 1, 'rag': 1}
```

| Word | Previous count | Counts after this turn |
| --- | --- | --- |
| ai | 0 | `{'ai': 1}` |
| python | 0 | `{'ai': 1, 'python': 1}` |
| ai | 1 | `{'ai': 2, 'python': 1}` |
| rag | 0 | `{'ai': 2, 'python': 1, 'rag': 1}` |
| ai | 2 | `{'ai': 3, 'python': 1, 'rag': 1}` |

- The first time you see a word, `get()` supplies zero. After that, it reads the number you saved on an earlier turn.

### How do I count how many times each item appears?

- Counting is one of the most frequent dictionary patterns in Python and interview problems.

```python
words = ["rag", "ai", "rag", "python", "ai", "rag"]

# Pattern 1: plain dictionary with .get()
counts = {}
for word in words:
    counts[word] = counts.get(word, 0) + 1

print(counts)  # {'rag': 3, 'ai': 2, 'python': 1}

# Pattern 2: collections.Counter (built-in standard library)
from collections import Counter

word_counts = Counter(words)
print(word_counts["rag"])          # 3
print(word_counts["sql"])          # 0
print(word_counts.most_common(2))  # [('rag', 3), ('ai', 2)]
```

- `counts.get(word, 0) + 1` starts a new word at `0 + 1 = 1` and increments an existing word by `1`.
- `Counter` gives you the same frequency map in one line, returns `0` for missing keys instead of `KeyError`, and adds `.most_common(n)`.

**Try it** — Trace `counts[w] = counts.get(w, 0) + 1` on `["llm", "rag", "llm", "llm"]`. What is `counts` at the end?

<details>
<summary>Check your answer</summary>

`{'llm': 3, 'rag': 1}`. Each time `"llm"` is seen, its count increases from 0 to 1, then 2, then 3.

</details>

### How do I remember where something first and last appeared?

```python
numbers = [10, 20, 10, 30, 20]
first = {}
last = {}

for i, number in enumerate(numbers):
    if number not in first:
        first[number] = i
    last[number] = i

print(first)  # {10: 0, 20: 1, 30: 3}
print(last)   # {10: 2, 20: 4, 30: 3}
```

- When 10 shows up at index 2, `first` already has a 10, so it keeps 0. The assignment to `last` runs every time and replaces 0 with 2.

### How do I group items by a category?

```python
chunks = [
    {"doc": "Setup.pdf", "text": "Installation"},
    {"doc": "Support.pdf", "text": "Contact details"},
    {"doc": "Setup.pdf", "text": "Configuration"},
]

# Pattern 1: plain dict with if check (clearest for beginners)
by_doc = {}
for chunk in chunks:
    doc = chunk["doc"]
    if doc not in by_doc:
        by_doc[doc] = []
    by_doc[doc].append(chunk["text"])

print(by_doc)  # {'Setup.pdf': ['Installation', 'Configuration'], 'Support.pdf': ['Contact details']}

# Pattern 2: collections.defaultdict(list)
from collections import defaultdict

grouped = defaultdict(list)
for chunk in chunks:
    grouped[chunk["doc"]].append(chunk["text"])

print(dict(grouped))  # {'Setup.pdf': ['Installation', 'Configuration'], 'Support.pdf': ['Contact details']}
```

- `defaultdict(list)` automatically creates an empty list `[]` the first time you access a missing key.
- Be careful when reading a `defaultdict`: even a simple lookup like `grouped["Unknown.pdf"]` will create `"Unknown.pdf": []` inside it. Use `"Unknown.pdf" in grouped` to check without inserting.

### When should I use `setdefault()`?

- `d.setdefault(key, default)` checks whether `key` is already in `d`. If it is, Python returns its existing value. If it is missing, Python inserts `key: default` and returns `default`.

```python
groups = {}
records = [("ai", "doc_1"), ("python", "doc_2"), ("ai", "doc_3")]

for tag, doc_id in records:
    groups.setdefault(tag, []).append(doc_id)

print(groups)  # {'ai': ['doc_1', 'doc_3'], 'python': ['doc_2']}
```

- Notice the difference from `.get()`: `.get()` **never modifies** the dictionary, while `.setdefault()` inserts the key when it is missing.
- For simple counters, `counts[k] = counts.get(k, 0) + 1` is cleaner than `setdefault()`.
- Read `groups.setdefault(tag, []).append(doc_id)` in two parts. First get the list for this tag, creating an empty one if the key is missing. Then append the ID to that list. An existing value of `None` wouldn’t be replaced, so the method expects every existing group to hold a list.

## Finding records by ID

### How can I look up a product without scanning the whole list each time?

```python
products = [
    {"id": "P1", "name": "Keyboard"},
    {"id": "P2", "name": "Mouse"},
    {"id": "P3", "name": "Monitor"}
]

for product in products:
    if product["id"] == "P2":
        print(product["name"])
        break

by_id = {product["id"]: product for product in products}
print(by_id["P2"]["name"])
```

**Output**

```text
Mouse
Mouse
```

- The loop checks one record at a time. `break` ends the search as soon as a match is found.
- The comprehension uses each ID as a key and the whole record as its value. Building the dictionary costs time and memory once. You can then reuse it for many lookups.
- Both collections still refer to the same product dictionaries. Changing a product’s name through `by_id` also changes the record you see in `products`. Changing its ID won’t automatically change the lookup key.

### What happens if an ID occurs twice?

```python
records = [
    {"id": "P1", "price": 20},
    {"id": "P2", "price": 30},
    {"id": "P1", "price": 25}
]
first = {}
last = {}
for record in records:
    key = record["id"]
    first.setdefault(key, record)
    last[key] = record

print(first["P1"]["price"])  # 20
print(last["P1"]["price"])   # 25
```

- `setdefault()` keeps the first record. Assignment keeps the last one encountered. If the records aren’t in time order, the last one might not be the most recent. Group records into lists if you need every version.

**Try it** — What would `list(last)` give after the second P1 entry?

<details>
<summary>Check your answer</summary>

`['P1', 'P2']`. Replacing a value doesn’t move the key.

</details>

## Choosing the right collection

### When should I choose a dictionary instead of a list, tuple, or set?

| Feature | List (`[]`) | Tuple (`()`) | Set (`set()`) | Dictionary (`{k: v}`) |
| --- | --- | --- | --- | --- |
| Stores | Values in order | Fixed values in order | Unique values | Named key–value pairs |
| Keeps order? | Yes | Yes | No | Yes (insertion order) |
| Lookup by | Position (`x[0]`) | Position (`x[0]`) | Membership (`v in s`) | Key (`d["name"]`) |
| Can change? | Yes | No | Yes | Yes |
| Lookup speed | `O(n)` to search | `O(n)` to search | `O(1)` average | `O(1)` average by key |
| Best for | Growing sequences | Fixed records & pairs | Deduplication & comparisons | Structured records, configs, maps |

- Choose a **dictionary** whenever each piece of data has a clear label (like a user profile, API payload, or config) or whenever you need fast lookups from one value to another (like `doc_id → title` or `model_name → price`).

### Which operations get slower as a dictionary grows?

| Operation | Typical work in CPython |
| --- | --- |
| Read `d[key]`, call `d.get(key)` or check `key in d` | O(1) on average |
| Add, replace or remove one entry | O(1) on average over many operations |
| Search for a value in `d.values()` | O(n) in the worst case |
| Visit every pair or copy a typical dictionary | O(n) |
| Sort the keys | O(n log n) in the worst case |

- `n` is the number of entries. O(1) means the usual amount of work stays roughly steady as more items arrive. O(n) means you may need to visit every entry. Sorting can require several rounds of comparisons. These estimates assume that comparing keys and calculating their hashes is quick.
- Reading a list by a known index is also fast. The longer search happens when you know a product ID but don’t know its position.

## Working with AI requests and responses

### How do I organise messages for a language model?

- One common way to represent a conversation is a **list of message dictionaries**, where each dictionary has a `"role"` and `"content"`. An API is how one program communicates with another. The exact fields depend on the service.

```python
def build_message(role, text):
    return {"role": role, "content": text}

conversation = [
    build_message("system", "Answer clearly in one sentence."),
    build_message("user", "What is a Python dictionary?"),
    build_message("assistant", "A dictionary stores data as key-value pairs."),
]

for msg in conversation:
    print(f"[{msg['role']}] {msg['content']}")
```

**Output**

```text
[system] Answer clearly in one sentence.
[user] What is a Python dictionary?
[assistant] A dictionary stores data as key-value pairs.
```

- Using a helper function like `build_message()` avoids typos in key names such as `"contnet"` instead of `"content"`.

### How do I merge default model settings with per-request overrides?

```python
DEFAULT_PARAMS = {
    "model": "Model B",
    "temperature": 0.3,
    "max_tokens": 512,
}

def make_request(prompt, overrides=None):
    params = DEFAULT_PARAMS | (overrides or {})
    return {**params, "prompt": prompt}

req_a = make_request("Summarize chapter 1")
req_b = make_request("Write a poem", {"temperature": 0.9})

print(req_a)  # {'model': 'Model B', 'temperature': 0.3, 'max_tokens': 512, 'prompt': 'Summarize chapter 1'}
print(req_b)  # {'model': 'Model B', 'temperature': 0.9, 'max_tokens': 512, 'prompt': 'Write a poem'}
```

- Notice `overrides=None` instead of `overrides={}` as the default parameter. In Python, never use a mutable `{}` as a function default argument, because it gets shared across calls.
- Because `|` creates a new dictionary each time, the original flat settings stay unchanged. This example builds a dictionary locally. It doesn’t send a request.

### How do I check whether the reply is usable?

```python
def check_reply(data):
    if not isinstance(data, dict):
        return "Expected a dictionary"
    if "content" not in data:
        return "Missing key"
    text = data["content"]
    if text is None:
        return "No reply yet"
    if not isinstance(text, str):
        return "Expected text"
    if not text.strip():
        return "Blank reply"
    return "Text received"

print(check_reply({}))                      # Missing key
print(check_reply({"content": None}))       # No reply yet
print(check_reply({"content": "   "}))      # Blank reply
print(check_reply({"content": 42}))         # Expected text
print(check_reply({"content": "Hello"}))    # Text received
```

- In this example the app expects a text field called `"content"`. Check the type before calling `strip()` because a number has no such method. Receiving text doesn’t establish whether the answer is accurate.

### How do I return a structured summary from a function?

- Returning a dictionary lets callers read each metric by name instead of remembering tuple positions.

```python
def score_summary(scores):
    if not scores:
        return {"count": 0, "average": None, "highest": None, "lowest": None}
    return {
        "count": len(scores),
        "average": round(sum(scores) / len(scores), 2),
        "highest": max(scores),
        "lowest": min(scores),
    }

summary = score_summary([0.92, 0.87, 0.95, 0.78, 0.91])
for metric, value in summary.items():
    print(f"{metric}: {value}")
```

**Output**

```text
count: 5
average: 0.89
highest: 0.95
lowest: 0.78
```

### How do I convert a dictionary to JSON and write type hints?

- **JSON** is the text format used by web APIs and config files. Python dictionaries map almost 1-to-1 to JSON objects.

```python
import json

payload: dict[str, object] = {
    "model": "Model A",
    "max_tokens": 1024,
    "stream": False,
    "stop": None,
}

# Python dict -> JSON text (to send to an API or save to a file)
json_text = json.dumps(payload, indent=2)
print(json_text)

# JSON text -> Python dict (to read an API response)
parsed = json.loads(json_text)
print(parsed["model"], type(parsed))
```

**Output**

```text
{
  "model": "Model A",
  "max_tokens": 1024,
  "stream": false,
  "stop": null
}
Model A <class 'dict'>
```

- Notice how Python’s `False` becomes JSON `false` and `None` becomes `null`, and `json.loads()` converts them back automatically.
- Watch out for **integer keys** in JSON: JSON object keys are always strings, so integer keys turn into string keys on a round trip!

```python
import json

by_page = {1: "Intro", 2: "Basics"}
restored = json.loads(json.dumps(by_page))
print(restored)           # {'1': 'Intro', '2': 'Basics'}
print(1 in restored)      # False
print("1" in restored)    # True
```

- For type hints (Python 3.9+), write `dict[key_type, value_type]`, such as `scores: dict[str, float] = {"Model C": 0.92}`. Just like list and tuple hints, Python doesn’t enforce them at runtime, but a type checker can flag mistakes.
- A Python dictionary can have a tuple key, but standard JSON objects require string keys. A tuple key or a set value raises `TypeError` with the default JSON encoder. Convert them deliberately before saving.
- Be especially careful with `1` and `"1"`. They’re different dictionary keys in Python, but both become `"1"` in JSON. A round trip can lose an entry.

## Putting it together

### How do I track model usage without counting missing prices as free?

- Imagine a small app keeps one record for each model call. A **token** is a unit of text the model processes. We’ll group successful calls by model and add their token counts.
- The prices here are fictional. For simplicity, each model has one rate per thousand tokens. Real services may charge separately for input and output.
- Start with the calculation for one model. `Decimal` lets us work with the exact decimal prices written between the quotes.

```python
from decimal import Decimal

tokens = 1500
rate = Decimal("0.002")
cost = rate * tokens / 1000
print(f"${cost:.4f}")  # $0.0030
```

- 1,500 tokens is one and a half groups of 1,000. Multiply the price by 1.5 to get the cost. The display format adds a trailing zero.
- Now use a dictionary for the totals. Each name points to another dictionary holding the call count and token count.

```python
from decimal import Decimal

prices = {"Model A": Decimal("0.002"), "Model B": Decimal("0.003")}
logs = [
    {"model": "Model A", "status": "ok", "tokens": 1200},
    {"model": "Model B", "status": "error"},
    {"model": "Model A", "status": "ok", "tokens": 800},
    {"model": "Model B", "status": "ok", "tokens": 1000},
    {"model": "Model C", "status": "ok", "tokens": 500},
    {"model": "Model A", "status": "ok", "tokens": None},
]

def summarize_usage(logs, prices):
    report = {}
    failed = 0
    invalid = 0

    for entry in logs:
        if not isinstance(entry, dict):
            invalid += 1
            continue
        if entry.get("status") == "error":
            failed += 1
            continue

        model = entry.get("model")
        tokens = entry.get("tokens")
        if entry.get("status") != "ok" or not isinstance(model, str) or not model.strip():
            invalid += 1
            continue
        if type(tokens) is not int or tokens < 0:
            invalid += 1
            continue

        if model not in report:
            report[model] = {"calls": 0, "tokens": 0}
        report[model]["calls"] += 1
        report[model]["tokens"] += tokens

    for model, stats in report.items():
        rate = prices.get(model)
        if rate is None:
            stats["cost"] = None
        else:
            stats["cost"] = rate * stats["tokens"] / 1000

    return {"by_model": report, "failed": failed, "invalid": invalid}

summary = summarize_usage(logs, prices)
known_costs = {}

for model, stats in summary["by_model"].items():
    cost = stats["cost"]
    if cost is None:
        label = "price unknown"
    else:
        known_costs[model] = cost
        label = f"${cost:.4f}"
    print(f"{model} | calls: {stats['calls']} | tokens: {stats['tokens']} | {label}")

if known_costs:
    highest = max(known_costs.values())
    leaders = [name for name, cost in known_costs.items() if cost == highest]
    print("Highest known spend:", ", ".join(leaders))
else:
    print("No priced calls to compare")

print("Failed calls:", summary["failed"])
print("Invalid records:", summary["invalid"])
```

**Output**

```text
Model A | calls: 2 | tokens: 2000 | $0.0040
Model B | calls: 1 | tokens: 1000 | $0.0030
Model C | calls: 1 | tokens: 500 | price unknown
Highest known spend: Model A
Failed calls: 1
Invalid records: 1
```

- The first loop adds 1,200 and 800 for Model A. It counts the failed call separately. The last record is invalid because `None` doesn’t tell us how many tokens were used. A genuine zero would be accepted.
- The second loop prices each model’s total once. Model C stays in the report, but its missing price keeps it out of the cost comparison. This example assumes the supplied rates are valid nonnegative `Decimal` values.
- The final check skips `max()` if there are no known costs. If several models tie, the report names all of them.

**Try it** — Replace `prices` with `{}`. Which numbers should stay the same?

<details>
<summary>Check your answer</summary>

The call and token counts stay the same, as do the failed and invalid counts. All three models show `price unknown`. The program prints `No priced calls to compare`.

</details>
