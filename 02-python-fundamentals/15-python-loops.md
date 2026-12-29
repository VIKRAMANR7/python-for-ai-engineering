# Python loops

## 1. Why do we need loops?

Suppose you have three names and want to greet each person. You already know how to do that with three statements.

```python
print("Hello, Ana")
print("Hello, Ravi")
print("Hello, Sam")
```

The greeting stays the same. Only the name changes. A **loop** lets you write the repeated action once and supply a different name each time.

```python
names = ["Ana", "Ravi", "Sam"]

for name in names:
    print("Hello,", name)
```

**Output**

```text
Hello, Ana
Hello, Ravi
Hello, Sam
```

Both versions display the same three lines. If another name is added to the list, the loop handles it automatically. Each code block in this chapter can run on its own.

## 2. What happens during one iteration?

One **iteration** is one trip through the loop. The indented lines form its **body**. The line starting with `for` is the **header**. It ends with a colon.

```python
names = ["Ana", "Ravi", "Sam"]
print("Starting")

for name in names:
    print("Hello,", name)
    print("Welcome!")

print("Finished")
```

**Output**

```text
Starting
Hello, Ana
Welcome!
Hello, Ravi
Welcome!
Hello, Sam
Welcome!
Finished
```

A **trace** records what happens in execution order. Read each row from left to right.

| Stage | Value of `name` | What runs? |
| --- | --- | --- |
| Before the loop | No value assigned yet | Print Starting once |
| First iteration | `"Ana"` | Print the greeting and Welcome! |
| Second iteration | `"Ravi"` | Repeat both lines for Ravi |
| Third iteration | `"Sam"` | Repeat both lines for Sam |
| After the loop | `"Sam"` | Print Finished once |

The two indented statements run three times each. The first and last statements run once each. Moving `print("Finished")` four spaces to the right would make it run after every greeting.

## 3. How do I turn a problem into a loop?

Suppose the task is to add the numbers in `[10, 20, 30, 40]`. Start by doing the first two steps by hand. Start at zero, add 10 to get 10, then add 20 to get 30. Each step needs the previous total and the next number.

| Question | Decision |
| --- | --- |
| What is the input? | A list of numbers |
| What should I produce? | One number, the sum |
| What repeats? | Add the current number |
| What must I remember? | The running total |
| Where do I start? | `total = 0` before the loop |
| When do I stop? | After the last item |
| Where does the answer belong? | After the loop, because I need one final result |

```python
numbers = [10, 20, 30, 40]
total = 0

for number in numbers:
    total = total + number

print(total)  # 100
```

Python evaluates the right side of `=` first. On the second turn, it reads the old total of 10, adds 20, then assigns 30 back to `total`.

| Turn | Current number | Total before | Calculation | Total after |
| --- | --- | --- | --- | --- |
| 1 | 10 | 0 | 0 + 10 | 10 |
| 2 | 20 | 10 | 10 + 20 | 30 |
| 3 | 30 | 30 | 30 + 30 | 60 |
| 4 | 40 | 60 | 60 + 40 | 100 |

**Before the loop**, prepare what you need. **Inside the loop**, process one item and update what you remember. **After the loop**, use the finished result.

## 4. How does a for loop get the next item?

- A `for` loop walks through any **iterable** (a list, string, tuple, set, dictionary, or `range`) one item at a time. You do **not** manage a counter yourself — Python fetches the next item automatically and stops when the items run out.

```python
# Looping over a list
scores = [0.92, 0.87, 0.95]
for score in scores:
    print(f"Score: {score}")

# Looping over characters in a string
for ch in "AI!":
    print(ch)
```

**Output**

```text
Score: 0.92
Score: 0.87
Score: 0.95
A
I
!
```

### What if the collection is empty?

```python
last = None
for item in []:
    last = item

print(last)  # None
```

An empty list gives Python no items, so the body runs zero times. A `for` loop assigns its variable only when it receives an item. If you read a name that has never been assigned, Python raises `NameError`. Starting with `last = None` gives us a clear result even when no item arrives.

## 5. Counting with range()

`range(start, stop, step)` describes a sequence of whole numbers. The **start** is the first possible number, the **stop** is an excluded boundary and the **step** is the change between numbers. `list()` makes the values visible here. You can loop over the range directly.

| Form | Meaning | Generated values |
|---|---|---|
| `range(stop)` | Starts at `0`, steps by `1` | `range(5)` → `0, 1, 2, 3, 4` |
| `range(start, stop)` | Starts at `start`, stops before `stop` | `range(1, 5)` → `1, 2, 3, 4` |
| `range(start, stop, step)` | Jumps by `step` each turn | `range(0, 10, 2)` → `0, 2, 4, 6, 8` |
| Negative `step` | Counts backwards | `range(5, 0, -1)` → `5, 4, 3, 2, 1` |

```python
print(list(range(5)))           # [0, 1, 2, 3, 4]
print(list(range(1, 6)))        # [1, 2, 3, 4, 5]
print(list(range(0, 10, 2)))    # [0, 2, 4, 6, 8]
print(list(range(5, 0, -1)))    # [5, 4, 3, 2, 1]
```

- When you just want to repeat something `N` times and do not care about the number itself, Python programmers use `_` as the loop variable name:

```python
for _ in range(3):
    print("Ping!")
```

**Output**

```text
Ping!
Ping!
Ping!
```

### Why can a range be empty?

```python
print(list(range(5, 5)))      # []
print(list(range(5, 1)))      # []
print(list(range(5, 1, -1)))  # [5, 4, 3, 2]
print(list(range(0, 10, 3)))  # [0, 3, 6, 9]
```

A positive step continues while the number is less than `stop`. A negative step continues while it is greater. In the last example the next number would be 12, so Python stops at 9. A zero step raises `ValueError`. A float step such as `0.5` raises `TypeError`.

## 6. Do I need the position or the value?

An **index** is an item's position, counting from zero. Think of the index as how many steps you move from the first item. The first item is zero steps away.

| Index | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Value | 10 | 20 | 30 | 40 |

```python
numbers = [10, 20, 30, 40]

for number in numbers:
    print(number)

for i in range(len(numbers)):
    print(i, numbers[i])
```

**Output**

```text
10
20
30
40
0 10
1 20
2 30
3 40
```

`len(numbers)` is 4. The last index is 3, so `numbers[4]` raises `IndexError`. The name `i` is a convention for an index. Python would also accept `position`.

| What do I need? | Loop header |
| --- | --- |
| Each value | `for number in numbers:` |
| Each position | `for i in range(len(numbers)):` |
| Both together | `for i, number in enumerate(numbers):` |
| The current and previous values | `for i in range(1, len(numbers)):` |

## 7. Moving forward and backward

```python
letters = ["A", "B", "C"]

for letter in reversed(letters):
    print(letter)

for i in range(len(letters) - 1, -1, -1):
    print(i, letters[i])
```

**Output**

```text
C
B
A
2 C
1 B
0 A
```

Use `reversed` for the values alone. For positions, the three arguments above mean start at index 2, stop before −1 and subtract one each time. The loop visits index 0. It never reads `letters[-1]`.

## 8. Counters and running totals

A **counter** remembers how many times something happened. An **accumulator** combines values as you go. Here one variable adds the number of tokens in each request and another counts requests using at least 300 tokens. A token is a small unit of text a model processes.

```python
tokens_per_call = [120, 340, 210, 480]
total_tokens = 0
big_calls = 0

for tokens in tokens_per_call:
    total_tokens += tokens
    if tokens >= 300:
        big_calls += 1

print("Total tokens:", total_tokens)
print("Calls >= 300:", big_calls)
```

**Output**

```text
Total tokens: 1150
Calls >= 300: 2
```

| Tokens this turn | Total so far | At least 300? | Large requests so far |
| --- | --- | --- | --- |
| 120 | 120 | No | 0 |
| 340 | 460 | Yes | 1 |
| 210 | 670 | No | 1 |
| 480 | 1,150 | Yes | 2 |

`total_tokens += tokens` adds the current value. `big_calls += 1` adds one occurrence. The extra indentation under `if` makes only the second update conditional.

## 9. Where should I initialise a variable?

**Initialise** means give a variable its starting value. Put it where you want a fresh start.

```python
numbers = [10, 20, 30]

for number in numbers:
    total = 0
    total += number
    print(total)
```

**Output**

```text
10
20
30
```

The first line inside the loop erases the previous total. Moving just that line changes the calculation.

```python
numbers = [10, 20, 30]
total = 0

for number in numbers:
    total += number
    print("So far:", total)

print("Final:", total)
```

**Output**

```text
So far: 10
So far: 30
So far: 60
Final: 60
```

A running total needs to survive every turn. A separate total for each row of a grid needs a fresh start at the beginning of each row. Section 26 shows both together.

## 10. When should I use while?

- A `while` loop checks its condition **before** each turn. If the condition is `True`, it runs the body and jumps back to check the condition again. The moment the condition becomes `False`, the loop stops.
- **Rule of thumb:**
  - Use **`for`** when you already have a collection or know how many times to repeat (`for item in items:`, `for i in range(10):`).
  - Use **`while`** when you do **not** know in advance how many turns it will take (retrying an API until it succeeds, dividing a number until it hits `0`, or waiting for valid user input).

### How do I know a counter will stop?

Identify its starting value, the condition that keeps the loop running and the update that eventually makes that condition false.

```python
i = 1                 # 1. Start
while i <= 3:         # 2. Condition
    print("Step", i)
    i += 1            # 3. Update (moves i closer to stopping)

print("Done! Final i is:", i)
```

**Output**

```text
Step 1
Step 2
Step 3
Done! Final i is: 4
```

- Look closely at that last line: `i` becomes `4`, Python checks `4 <= 3` (`False`), and exits the loop.

## 11. Understanding i = i + 1

If `i` is 2, Python calculates `2 + 1` and then stores 3 in `i`. For an integer, `i += 1` does the same job.

### Where does `i = i + 1` go — BEFORE or AFTER your work?

- This is the single biggest source of confusion with `while` loops. Moving `i += 1` from the **bottom** of the loop to the **top** changes **every number you print**.
- Compare the two side by side with the exact same start (`i = 0`) and condition (`i < 3`):

```python
# Version A: work FIRST, then i += 1 at the bottom
print("--- Version A (i += 1 after print) ---")
i = 0
while i < 3:
    print(i)
    i += 1

# Version B: i += 1 FIRST at the top, then work
print("--- Version B (i += 1 before print) ---")
i = 0
while i < 3:
    i += 1
    print(i)
```

**Output**

```text
--- Version A (i += 1 after print) ---
0
1
2
--- Version B (i += 1 before print) ---
1
2
3
```

- Trace Version A (`i += 1` at the bottom):

| Check | `i` at check | `i < 3`? | Printed | `i` after `i += 1` |
|---|---|---|---|---|
| 1 | `0` | `True` | `0` | `1` |
| 2 | `1` | `True` | `1` | `2` |
| 3 | `2` | `True` | `2` | `3` |
| 4 | `3` | `False` | *(stops)* | `3` |

- Trace Version B (`i += 1` at the top):

| Check | `i` at check | `i < 3`? | `i` after `i += 1` | Printed |
|---|---|---|---|---|
| 1 | `0` | `True` | `1` | `1` |
| 2 | `1` | `True` | `2` | `2` |
| 3 | `2` | `True` | `3` | `3` |
| 4 | `3` | `False` | *(stops)* | *(stops)* |

The fourth check is not a fourth iteration. The condition fails before the body can run. Use the starting value first when it represents the first item to process.

### Does changing i affect the next value from range?

```python
for i in range(3):
    print("Received:", i)
    i += 10
    print("Changed:", i)

print("After the loop:", i)
```

**Output**

```text
Received: 0
Changed: 10
Received: 1
Changed: 11
Received: 2
Changed: 12
After the loop: 12
```

The assignment changes `i` during this turn. On the next turn, `range` supplies the next number. After the final turn there is no new assignment, so `i` stays at 12.

## 12. Solving the same problem with for and while

### Counting up

```python
for i in range(1, 4):
    print(i)

i = 1
while i <= 3:
    print(i)
    i += 1
```

**Output**

```text
1
2
3
1
2
3
```

`range(1, 4)` and `i <= 3` both include 3. In the second loop you are responsible for advancing the counter.

### Adding values

```python
numbers = [4, 8, 2]
total = 0
for value in numbers:
    total += value
print(total)  # 14

total = 0
i = 0
while i < len(numbers):
    total += numbers[i]
    i += 1
print(total)  # 14
```

Here `i` tells you where to read. `total` remembers the answer so far. Increasing the total does not move the index.

### Reading backward

```python
text = "cat"
backward = ""
for letter in reversed(text):
    backward += letter
print(backward)  # tac

backward = ""
i = len(text) - 1
while i >= 0:
    backward += text[i]
    i -= 1
print(backward)  # tac
```

A backward loop starts at the last position and moves toward zero. Using `i > 0` would miss the first letter.

## 13. Finding an infinite loop

A loop that keeps running without an exit is an **infinite loop**. In a terminal, press **Ctrl+C** to interrupt it.

Suppose `i` starts at 1 and the loop continues while `i < 4`. If you accidentally subtract one, the successive values are 1, 0, −1, −2. Every one still passes the test.

### How can I see what changes?

```python
i = 5
while i > 0:
    print("Before:", i)
    i -= 2
    print("After:", i)
```

**Output**

```text
Before: 5
After: 3
Before: 3
After: 1
Before: 1
After: -1
```

This counter crosses zero without landing on it. A condition of `i != 0` would keep running. Check that every path through the body makes progress or exits.

## 14. Off-by-one errors

An **off-by-one error** means the loop runs one time too many or too few.

| Goal | Common mistake | Correct boundary |
| --- | --- | --- |
| Print 1 through 5 | `range(1, 5)` misses 5 | `range(1, 6)` |
| Visit every list position | `i <= len(items)` goes one too far | `i < len(items)`, starting at 0 |
| Include index 0 in reverse | `range(3, 0, -1)` stops at 1 | `range(3, -1, -1)` |
| Repeat five times from zero | `i <= 5` runs six times | `i < 5`, adding one each time |

A quick check is to write out the first value, the last value and the first value that should fail. For `range(1, 6)` these are 1, 5 and 6.

## 15. Stopping, skipping and doing nothing

### How do `break`, `continue`, and `pass` differ?

| Statement | What it does |
|---|---|
| `break` | **Stops the loop immediately** and exits to the line after the loop |
| `continue` | **Skips the rest of the current turn** and jumps to the next iteration |
| `pass` | **Does nothing** — a placeholder so an empty block does not cause a syntax error |

```python
# break: stop the moment we find the first error
logs = ["OK", "OK", "ERROR: timeout", "OK"]

for entry in logs:
    if entry.startswith("ERROR"):
        print("Stopped on:", entry)
        break
    print("Checked:", entry)
```

**Output**

```text
Checked: OK
Checked: OK
Stopped on: ERROR: timeout
```

```python
# continue: skip blank or comment lines and keep going
lines = ["# config", "", "model=gpt-4", "timeout=30"]

for line in lines:
    if not line or line.startswith("#"):
        continue
    print("Setting:", line)
```

**Output**

```text
Setting: model=gpt-4
Setting: timeout=30
```

### Why does pass still allow the next line to run?

```python
for number in [1, 2, 3]:
    if number == 2:
        pass
    print(number)
```

**Output**

```text
1
2
3
```

With `continue` in place of `pass`, only 1 and 3 would print. With `break`, only 1 would print.

### Why does putting `i += 1` after `continue` cause an infinite loop?

- `continue` immediately jumps back to the `while` condition, **skipping every line below it** — including `i += 1`!
- Suppose you want to print only odd numbers from 1 to 6 using `while` and `continue`:

```python
# BUGGY (do not run): infinite loop!
# i = 1
# while i <= 6:
#     if i % 2 == 0:
#         continue   # jumps back to 'while i <= 6' while i is STILL 2 forever!
#     print(i)
#     i += 1

# FIXED: increment BEFORE checking 'continue' (start at 0 and check i < 6)
i = 0
while i < 6:
    i += 1
    if i % 2 == 0:
        continue
    print(i)
```

**Output**

```text
1
3
5
```

- Notice why starting at `i = 0` with `while i < 6:` and putting `i += 1` on the **very first line** inside the loop is so clean: `i` takes the values `1, 2, 3, 4, 5, 6`, and `continue` can **never** skip the increment!

### When is an intentional `while True:` loop useful?

- `while True:` creates a loop that runs until a `break` (or `return`) stops it. It is the standard pattern for retry loops, interactive menus, or guessing games where the exit check lives in the middle of the loop.

```python
guesses = [3, 9, 7]
secret = 7
index = 0

while True:
    if index >= len(guesses):
        print("No guesses left")
        break
    guess = guesses[index]
    index += 1
    if guess == secret:
        print(f"Correct! Found {secret} in {index} tries")
        break
    print(f"{guess} is wrong, try again...")
```

**Output**

```text
3 is wrong, try again...
9 is wrong, try again...
Correct! Found 7 in 3 tries
```

## 16. When does a loop run its else block?

The `else` lines up with the loop header. It runs when a `for` loop runs out of items or a `while` condition becomes false. A `break` skips it. A loop with zero iterations can still run its `else`.

In the example below, `def` gives a reusable block a name. Calling `find_negative(...)` supplies a list for `numbers`. Functions are covered in Chapter 15.

```python
def find_negative(numbers):
    for num in numbers:
        if num < 0:
            print(f"Found negative number: {num}")
            break
    else:
        print("All numbers are non-negative!")

find_negative([4, 8, -2, 10])
find_negative([4, 8, 12, 10])
```

**Output**

```text
Found negative number: -2
All numbers are non-negative!
```

- When `-2` triggers `break`, Python skips the `else` block. When the loop finishes every item with no `break`, the `else` block runs.

```python
remaining = 2
while remaining > 0:
    remaining -= 1
else:
    print("Finished counting")
```

**Output**

```text
Finished counting
```

## 17. Getting a position and a value with enumerate()

`enumerate` supplies pairs. The first name receives a counter and the second receives the item. Counting begins at zero unless you choose a different start.

```python
models = ["gpt-4", "claude-3", "gemini"]

for rank, model in enumerate(models, start=1):
    print(f"{rank}. {model}")
```

**Output**

```text
1. gpt-4
2. claude-3
3. gemini
```

Starting at 1 changes the displayed numbering. The first item still has index 0. Numbering the list does not sort it.

## 18. Pairing collections with zip()

`zip` takes one item from each collection to make a pair or group. Each turn below unpacks one pair into two names.

```python
names = ["Ana", "Ravi"]
scores = [85, 92]
for name, score in zip(names, scores):
    print(name, score)
```

**Output**

```text
Ana 85
Ravi 92
```

### How do I number groups of three values?

The outer pair contains a number and a group. The inner parentheses give names to the three items in the group. All model scores here are fictional.

```python
models = ["gpt-4", "claude-3", "gemini"]
scores = [0.92, 0.95, 0.91]
providers = ["OpenAI", "Anthropic", "Google"]

for rank, (model, score, provider) in enumerate(zip(models, scores, providers), start=1):
    print(f"{rank}. {model} ({provider}) -> {score}")

score_map = dict(zip(models, scores))
print(score_map)
```

**Output**

```text
1. gpt-4 (OpenAI) -> 0.92
2. claude-3 (Anthropic) -> 0.95
3. gemini (Google) -> 0.91
{'gpt-4': 0.92, 'claude-3': 0.95, 'gemini': 0.91}
```

- **Unequal-length trap:** By default, `zip()` silently stops at the **shortest** list and drops extra items! Pass `strict=True` when the lists *must* be the same length so Python raises a `ValueError` instead of silently losing data:

```python
names = ["Ana", "Ravi", "Sam"]
grades = [90, 85]  # missing Sam's grade!

print(list(zip(names, grades)))  # [('Ana', 90), ('Ravi', 85)] — Sam silently dropped!

try:
    list(zip(names, grades, strict=True))
except ValueError as err:
    print("Caught mismatch:", err)
```

**Output**

```text
[('Ana', 90), ('Ravi', 85)]
Caught mismatch: zip() argument 2 is shorter than argument 1
```

`strict=True` is available in Python 3.10 and later. A mismatch is detected as the pairs are read. The example uses `try` to run the conversion and `except ValueError` to handle a mismatch.

## 19. Looping through collections

### How do I loop over dictionaries cleanly?

- Looping directly over a dictionary gives you its **keys**. Use `.items()` when you want both keys and values, and `.values()` when you only need values:

```python
config = {"model": "gpt-4", "temperature": 0.2, "max_tokens": 1000}

for key, value in config.items():
    print(f"{key}: {value}")
```

**Output**

```text
model: gpt-4
temperature: 0.2
max_tokens: 1000
```

Lists and tuples follow their stored order. Dictionaries follow key insertion order. Sets have no guaranteed display order. To process a set of words alphabetically, use `sorted`.

```python
topics = {"loops", "functions", "lists"}
for topic in sorted(topics):
    print(topic)
```

**Output**

```text
functions
lists
loops
```

## 20. Searching with a Boolean flag

A **flag** is a variable that records whether something has happened. Start with `False` because no match has been seen yet.

```python
numbers = [8, 3, 7, 4]
target = 7

found = False
for number in numbers:
    if number == target:
        found = True
        break
print(found)  # True

i = 0
while i < len(numbers) and numbers[i] != target:
    i += 1
print(i < len(numbers))  # True
```

The first loop stops at 7. The second stops at position 2. Its length check comes first so that Python never reads beyond the list. If the target is missing, `i` reaches the length and the result is `False`. When all you need is a yes-or-no answer, `target in numbers` expresses the same question.

## 21. Recognising reusable loop patterns

### What should I keep from one turn to the next?

| Desired result | Start with | Repeated action |
| --- | --- | --- |
| Count of matches | `count = 0` | Add 1 only for a match |
| Sum | `total = 0` | Add each value |
| Product | `product = 1` | Multiply by each value |
| Selected items | `kept = []` | Append matching values |
| Changed items | `changed = []` | Append the transformed value |
| Frequency of each item | `counts = {}` | Update one key |
| Smallest or largest | First item of a nonempty list | Replace it when a better value appears |

### How can the same pattern solve two different problems?

```python
even_count = 0
for number in [3, 4, 6, 9]:
    if number % 2 == 0:
        even_count += 1
print(even_count)  # 2

vowel_count = 0
for letter in "banana":
    if letter in "aeiou":
        vowel_count += 1
print(vowel_count)  # 3
```

Only the input and the test changed. Both counters start at zero and increase by one for each match.

### Why does a product start at one?

```python
product = 1
for number in range(1, 5):
    product *= number
print(product)  # 24
```

The successive products are 1, 2, 6 and 24. This product is called the factorial of 4. Starting at zero would keep the result at zero.

### Am I selecting items or changing them?

```python
numbers = [-2, 3, 0, 5]
positives = []
squares = []
for number in numbers:
    if number > 0:
        positives.append(number)
    squares.append(number * number)

print(positives)  # [3, 5]
print(squares)    # [4, 9, 0, 25]
```

Only the first append belongs to the `if` block. The second runs once for every input. This is the difference between **filtering** and **transforming**.

### How do I track the smallest and largest values?

```python
numbers = [-8, -3, -10]
if numbers:
    smallest = largest = numbers[0]
    for number in numbers:
        if number < smallest:
            smallest = number
        if number > largest:
            largest = number
    print(smallest, largest)  # -10 -3
else:
    print("No numbers")
```

Starting the largest value at zero would give a result that never appeared in this list. The outer check protects `numbers[0]` when the input is empty. In everyday code, `min` and `max` can do the scan for you.

### How do I count each different item?

```python
counts = {}
for letter in "banana":
    counts[letter] = counts.get(letter, 0) + 1

print(counts)  # {'b': 1, 'a': 3, 'n': 2}
```

The first time a letter appears, `get` supplies zero. Later appearances start from the saved count.

### How do I save every running total?

```python
totals = []
total = 0
for number in [3, 5, 2]:
    total += number
    totals.append(total)
print(totals)  # [3, 8, 10]
```

These are **prefix sums**. Each entry adds all numbers from the start through the current position.

### How do I process one digit at a time?

```python
n = 4729
digit_sum = 0
while n > 0:
    digit_sum += n % 10
    n //= 10
print(digit_sum)  # 22
```

`% 10` reads the last digit. `//= 10` removes it from this positive number. The successive values of `n` are 4729, 472, 47, 4 and 0. For a negative input, start with `abs(n)`.

## 22. Comparing neighbours

### Why start at index 1?

The first comparison needs two items. At `i = 1`, the previous index is 0. Starting at 0 would compare the first item with the last because `numbers[-1]` reads the last value.

```python
numbers = [4, 7, 7, 2, 9]
increases = 0
for i in range(1, len(numbers)):
    if numbers[i] > numbers[i - 1]:
        increases += 1
print(increases)  # 2
```

| Index | Previous | Current | Increase? | Count |
| --- | --- | --- | --- | --- |
| 1 | 4 | 7 | Yes | 1 |
| 2 | 7 | 7 | No | 1 |
| 3 | 7 | 2 | No | 1 |
| 4 | 2 | 9 | Yes | 2 |

A list with five items has four neighbouring pairs. An empty list or a one-item list has none. In both cases this loop runs zero times.

## 23. Understanding nested loops

### How do nested loops actually execute? (The clock analogy)

- A **nested loop** is simply one loop placed inside the indented body of another loop.
- Picture an analog clock:
  - The **outer loop** is the **hour hand** (moves slowly — 1 step at a time).
  - The **inner loop** is the **minute hand** (runs **all the way from start to finish** for every single tick of the hour hand).
- If the outer loop runs `3` times and the inner loop runs `2` times, the inner body runs `3 × 2 = 6` times total.

```python
for row in range(1, 4):        # Outer loop: 1, 2, 3
    for col in range(1, 3):    # Inner loop: 1, 2 (resets every row!)
        print(f"row={row}, col={col}")
```

**Output**

```text
row=1, col=1
row=1, col=2
row=2, col=1
row=2, col=2
row=3, col=1
row=3, col=2
```

## 24. Tracing an inner loop

### Why does the column start over?

- Trace table — watch how `row` stays frozen while `col` finishes its entire cycle:

| Step | `row` (outer) | `col` (inner) | Printed |
|---|---|---|---|
| 1 | `1` | `1` | `row=1, col=1` |
| 2 | `1` | `2` | `row=1, col=2` |
| 3 | `2` | `1` | `row=2, col=1` |
| 4 | `2` | `2` | `row=2, col=2` |
| 5 | `3` | `1` | `row=3, col=1` |
| 6 | `3` | `2` | `row=3, col=2` |

Each time the outer loop supplies a row, Python reaches `for col in range(1, 3)` again. It starts a fresh traversal of 1 and 2. The row cannot advance until that inner loop finishes.

Indentation tells you how often a statement runs. A statement inside both loops runs six times here. A statement inside the outer loop but after the inner loop runs three times. A statement after both loops runs once.

## 25. Printing a different number of items per row

Here the row determines the size of the inner loop. `end=""` keeps each star on the current line. The empty `print()` starts a new line after the row.

```python
for row in range(1, 5):          # Rows 1, 2, 3, 4
    for col in range(1, row + 1): # Row 1 -> 1; Row 2 -> 1..2; Row 3 -> 1..3
        print("*", end="")
    print()                       # New line after finishing the row
```

**Output**

```text
*
**
***
****
```

For row 3, `range(1, row + 1)` becomes `range(1, 4)`, so three stars print. Across all four rows the inner body runs 1 + 2 + 3 + 4 = 10 times.

## 26. Visiting a grid and adding rows

- A single `for` loop over a list of lists gives you one whole **row** at a time. Adding an inner loop visits each individual **cell** inside that row:

```python
grid = [
    [10, 20, 30],
    [40, 50, 60],
]

total = 0
for row in grid:
    for value in row:
        total += value

print("Grid total:", total)  # Grid total: 210
```

### Where should the row total reset?

```python
grid = [[10, 20, 30], [40, 50, 60]]
grand_total = 0

for row in grid:
    row_total = 0
    for value in row:
        row_total += value
    print("Row:", row_total)
    grand_total += row_total

print("Total:", grand_total)
```

**Output**

```text
Row: 60
Row: 150
Total: 210
```

`row_total` starts fresh for each row. `grand_total` survives both rows. Indenting `grand_total += row_total` into the inner loop would add partial totals repeatedly.

## 27. Comparing each pair of positions once

- Interviews love questions like *"Find two numbers that add up to a target"* or *"Compare every pair of items."*
- If both loops start at `0`, you compare an item with itself `(0, 0)` and repeat pairs in reverse `(0, 1)` and `(1, 0)`.
- Starting the inner loop at **`i + 1`** guarantees every pair of different positions is checked **once**:

```python
models = ["gpt-4", "claude-3", "gemini", "llama"]

for i in range(len(models)):
    for j in range(i + 1, len(models)):
        print(f"{models[i]} vs {models[j]}")
```

**Output**

```text
gpt-4 vs claude-3
gpt-4 vs gemini
gpt-4 vs llama
claude-3 vs gemini
claude-3 vs llama
gemini vs llama
```

| First index `i` | Possible second indexes `j` | Pairs |
| --- | --- | --- |
| 0 | 1, 2, 3 | 3 |
| 1 | 2, 3 | 2 |
| 2 | 3 | 1 |
| 3 | None | 0 |

The last inner range is empty. The six pairs are distinct by position. Repeated values in the input can still produce identical-looking pairs.

## 28. Leaving nested loops

### Does break stop both loops?

```python
grid = [[5, 12], [3, 99], [7, 8]]
found = False

for row in grid:
    for value in row:
        if value == 99:
            found = True
            break
    if found:
        break

print(found)  # True
```

The first `break` ends the search within one row. The second exits the outer loop before the last row starts. A `continue` in the inner loop would skip only the rest of the current inner turn.

### How does return leave both loops?

`return` ends the entire function. Here `r` and `c` are the row and column indexes. If no item matches, Python reaches `return None` after both loops.

```python
def find_in_grid(grid, target):
    for r, row in enumerate(grid):
        for c, value in enumerate(row):
            if value == target:
                return (r, c)  # exits BOTH loops immediately!
    return None

matrix = [
    [5, 12, 8],
    [3, 99, 7],
    [1, 4, 6],
]

print(find_in_grid(matrix, 99))  # (1, 1)
print(find_in_grid(matrix, 42))  # None
```

## 29. How much work does a loop do?

A simple way to estimate the work is to count how often the repeated action runs. Let `n` mean the number of items. **Big O** describes how the amount of work grows as the input gets larger.

| Pattern | 4 items | 8 items | Growth |
| --- | --- | --- | --- |
| Visit each item once | 4 | 8 | `O(n)` |
| Two separate passes | 8 | 16 | `O(n)` |
| Compare every item with every item | 16 | 64 | `O(n²)` |
| Visit each distinct pair of positions once | 6 | 28 | `O(n²)` |

These counts assume the repeated action takes a fixed amount of work. Doubling the input doubles the first two counts. A full square of comparisons grows fourfold. A rectangular grid with `r` rows and `c` columns takes `r × c` visits. A nested loop's cost depends on how often its inner body actually runs.

## 30. Debugging a loop

### Why can removing an item skip the next one?

- Removing an item shifts every remaining item left by one index while the loop’s internal pointer still moves forward — causing Python to **skip** the next item!

```python
# Bug: skips "bad2" because removing "bad1" shifts "bad2" into index 0!
items = ["bad1", "bad2", "good"]
for item in items:
    if item.startswith("bad"):
        items.remove(item)
print("Buggy result:", items)

# Fix: build a new list with the items you want to keep
items = ["bad1", "bad2", "good"]
clean = []
for item in items:
    if not item.startswith("bad"):
        clean.append(item)
print("Clean result:", clean)
```

**Output**

```text
Buggy result: ['bad2', 'good']
Clean result: ['good']
```

| Gotcha | Buggy pattern | Safe fix |
|---|---|---|
| `i += 1` after `continue` | Infinite loop in `while` | Increment `i += 1` **before** `continue` |
| Changing `i` in `for` loop | `for i in range(5): i += 2` does not skip indexes | Use `range(0, 5, 2)` or a `while` loop |
| Off-by-one `range()` | `range(1, 5)` stops at `4` | Use `range(1, 6)` to include `5` |
| Mutating list while looping | `items.remove(x)` inside `for x in items:` | Build a new list or loop over `items[:]` |
| `zip()` silent truncation | `zip(a, b)` drops extras | Pass `strict=True` when lengths must match |
| Nested `break` | `break` only exits inner loop | Put in a function and `return`, or use a `found` flag |

### How do I locate the first wrong step?

Use a short input whose answer you know. Write the expected value after each turn. Print the position, current input and running answer together.

```python
total = 0
for i, number in enumerate([4, 2, 5]):
    before = total
    total += number
    print(i, number, before, total)
```

**Output**

```text
0 4 0 4
1 2 4 6
2 5 6 11
```

Read each row as index, value, old total and new total. If the third column unexpectedly returns to zero, look for a reset inside the loop. If a row is missing, inspect the range and any `continue` or `break`. Empty inputs, single items and repeated values often reveal boundary mistakes.

## 31. Retrying a simulated AI request

An **attempt** includes the first request. A **retry** is another attempt after a failure. Two retries allow up to three attempts. The strings below simulate responses locally. No network call takes place.

```python
max_retries = 2
attempt = 0
max_attempts = 1 + max_retries
success = False
responses = ["503 unavailable", "429 rate limit", "200 OK"]

while attempt < max_attempts and attempt < len(responses) and not success:
    status = responses[attempt]
    attempt += 1
    print(f"Attempt {attempt}: {status}")
    if status.startswith("200"):
        success = True

print("Succeeded:", success)
```

**Output**

```text
Attempt 1: 503 unavailable
Attempt 2: 429 rate limit
Attempt 3: 200 OK
Succeeded: True
```

The counter starts at zero because it also selects the next list item. Read the response first, then increment the counter for display. The loop stops on success, when the limit is reached or when the simulated responses run out.

## 32. Comparing models across several prompts

### How do the loops work together?

A **benchmark** compares results on the same tasks. In this simulation the outer loop picks a model, the next loop picks a prompt and the `while` loop reads attempts. Each list contains possible replies in order. `None` means a failed attempt. A score of `0.0` is valid.

To compare models fairly, include a model in the ranking only if every prompt has a score. Compare the unrounded averages with the threshold. Round only the displayed results.

```python
models = ["Model A", "Model B", "Model C"]
prompts = ["Summary", "Search"]
attempts = {
    ("Model A", "Summary"): [None, 0.92],
    ("Model A", "Search"): [0.88],
    ("Model B", "Summary"): [0.95],
    ("Model B", "Search"): [0.93],
    ("Model C", "Summary"): [None, None],
    ("Model C", "Search"): [0.91],
}

max_attempts = 2
threshold = 0.85
ranking = []
incomplete = []

for model in models:
    scores = []
    for prompt in prompts:
        replies = attempts.get((model, prompt), [])
        i = 0
        score = None
        while i < len(replies) and i < max_attempts and score is None:
            score = replies[i]
            i += 1
        if score is not None:
            scores.append(score)

    if not prompts or len(scores) != len(prompts):
        incomplete.append(model)
        continue

    average = sum(scores) / len(scores)
    ranking.append((average, model))

ranking.sort(reverse=True)
for rank, (average, model) in enumerate(ranking, start=1):
    print(f"{rank}. {model}: {average:.2f}")

for model in incomplete:
    print("Incomplete:", model)

if not ranking:
    print("No complete results")
else:
    for average, model in ranking:
        if average < threshold:
            print("Below threshold:", model)
            break
    else:
        print("All ranked models met the threshold")
```

**Output**

```text
1. Model B: 0.94
2. Model A: 0.90
Incomplete: Model C
All ranked models met the threshold
```

### Why does Model C stay out of the ranking?

| Model | Summary attempts | Search score | Decision |
| --- | --- | --- | --- |
| A | Missing, then 0.92 | 0.88 | Average 0.90 |
| B | 0.95 | 0.93 | Average 0.94 |
| C | Missing twice | 0.91 | Incomplete |

- **Once per model**, `scores = []` clears the previous model’s results.
- **Once per prompt**, `i = 0` and `score = None` start a fresh attempt sequence. A missing dictionary entry supplies an empty list.
- **Once per attempt**, the program reads one reply and moves the index forward.
- **After all prompts**, the length check keeps incomplete models out of the average. Empty prompt lists cannot cause division by zero.
- **After all models**, sorting puts the largest average first because the average comes first in each tuple. The last `else` belongs to the `for` loop. It runs only if the search for a low score finishes without a `break`.

The same decision about variable placement appears throughout this chapter. Keep a value outside a loop when it must survive every turn. Put it inside when each turn needs a fresh start.
