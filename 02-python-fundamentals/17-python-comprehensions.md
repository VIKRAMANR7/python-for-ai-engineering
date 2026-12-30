# Python comprehensions

## Start here

A comprehension builds a collection from items you already have. If you know how to start with an empty list and append values in a loop, you already know the most important part.

### One task, two ways

We have four confidence scores. Keep every score that is at least 0.80, including 0.80 itself. Keep the scores in their original order.

**With a familiar loop**

```python
scores = [0.92, 0.45, 0.80, 0.61]
high = []
for score in scores:
    if score >= 0.80:
        high.append(score)
print(high)
```

**Output**

```text
[0.92, 0.8]
```

**With a list comprehension**

```python
high = [score for score in scores if score >= 0.80]
print(high)
```

**Output**

```text
[0.92, 0.8]
```

### What happened to append?

The square brackets tell Python to build a new list. The first score inside those brackets tells Python what to put into that list each time the condition passes. Python handles the empty list and the append step for you.

> Each section starts a fresh example. Run the code boxes in a section from top to bottom. The examples use Python 3.10 or later.

## Why does the answer come first?

Start with a list of numbers. We want one square for each number. In Python, n ** 2 means n multiplied by itself.

**The long version**

```python
numbers = [2, 3, 5]
squares = []
for n in numbers:
    squares.append(n ** 2)
print(squares)
```

**Output**

```text
[4, 9, 25]
```

**The short version**

```python
squares = [n ** 2 for n in numbers]
print(squares)
```

**Output**

```text
[4, 9, 25]
```

### Read from the for, then look back

|Part of the line|What it means|
| --- | --- |
|for n in numbers|Take one number at a time. Call it n.|
|n ** 2|Calculate the value to put in the new list.|
|[ ... ]|Collect the results in order.|
|squares =|Give the finished list a name.|

The first n in the line looks as if it needs a value immediately. Python waits until the loop has supplied one. On the first turn n is 2, so the first result is 4.

> When translating a loop, look inside append(...). Its contents become the expression at the front. An expression is code that produces a value.

## Which part runs first?

Suppose we want the squares of even numbers only. The symbol % gives the remainder after division. An integer is even when dividing it by 2 leaves a remainder of zero.

**Follow one number at a time**

```python
numbers = [1, 2, 3, 4, 5]
result = [n ** 2 for n in numbers if n % 2 == 0]
print(result)
```

**Output**

```text
[4, 16]
```

### What Python does on each turn

|n|Even?|Calculation|Result so far|
| --- | --- | --- | --- |
|1|No|Skipped|[]|
|2|Yes|2 ** 2 = 4|[4]|
|3|No|Skipped|[4]|
|4|Yes|4 ** 2 = 16|[4, 16]|
|5|No|Skipped|[4, 16]|

The condition comes last on the page, but Python checks it before calculating the square. A rejected number contributes nothing to the result.

### Why this order matters

**A filter that prevents division by zero**

```python
values = [2, 0, 4]
answers = [12 / n for n in values if n != 0]
print(answers)
```

**Output**

```text
[6.0, 3.0]
```

> When n is zero, the condition fails. Python moves to the next item without trying to calculate 12 / 0. No placeholder is added.

## Turn a short line back into a loop

When a comprehension feels crowded, expand it. The longer version makes it easier to see which items survive and what changes.

**The line we want to understand**

```python
names = ["  rag ", "   ", " Python ", "ai"]
clean = [name.strip().upper() for name in names if name.strip()]
print(clean)
```

**Output**

```text
['RAG', 'PYTHON', 'AI']
```

### Rebuild it in three steps

1. Start an empty list. Copy the for clause onto its own line and add a colon.

2. Copy the filter onto the next line, indented under the loop. Add a colon. If there is no filter, skip this step.

3. Put the expression from the front inside append(...). Indent that line under the condition, or directly under the loop if there is no condition.

**Expanded version**

```python
clean = []
for name in names:
    if name.strip():
        clean.append(name.strip().upper())
print(clean)
```

**Output**

```text
['RAG', 'PYTHON', 'AI']
```

### What happens to the spaces?

strip() removes whitespace from the ends. For the second name, only spaces were present. The result is an empty string, which counts as false in an if test. For a surviving name, upper() changes letters to uppercase.

> Line length is a formatting choice. Inside brackets, you can put the expression, loop and condition on separate lines without changing the result.

## Drop an item or give it a label?

These two tasks use exactly the same scores and threshold. The difference is whether a failing score deserves a place in the result.

### Keep only the passing scores

**A filter after the loop clause**

```python
scores = [82, 48, 70, 59]
passing = [s for s in scores if s >= 70]
print(passing)
```

**Output**

```text
[82, 70]
```

The trailing if decides whether to include an item. The score 48 disappears completely. If every score failed, the result would be an empty list.

### Give every score a label

**A choice before the loop clause**

```python
labels = ["pass" if s >= 70 else "review" for s in scores]
print(labels)
```

**Output**

```text
['pass', 'review', 'pass', 'review']
```

The part before for is one expression with two possible values. On the second turn, s is 48. Python chooses "review" and puts that string in the list.

**The same choice in a loop**

```python
labels = []
for s in scores:
    if s >= 70:
        labels.append("pass")
    else:
        labels.append("review")
print(labels)
```

**Output**

```text
['pass', 'review', 'pass', 'review']
```

> One loop with a choice and no filter gives one result per input item. Adding a filter can reduce that count.

## Filter first, then choose

Our scoring system uses -1 when a score is missing. We want to ignore missing scores and give every remaining score a label.

**Two different jobs for if**

```python
scores = [82, -1, 48, 70]
labels = [
    "pass" if s >= 70 else "review"
    for s in scores
    if s != -1
]
print(labels)
```

**Output**

```text
['pass', 'review', 'pass']
```

|Score|Keep it?|Label chosen|List so far|
| --- | --- | --- | --- |
|82|Yes|pass|['pass']|
|-1|No|Skipped|['pass']|
|48|Yes|review|['pass', 'review']|
|70|Yes|pass|['pass', 'review', 'pass']|

### What if there are two conditions?

With and, both tests must pass. Two consecutive filters have the same effect here. With or, passing either test is enough.

**Compare the three selections**

```python
nums = [-4, -1, 0, 2, 5, 8]
print([n for n in nums if n > 0 and n % 2 == 0])
print([n for n in nums if n > 0 if n % 2 == 0])
print([n for n in nums if n > 0 or n % 2 == 0])
```

**Output**

```text
[2, 8]
[2, 8]
[-4, 0, 2, 5, 8]
```

> The last list includes -4 because it is even, and 5 because it is positive. Zero is also even. Only -1 fails both tests.

## Do I need the value or its index?

A value is the item itself. An index is its position, starting at zero. Decide which one the result should contain before choosing what to write at the front.

**Use range to generate numbers**

```python
print([n ** 2 for n in range(1, 5)])
```

**Output**

```text
[1, 4, 9, 16]
```

The start is included and the stop is excluded. Here the values of n are 1, 2, 3 and 4. You do not need an existing list to use a comprehension.

### When positions matter

**Use enumerate to get both**

```python
marks = [45, 80, 35, 90]
print([mark for mark in marks if mark < 50])
print([i for i, mark in enumerate(marks) if mark < 50])
print([(i, mark) for i, mark in enumerate(marks) if mark < 50])
```

**Output**

```text
[45, 35]
[0, 2]
[(0, 45), (2, 35)]
```

|Position i|Mark|Below 50?|Pair kept|
| --- | --- | --- | --- |
|0|45|Yes|(0, 45)|
|1|80|No|Skipped|
|2|35|Yes|(2, 35)|
|3|90|No|Skipped|

The comma in for i, mark separates two names. On each turn, enumerate supplies a pair. Python assigns the position to i and the score to mark.

> At the front, (i, mark) packages both values into one tuple. That tuple becomes a single item in the result list.

## How do two lists travel together?

Each student has one mark at the same position in a second list. zip takes the first item from each list, then the second item from each, and so on.

**See the pairs before using them**

```python
names = ["Asha", "Ravi", "Meena"]
marks = [85, 62, 91]
print(list(zip(names, marks)))
```

**Output**

```text
[('Asha', 85), ('Ravi', 62), ('Meena', 91)]
```

### Keep a name only when its mark qualifies

**Ordinary loop**

```python
top = []
for name, mark in zip(names, marks, strict=True):
    if mark >= 75:
        top.append(name)
print(top)
```

**Output**

```text
['Asha', 'Meena']
```

**Comprehension**

```python
top = [
    name
    for name, mark in zip(names, marks, strict=True)
    if mark >= 75
]
print(top)
```

**Output**

```text
['Asha', 'Meena']
```

### What if one mark is missing?

**Default behaviour**

```python
print(list(zip(names, [85, 62])))
```

**Output**

```text
[('Asha', 85), ('Ravi', 62)]
```

> By default, zip stops at the shorter input. Meena disappears. When every name must have a mark, strict=True raises ValueError as soon as iteration reveals a length mismatch.

## What changes when I need a lookup?

A list gives each item a numbered position. A dictionary lets you choose a key, such as a student’s name, to look up a value. The colon separates the key on the left from its value on the right.

**Build the lookup with a loop**

```python
names = ["Asha", "Ravi", "Meena"]
marks = [85, 62, 91]
records = {}
for name, mark in zip(names, marks, strict=True):
    records[name] = mark
print(records)
```

**Output**

```text
{'Asha': 85, 'Ravi': 62, 'Meena': 91}
```

**Build the same lookup with a comprehension**

```python
records = {
    name: mark
    for name, mark in zip(names, marks, strict=True)
}
print(records["Ravi"])
```

**Output**

```text
62
```

### Working with an existing dictionary

By itself, looping over records gives you the keys. The method items() gives you both pieces together, so you can check the mark and keep the name.

**Choose the shape of the answer**

```python
print([name for name, mark in records.items() if mark >= 75])
print({name: mark for name, mark in records.items() if mark >= 75})
```

**Output**

```text
['Asha', 'Meena']
{'Asha': 85, 'Meena': 91}
```

> The first output answers “Who qualified?” The second also keeps the marks. Choose the output you need before choosing the brackets.

## What if two keys are the same?

A dictionary holds only one value for a given key. If a later turn produces the same key, it replaces the value stored under that key.

**Use the first letter as a key**

```python
words = ["apple", "ant", "banana"]
by_first = {word[0]: word for word in words}
print(by_first)
```

**Output**

```text
{'a': 'ant', 'b': 'banana'}
```

|Word|Key|What happens|
| --- | --- | --- |
|apple|a|Store apple under a.|
|ant|a|Replace apple with ant.|
|banana|b|Create a second entry under b.|

### Keep every word in its group

**A loop can build up each group**

```python
groups = {}
for word in words:
    letter = word[0]
    if letter not in groups:
        groups[letter] = []
    groups[letter].append(word)
print(groups)
```

**Output**

```text
{'a': ['apple', 'ant'], 'b': ['banana']}
```

The empty list is created only when a letter appears for the first time. Creating it on every turn would erase the earlier words. These examples assume every word has at least one character.

### Reversing a dictionary has the same risk

**Two people share a mark**

```python
marks = {"Asha": 85, "Ravi": 85}
print({mark: name for name, mark in marks.items()})
```

**Output**

```text
{85: 'Ravi'}
```

> Reverse keys and values only when this loss is acceptable. Keys must also be hashable. Strings and integers work. A list cannot be a dictionary key.

## When should duplicates disappear?

Imagine tags entered by different people. Before counting distinct tags, we want "AI" and "ai" to mean the same thing. Lowercasing the text handles the spelling difference. A set handles the duplicates.

**Compare a list and a set**

```python
tags = ["Python", "python", "AI", "rag", "RAG", "ai"]
labels = [tag.lower() for tag in tags]
unique = {tag.lower() for tag in tags}
print(labels)
print(sorted(unique))
```

**Output**

```text
['python', 'python', 'ai', 'rag', 'rag', 'ai']
['ai', 'python', 'rag']
```

The set contains three distinct strings. A set has no guaranteed display order. sorted(unique) creates a new list in alphabetical order so the output is predictable. The original set stays a set.

**The equivalent set-building loop**

```python
unique = set()
for tag in tags:
    unique.add(tag.lower())
print(len(unique))
```

**Output**

```text
3
```

### What happens with no matches?

**The brackets still determine the result type**

```python
nums = [1, 2]
print([n for n in nums if n > 5])
print({n for n in nums if n > 5})
print({n: n ** 2 for n in nums if n > 5})
```

**Output**

```text
[]
set()
{}
```

> An empty list displays as []. An empty set displays as set() because {} already means an empty dictionary. Empty input gives the same three empty results.

## How does a row become a single list?

Flattening means taking the values out of their rows and putting them into one list. Start by reading the ordinary loop from top to bottom.

**Visit one row, then each value in that row**

```python
grid = [[1, 2], [], [3, 4]]
flat = []
for row in grid:
    for value in row:
        flat.append(value)
print(flat)
```

**Output**

```text
[1, 2, 3, 4]
```

**Keep both for clauses in the same order**

```python
flat = [value for row in grid for value in row]
print(flat)
```

**Output**

```text
[1, 2, 3, 4]
```

|Current row|Value visited|Result so far|
| --- | --- | --- |
|[1, 2]|1|[1]|
|[1, 2]|2|[1, 2]|
|[]|No turn|[1, 2]|
|[3, 4]|3|[1, 2, 3]|
|[3, 4]|4|[1, 2, 3, 4]|

Each time the outer loop selects a row, the inner loop starts reading that row from its beginning. An empty row gives the inner loop zero turns. The outer loop still moves on.

**Add a condition after the value exists**

```python
print([v for row in grid for v in row if v % 2 == 0])
```

**Output**

```text
[2, 4]
```

> The second for needs row. If you reverse the clauses, Python may raise NameError or accidentally read a row left over from earlier code.

## How do I keep the rows?

Multiply every value by ten. We want the output to have the same rows as the input, including any empty rows. The decision that matters is what we append to the outer list.

**Build one fresh row at a time**

```python
grid = [[1, 2], [], [3, 4]]
scaled = []
for row in grid:
    new_row = []
    for value in row:
        new_row.append(value * 10)
    scaled.append(new_row)
print(scaled)
```

**Output**

```text
[[10, 20], [], [30, 40]]
```

### Shorten the inner loop first

**One list comprehension inside a loop**

```python
scaled = []
for row in grid:
    new_row = [value * 10 for value in row]
    scaled.append(new_row)
print(scaled)
```

**Output**

```text
[[10, 20], [], [30, 40]]
```

### Now shorten the outer loop

**Compare the two shapes**

```python
print([[v * 10 for v in row] for row in grid])
print([v * 10 for row in grid for v in row])
```

**Output**

```text
[[10, 20], [], [30, 40]]
[10, 20, 30, 40]
```

In the first line, the entire expression inside the inner brackets builds one row. The outer list receives three lists. In the second line, the outer list receives four individual numbers.

> Read the first line as “For each row in grid, build a list of scaled values.” The outer for is on the right because its expression is itself a comprehension.

## Which pairs should I generate?

Use zip for matching positions. Use nested loops when each item in one group needs to meet every item in another group.

**Try both temperatures for each model**

```python
models = ["A", "B"]
temps = [0.0, 0.7]
pairs = []
for model in models:
    for temp in temps:
        pairs.append((model, temp))
print(pairs)
print([(m, t) for m in models for t in temps])
```

**Output**

```text
[('A', 0.0), ('A', 0.7), ('B', 0.0), ('B', 0.7)]
[('A', 0.0), ('A', 0.7), ('B', 0.0), ('B', 0.7)]
```

### Pairs from a single list

When comparing two different positions just once, start the second position immediately after the first. This avoids comparing a position with itself and avoids visiting the reverse pair later.

**Why the inner range starts at i + 1**

```python
a = [10, 20, 30]
pairs = []
for i in range(len(a)):
    for j in range(i + 1, len(a)):
        pairs.append((a[i], a[j]))
print(pairs)
print([(a[i], a[j]) for i in range(len(a))
                      for j in range(i + 1, len(a))])
```

**Output**

```text
[(10, 20), (10, 30), (20, 30)]
[(10, 20), (10, 30), (20, 30)]
```

|i|Possible j values|Pairs added|
| --- | --- | --- |
|0|1, 2|(10, 20) and (10, 30)|
|1|2|(20, 30)|
|2|None|No pair|

> The final inner range is range(3, 3), which is empty. Different positions can still hold equal values.

## How do columns become rows?

A matrix is a rectangular grid. Transposing it means taking each original column and making it a new row. Here two rows of three values become three rows of two values.

**Take one column at a time**

```python
grid = [[1, 2, 3], [4, 5, 6]]
result = []
for c in range(len(grid[0])):
    column = []
    for row in grid:
        column.append(row[c])
    result.append(column)
print(result)
```

**Output**

```text
[[1, 4], [2, 5], [3, 6]]
```

|Column c|First row|Second row|New row|
| --- | --- | --- | --- |
|0|1|4|[1, 4]|
|1|2|5|[2, 5]|
|2|3|6|[3, 6]|

**The same two loops in a comprehension**

```python
result = [
    [row[c] for row in grid]
    for c in range(len(grid[0]))
]
print(result)
```

**Output**

```text
[[1, 4], [2, 5], [3, 6]]
```

The outer loop chooses a column number. The inner list takes the value at that position from each row. This assumes at least one row and equal row lengths.

**Make independent rows for a new grid**

```python
zeros = [[0] * 3 for _ in range(2)]
zeros[0][0] = 7
print(zeros)
```

**Output**

```text
[[7, 0, 0], [0, 0, 0]]
```

> The underscore is a loop name whose value we do not need. Each turn creates a fresh row. Using [[0] * 3] * 2 would repeat a reference to the same row.

## What happens to the loop variable?

Scope tells you where a name is available. A regular for loop and a comprehension can build exactly the same list while leaving different values behind.

**A regular loop reuses the surrounding name**

```python
x = 100
answers = []
for x in range(3):
    answers.append(x * 2)
print(answers)
print(x)
```

**Output**

```text
[0, 2, 4]
2
```

The loop assigns 0, then 1, then 2 to x. The last assignment remains after the loop finishes.

**A comprehension keeps its iteration variable local**

```python
x = 100
answers = [x * 2 for x in range(3)]
print(answers)
print(x)
```

**Output**

```text
[0, 2, 4]
100
```

Inside the comprehension, x still takes the values 0, 1 and 2. Outside it, the original x is still 100. If the outer x had never existed, the comprehension alone would not create one for later use.

### Can I use a value defined outside?

**The threshold stays available**

```python
threshold = 70
marks = [60, 70, 85]
print([mark for mark in marks if mark >= threshold])
```

**Output**

```text
[70, 85]
```

> The comprehension reads threshold from outside. Only mark is introduced by the for clause in this example.

## Do I need the whole list now?

A list comprehension builds all its results immediately. A generator expression produces results as you ask for them. The parentheses in this example create a generator.

**Follow the same generator across three calls**

```python
numbers = [2, 3, 4]
squares = (n ** 2 for n in numbers)
print(next(squares))
print(list(squares))
print(list(squares))
```

**Output**

```text
4
[9, 16]
[]
```

|Call|What is consumed|What remains|
| --- | --- | --- |
|next(squares)|4|9 and 16|
|First list(squares)|9 and 16|Nothing|
|Second list(squares)|Nothing|Nothing|

The first call asks for a single value. The next call collects the remaining values into a list. Reading the exhausted generator again gives an empty list. Calling next on it without a default would raise StopIteration.

### What if I actually want a tuple?

**Choose the consumer**

```python
print(tuple(n ** 2 for n in numbers))
print(sum(n ** 2 for n in numbers))
```

**Output**

```text
(4, 9, 16)
29
```

tuple collects the generated values into a tuple. sum adds the values as they arrive. Each line creates a fresh generator.

> Use a list when you need indexing or repeated passes. A generator can save memory when one pass is enough. It avoids storing all the transformed results at once. The original numbers list still occupies memory.

## When is a loop easier to follow?

A comprehension is a good fit when you can describe the new collection in a short sentence. Keep a loop when you need to stop early, handle errors, or perform an action for each item.

### Printing is an action

**What the list actually contains**

```python
wasted = [print(n) for n in [1, 2]]
print(wasted)
```

**Output**

```text
1
2
[None, None]
```

The first two lines appear because print displays each number. Each call also returns None. The comprehension collects those return values into a list you probably never needed.

**Print directly instead**

```python
for n in [1, 2]:
    print(n)
```

**Output**

```text
1
2
```

### Several decisions deserve separate lines

**Assign one of three review levels**

```python
scores = [0.95, 0.72, 0.40]
tiers = []
for score in scores:
    if score >= 0.90:
        tiers.append("approve")
    elif score >= 0.70:
        tiers.append("review")
    else:
        tiers.append("reject")
print(tiers)
```

**Output**

```text
['approve', 'review', 'reject']
```

> You can put a conditional expression at the front of a comprehension. A trailing filter takes no else. Statements such as break, continue and try cannot go directly inside a comprehension.

## Can I reuse a calculated value?

We want to trim the spaces around each prompt and discard prompts that become empty. The clearest place to begin is a loop that names the cleaned text.

**Compute once and keep the result**

```python
prompts = ["  Hello  ", "   ", "Explain RAG", ""]
cleaned = []
for prompt in prompts:
    text = prompt.strip()
    if text:
        cleaned.append(text)
print(cleaned)
```

**Output**

```text
['Hello', 'Explain RAG']
```

### Two ways to shorten the loop

**Compare repeated work with a named result**

```python
print([p.strip() for p in prompts if p.strip()])
print([text for p in prompts if (text := p.strip())])
```

**Output**

```text
['Hello', 'Explain RAG']
['Hello', 'Explain RAG']
```

In the first line, Python calls strip() in the filter. For every surviving item it calls strip() again to produce the output.

In the second line, := assigns the stripped string to text and gives that same string to the condition. A nonempty string passes. The expression at the front then uses the saved string.

|Original prompt|Saved text|Included?|
| --- | --- | --- |
|"  Hello  "|"Hello"|Yes|
|"   "|""|No|
|"Explain RAG"|"Explain RAG"|Yes|
|""|""|No|

> Unlike the loop variable p, the name assigned by := here belongs to the surrounding scope. The ordinary loop is a good choice whenever this shortcut makes the code harder to read.

## Read a set of AI request logs

Each dictionary describes one request. The score is a sample quality rating. A request qualifies at 0.80 or higher. The prices below use an invented flat rate for this example.

**Start with three records**

```python
logs = [
    {"id": "r1", "model": "A", "score": 0.91,
     "tokens": 1200, "tags": ["RAG", "SQL"]},
    {"id": "r2", "model": "B", "score": 0.55,
     "tokens": 400, "tags": ["chat"]},
    {"id": "r3", "model": "a", "score": 0.80,
     "tokens": 800, "tags": ["rag", "Python"]},
]
```

**Which requests qualify? What is each status?**

```python
print([r["id"] for r in logs if r["score"] >= 0.80])
status = {
    r["id"]: "pass" if r["score"] >= 0.80 else "review"
    for r in logs
}
print(status)
```

**Output**

```text
['r1', 'r3']
{'r1': 'pass', 'r2': 'review', 'r3': 'pass'}
```

**What did each request cost at $0.002 per 1,000 tokens?**

```python
cost = {r["id"]: round(r["tokens"] / 1000 * 0.002, 5)
        for r in logs}
print(cost)
```

**Output**

```text
{'r1': 0.0024, 'r2': 0.0008, 'r3': 0.0016}
```

**Which models and tags appear?**

```python
print(sorted({r["model"].lower() for r in logs}))
tags = {tag.lower() for r in logs for tag in r["tags"]}
print(sorted(tags))
```

**Output**

```text
['a', 'b']
['chat', 'python', 'rag', 'sql']
```

> Read the last comprehension from the first for. Choose one request, visit its tags, lowercase each tag and keep distinct strings. The set merges RAG and rag. The dictionaries above assume unique request IDs.
