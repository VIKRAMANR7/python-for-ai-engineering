# Python operators

## 1. Operators and operands

- Suppose your AI app charges \$0.002 per 1,000 tokens, and a user sends 2,500 tokens with a \$0.01 budget. You need to calculate the cost, compare it to the budget, and check whether the request is allowed.
- An **operator** is a symbol (like `+`, `<=`, `==`) or keyword (like `and`, `in`, `is`) that performs an operation on values. The values it works on are called **operands**.

```python
tokens = 2500
cost = (tokens / 1000) * 0.002
budget = 0.01
is_active = True

within_budget = cost <= budget
can_run = is_active and within_budget

print(cost)           # 0.005
print(within_budget)  # True
print(can_run)        # True
```

A **token** is a piece of text a model processes. These prices are made up. Here, 2,500 tokens cost half a cent, so the active user can afford the request.

In `tokens / 1000`, the slash is the operator. The values on either side are its operands. An **expression** is code that produces a value.

```python
x = 10
print(-x)     # -10
print(+x)     # 10
print(x - 3)  # 7
```

A **unary** operator works on one value, as in `-x`. A **binary** operator works on two, as in `x - 3`.

## 2. Seven useful groups of operators

| Group | What it does | Example |
| --- | --- | --- |
| Arithmetic | Calculates a value | `5 + 2` |
| Assignment | Stores or updates a value | `count += 1` |
| Comparison | Compares values | `score >= 80` |
| Logical | Combines or reverses conditions | `ready and active` |
| Membership | Checks whether something is present | `"id" in record` |
| Identity | Checks whether two references point to the same object | `reply is None` |
| Bitwise | Works with binary digits | `5 & 3` |

Run each code block separately. The comments starting with `#` explain the results.

## 3. Arithmetic operators

### What math operators does Python give me?

```python
a = 10
b = 3

print(a + b)   # 13
print(a - b)   # 7
print(a * b)   # 30
print(a / b)   # 3.3333333333333335
print(a // b)  # 3
print(a % b)   # 1
print(2 ** 8)  # 256
```

| Operator | Name | Example | Result |
| --- | --- | --- | --- |
| `+` | Addition | `10 + 3` | `13` |
| `-` | Subtraction | `10 - 3` | `7` |
| `*` | Multiplication | `10 * 3` | `30` |
| `/` | Division | `10 / 3` | `3.3333333333333335` (always `float`) |
| `//` | Floor division | `10 // 3` | `3` (rounds down) |
| `%` | Modulo (remainder) | `10 % 3` | `1` |
| `**` | Exponentiation (power) | `2 ** 8` | `256` |

- Dividing by zero with `/`, `//`, or `%` raises `ZeroDivisionError`.

### What is the difference between `/`, `//`, and `%`?

- For two integers, regular division `/` **always returns a `float`**, even when the numbers divide evenly.
- Floor division `//` divides and rounds **down** to the nearest whole number. Modulo `%` returns the **remainder** left over.

```python
print(10 / 2)   # 5.0
print(10 // 2)  # 5
print(17 // 5)  # 3
print(17 % 5)   # 2

# divmod() gives both quotient and remainder at once
quotient, remainder = divmod(17, 5)
print(quotient, remainder)  # 3 2
```

### How can I check for even numbers or cycle through a list?

An even number leaves a remainder of zero when divided by two. With a list of three items, dividing the position by three gives a remainder of 0, 1 or 2. That takes us back to the start after the last item.

```python
print(14 % 2 == 0)  # True
names = ["A", "B", "C"]
for i in range(5):
    print(names[i % len(names)])
```

**Output**

```text
True
A
B
C
A
B
```

### What happens when a number is negative?

- Watch out when using `//` with **negative numbers**. Floor division rounds **down** toward negative infinity, not toward zero:

```python
print(7 // 2)   # 3
print(-7 // 2)  # -4
print(-7 % 2)   # 1
```

- `-7 / 2` is `-3.5`, and rounding **down** from `-3.5` lands on `-4` (not `-3`). For integers with a nonzero divisor, `(a // b) * b + (a % b) == a`, so `(-4) * 2 + 1 == -7`.

### Why does `-2 ** 2` give `-4` instead of `4`?

```python
print(-2 ** 2)    # -4
print((-2) ** 2)  # 4
print(2 ** 3 ** 2)    # 512
print((2 ** 3) ** 2)  # 64
```

- The power operator `**` runs **before** the minus sign in front of `2`, so Python reads `-2 ** 2` as `-(2 ** 2)`. Put parentheses around `(-2)` whenever you want to raise a negative number to a power.
- Stacked powers evaluate from **right to left**: `2 ** 3 ** 2` means `2 ** (3 ** 2)`, which is `2 ** 9 = 512`.

### Why does `0.1 + 0.2 == 0.3` return `False`?

```python
import math

print(0.1 + 0.2)                      # 0.30000000000000004
print(0.1 + 0.2 == 0.3)               # False
print(math.isclose(0.1 + 0.2, 0.3))   # True
```

- Computers store `float` values in binary, where numbers like `0.1` and `0.2` cannot be represented with infinite precision.
- Use `math.isclose(a, b)` when comparing floats, or use `Decimal` from the `decimal` module when exact decimal arithmetic (like money) matters.

### How do `+` and `*` work on strings and lists?

- On strings and lists, `+` joins two items of the **same type**, and `*` repeats them.

```python
print("AI" + " " + "Lab")  # AI Lab
print("ha" * 3)            # hahaha
print([1, 2] + [3, 4])     # [1, 2, 3, 4]
print([0] * 4)             # [0, 0, 0, 0]

try:
    print("Score: " + 95)
except TypeError:
    print("Cannot add a string and an integer directly.")
```

**Output**

```text
AI Lab
hahaha
[1, 2, 3, 4]
[0, 0, 0, 0]
Cannot add a string and an integer directly.
```

## 4. Assignment operators

### What is the difference between `=` and `==`?

```python
score = 85          # assigns 85 to score
print(score == 85)  # True
print(score == 90)  # False
```

- Single `=` **stores** a value in a variable. Double `==` **compares** two values and returns `True` or `False`.

### How do compound assignment shortcuts work?

- Instead of writing `count = count + 1`, Python lets you combine an operator with `=`.

```python
count = 0
count += 1
count += 4
print(count)  # 5

total = 100
total -= 25
print(total)  # 75

limit = 10
limit *= 2
print(limit)  # 20

limit //= 3
print(limit)  # 6
```

| Shortcut | For a numeric variable |
| --- | --- |
| `x += 5` | `x = x + 5` |
| `x -= 5` | `x = x - 5` |
| `x *= 2` | `x = x * 2` |
| `x /= 2` | `x = x / 2` |
| `x //= 2` | `x = x // 2` |
| `x %= 2` | `x = x % 2` |
| `x **= 2` | `x = x ** 2` |

- Python does not have `++` or `--` operators (unlike C or JavaScript). Always write `count += 1` or `count -= 1`.

### Why does `+=` behave differently on lists than on tuples?

```python
# Immutable (int, str, tuple): += assigns the result back to the name
a = (1, 2)
alias_a = a
a += (3,)
print(a, alias_a)  # (1, 2, 3) (1, 2)

# Mutable (list): += modifies the SAME list in place
b = [1, 2]
alias_b = b
b += [3]
print(b, alias_b)  # [1, 2, 3] [1, 2, 3]
```

- On a list, `b += [3]` edits the existing list in place, so `alias_b` sees the change too. On a tuple, `a += (3,)` creates a new tuple and points `a` to it, leaving `alias_a` untouched.

### What changes if I replace `+=` with `+`?

```python
a = [1, 2]
b = a
a += [3]
print(a, b)  # [1, 2, 3] [1, 2, 3]

a = [1, 2]
b = a
a = a + [3]
print(a, b)  # [1, 2, 3] [1, 2]
```

In the first example, both names see the change to the original list. In the second, `+` makes a new list and only `a` points to it.

### How can I assign several values at once?

```python
name, score = "Asha", 85
print(name, score)  # Asha 85

a = b = []
a.append(10)
print(b)  # [10]

a, b = [], []
a.append(10)
print(b)  # []
```

The first line pairs each name with a value. Chaining `a = b = []` creates one list shared by two names. Writing two separate pairs of brackets creates two independent lists.

## 5. Comparison operators

### How do I compare two values?

```python
score = 85

print(score == 85)   # True
print(score != 90)   # True
print(score > 80)    # True
print(score >= 85)   # True
print(score < 100)   # True
print(score <= 80)   # False
```

| Operator | Meaning | Example | Result |
| --- | --- | --- | --- |
| `==` | Equal to | `5 == 5` | `True` |
| `!=` | Not equal to | `5 != 3` | `True` |
| `>` | Greater than | `5 > 3` | `True` |
| `<` | Less than | `5 < 3` | `False` |
| `>=` | Greater than or equal to | `5 >= 5` | `True` |
| `<=` | Less than or equal to | `3 <= 5` | `True` |

### Can I chain comparisons like `0 <= score <= 1`?

- Yes! Python lets you chain comparisons just like in math.

```python
score = 0.85

print(0.0 <= score <= 1.0)    # True
print(0.70 <= score < 0.90)   # True
print(1 < 2 < 3 < 4)          # True
print(10 == 10 == 10)         # True
```

- Python evaluates `0.0 <= score <= 1.0` as `(0.0 <= score) and (score <= 1.0)`, while only evaluating `score` once.
- Avoid confusing chains like `a != b != c`, which checks `a != b` and `b != c` — it does **not** check whether `a != c`!

### Why does `"10" < "2"` return `True` — and what happens if I compare a string with a number?

```python
print("10" < "2")    # True
print(10 < 2)        # False
print(10 == "10")    # False
print(5 == 5.0)      # True
print(1 == True)     # True

try:
    print("10" < 2)
except TypeError:
    print("Cannot order a string and an integer.")
```

**Output**

```text
True
False
False
True
True
Cannot order a string and an integer.
```

- Strings are compared character by character (Unicode code point order): `"1"` comes before `"2"`, so `"10" < "2"` is `True`. Convert text to `int` or `float` before doing numeric comparisons.

### Can values of different types be equal?

```python
print(5 == 5.0)    # True
print(1 == True)   # True
print(0 == False)  # True
print("5" == 5)    # False
```

Python compares these numbers by value. Booleans behave like 1 and 0 in numeric comparisons. Python leaves the text `"5"` as text unless you convert it. Ordering incompatible values such as `"5" < 6` raises `TypeError`.

## 6. Logical operators (`and`, `or`, `not`)

### How do I combine conditions with `and`, `or`, and `not`?

```python
age = 25
has_id = True
is_admin = False
is_premium = True
is_logged_in = False

print(age >= 18 and has_id)     # True
print(is_admin or is_premium)   # True
print(not is_logged_in)         # True
```

| Expression | When is it `True`? | Example | Result |
| --- | --- | --- | --- |
| `a and b` | Only when **both** are true | `True and False` | `False` |
| `a or b` | When **at least one** is true | `True or False` | `True` |
| `not a` | Flips `True` to `False` and vice versa | `not False` | `True` |

## 7. Truthy and falsy values

A condition can use a value directly. **Truthy** means the condition passes. **Falsy** means it fails. Zero, `None`, `False` and empty collections are falsy.

```python
print(bool([]))       # False
print(bool([0]))      # True
print(bool({}))       # False
print(bool("False"))  # True
```

The list `[0]` contains one item. The string `"False"` contains five characters. Both are nonempty.

## 8. Short-circuit evaluation

### What is short-circuit evaluation — and why does it prevent crashes?

- Python evaluates `and` and `or` from **left to right** and stops as soon as the final answer is already known.
- For `a and b`: if `a` is false, Python **never evaluates `b`**.
- For `a or b`: if `a` is true, Python **never evaluates `b`**.

```python
scores = []
if scores and scores[0] > 0.8:
    print("Strong start")
else:
    print("No strong first score")

count = 0
total = 100
if count != 0 and total / count > 10:
    print("High average")
else:
    print("No high average to report")
```

**Output**

```text
No strong first score
No high average to report
```

- Because `scores` is empty (falsy) and `count != 0` is `False`, Python stops before `scores[0]` and `total / count`, preventing `IndexError` and `ZeroDivisionError`.

### Why do `and` and `or` sometimes return a value instead of `True` or `False`?

- In Python, `and` and `or` actually return **one of their operands**, not strictly a boolean:
  - `a or b` returns `a` if `a` is truthy; otherwise it returns `b`.
  - `a and b` returns `a` if `a` is falsy; otherwise it returns `b`.

```python
print("" or "Guest")         # Guest
print("Ana" or "Guest")      # Ana
print("Ana" and "Verified")  # Verified
print(0 and "Verified")      # 0
```

## 9. How do `in` and `not in` work across different collections?

```python
print("rag" in "building a rag app")       # True
print("py" not in "javascript")            # True
print("gemini" in ["gpt-4", "gemini"])     # True
print("ai" in {"ai", "ml", "rag"})         # True

config = {"model": "gemini", "tokens": 500}
print("model" in config)                   # True
print("gemini" in config)                  # False
print("gemini" in config.values())           # True
print(("tokens", 500) in config.items())     # True
```

- On a **string**, `in` checks for a substring (case-sensitive).
- On a **list**, **tuple**, or **set**, `in` checks for an exact element.
- On a **dictionary**, `in` checks **keys only**, not values.
- Membership checks on sets and dictionary keys are fast (`O(1)` average), whereas checking a list or tuple scans item by item (`O(n)`).

## 10. What is the difference between `==` and `is`?

- `==` asks: **do these two objects have the same value?**
- `is` asks: **are these two names pointing to the exact same object in memory?**

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b)  # True
print(a is b)  # False
print(a is c)  # True
```

- Even though `a` and `b` hold identical numbers, they are two separate lists in memory, so `a is b` is `False`.
- **Golden rule:**
  - Use `is None` and `is not None` when checking for `None` (there is only one `None` object in Python).
  - Use `==` and `!=` for value comparisons. Two equal numbers or strings need not be the same object.

```python
reply = None
print(reply is None)      # True
print(reply is not None)  # False
```

## 11. Bitwise operators

A **bit** is a binary digit, either 0 or 1. Write 5 as `101` and 3 as `011`. The extra zero lines up the digits. Read each column separately for the first three operations.

| Operator | Rule | Example | Result |
| --- | --- | --- | --- |
| `&` | Keep a 1 where both digits are 1 | `5 & 3` | `001` = 1 |
| `\|` | Keep a 1 where either digit is 1 | `5 \| 3` | `111` = 7 |
| `^` | Keep a 1 where the digits differ | `5 ^ 3` | `110` = 6 |
| `~` | Flip the bits. For integers this gives `-(x + 1)` | `~5` | -6 |
| `<<` | Move bits left one place to double the number | `5 << 1` | 10 |
| `>>` | Move bits right one place to floor-divide by two | `5 >> 1` | 2 |

### How are these different from logical operators?

```python
print(5 and 3)  # 3
print(5 & 3)    # 1
print(5 or 3)   # 5
print(5 | 3)    # 7
```

Both numbers are truthy. So `and` reaches the second value and `or` stops at the first. The bitwise operators combine the binary digits and evaluate both sides. Use `and` or `or` when a condition must protect a later calculation.

You can also update an integer with `&=`, `|=`, `^=`, `<<=` and `>>=`.

```python
n = 5
n <<= 1
print(n)  # 10
```

## 12. Choosing a value with a conditional expression

Read `a if condition else b` as “choose a when the condition is true, otherwise choose b.” Only the chosen part runs.

```python
score = 85
if score >= 50:
    result = "Pass"
else:
    result = "Fail"

print(result)  # Pass
result = "Pass" if score >= 50 else "Fail"
print(result)  # Pass
```

### How do I keep zero as a valid setting?

```python
temperature = 0.0
print(temperature or 0.7)  # 0.7
effective_temp = 0.7 if temperature is None else temperature
print(effective_temp)      # 0.0
```

Here only `None` means the setting is missing. Checking explicitly keeps the user's zero.

## 13. What is the walrus operator (`:=`) and when is it useful?

- The **walrus operator** `:=` assigns a value to a variable **inside** an expression, so you don’t have to compute it twice.

```python
raw_input = "  What is RAG?  "

# Without walrus: compute first, then check
cleaned = raw_input.strip()
if cleaned:
    print("Prompt:", cleaned)

# With walrus: assign and check in one line
if prompt := raw_input.strip():
    print("Prompt:", prompt)
```

**Output**

```text
Prompt: What is RAG?
Prompt: What is RAG?
```

Both versions remove the surrounding spaces once. The second saves the result and checks it in the same line. If the text contains only spaces, the cleaned string is empty and the block is skipped.

## 14. Precedence, grouping and evaluation order

**Precedence** tells you which operators bind more tightly. Read the following groups from highest to lowest. Parentheses let you choose the grouping yourself.

| Operators | Meaning |
| --- | --- |
| `**` | Powers |
| `+x`, `-x`, `~x` | Signs and bitwise inversion |
| `*`, `/`, `//`, `%` | Multiplication, division and remainder |
| `+`, `-` | Addition and subtraction |
| `<<`, `>>` | Shifts |
| `&` | Bitwise AND |
| `^` | Bitwise XOR |
| `\|` | Bitwise OR |
| `==`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `not in`, `is`, `is not` | Comparisons, membership and identity |
| `not` | Logical reversal |
| `and` | Logical AND |
| `or` | Logical OR |
| `if ... else` | Conditional expression |
| `:=` | Assignment expression |

A minus sign on the right of a power belongs to the exponent. For example, `2 ** -2` means `2 ** (-2)` and gives `0.25`.

### How are operators with equal priority grouped?

**Associativity** describes which way a sequence groups. Subtraction groups from the left. Powers group from the right.

```python
print(20 - 5 - 3)  # 12, like (20 - 5) - 3
print(2 ** 3 ** 2)  # 512, like 2 ** (3 ** 2)
```

```python
print(2 + 3 * 4)                # 14
print((2 + 3) * 4)              # 20
print(True or False and False)  # True
print((True or False) and False)  # False
print(not False and False)      # False
```

Python groups `True or False and False` as `True or (False and False)`. It reads the first `True` and skips the entire right side. **Evaluation order** describes what Python actually runs. Grouping alone cannot tell you which parts will be skipped.

## 15. Collection and path operators

### What do `|`, `&`, `-`, `^`, and `/` do outside regular math?

- Python reuses several operator symbols on other built-in types where they read naturally:

```python
from pathlib import Path

# 1. Sets: union, intersection, difference, symmetric difference
a = {"python", "ai"}
b = {"ai", "rag"}
print(sorted(a | b))  # ['ai', 'python', 'rag']
print(a & b)          # {'ai'}
print(a - b)          # {'python'}
print(sorted(a ^ b))  # ['python', 'rag']

# 2. Dictionaries: merge into a new dict (Python 3.9+)
defaults = {"temperature": 0.7, "max_tokens": 500}
custom = {"temperature": 0.2}
print(defaults | custom)  # {'temperature': 0.2, 'max_tokens': 500}

# 3. pathlib.Path: join file paths safely across OSes
file_path = Path("data") / "prompts" / "system.txt"
print(file_path.as_posix())  # data/prompts/system.txt
```

When a dictionary key appears twice, the value on the right wins. Here `custom` replaces the temperature and leaves the token limit alone. The merge creates a new dictionary. The path example builds a path without creating a file.

### How do comparisons work with collections?

```python
print([1, 9] < [2, 0])        # True
print((3, 4) < (3, 5))        # True
print({"ai"} < {"ai", "ml"})  # True
print({1} < {2, 3})           # False
```

Lists and tuples compare matching positions until they find a difference. If one is a matching prefix, the shorter one comes first. For sets, `a < b` means every item in `a` belongs to `b` and `b` has at least one extra item. Use `<=` to allow equal sets.

## 16. Common mistakes

### Why did changing one row change every row?

```python
rows = [[0] * 2] * 3
rows[0][0] = 1
print(rows)  # [[1, 0], [1, 0], [1, 0]]

rows = [[0] * 2 for _ in range(3)]
rows[0][0] = 1
print(rows)  # [[1, 0], [0, 0], [0, 0]]
```

The first version repeats a reference to one inner list. The second builds a fresh list on every pass. The underscore means we do not need the loop number.

### Why does `if role == "admin" or "editor":` always run?

- This is one of the most common beginner bugs in Python.

```python
role = "guest"

# Bug: Python reads this as (role == "admin") or ("editor")
# A non-empty string like "editor" is ALWAYS truthy!
if role == "admin" or "editor":
    print("Bug: let guest in!")

# Fix 1: repeat the comparison
if role == "admin" or role == "editor":
    print("Allowed (Fix 1)")

# Fix 2: use 'in' (cleaner and scales to more roles)
if role in ("admin", "editor"):
    print("Allowed (Fix 2)")
else:
    print("Access denied for guest")
```

**Output**

```text
Bug: let guest in!
Access denied for guest
```

## 17. Using operators in AI applications

In these examples, a function defined with `def` groups steps under a name. Calling it supplies values for the names in parentheses. A `return` statement sends the result back and ends the call.

### How do I count full and partial batches?

- When sending documents to an embedding model in fixed-size batches, regular division gives a float like `2.3`. To round **up** to the number of batches needed without importing `math.ceil`, use `(total + batch_size - 1) // batch_size`.

```python
total_docs = 23
batch_size = 10

full_batches = total_docs // batch_size
leftover_docs = total_docs % batch_size
total_batches = (total_docs + batch_size - 1) // batch_size

print(full_batches)   # 2
print(leftover_docs)  # 3
print(total_batches)  # 3
```

### How do I route a response by confidence score?

- These example thresholds are rules chosen for this app. The function expects a numeric score.

```python
def route_answer(confidence):
    if not (0.0 <= confidence <= 1.0):
        return "invalid score"
    if confidence >= 0.90:
        return "auto-approve"
    if 0.70 <= confidence < 0.90:
        return "human review"
    return "reject"

print(route_answer(0.94))   # auto-approve
print(route_answer(0.78))   # human review
print(route_answer(0.45))   # reject
print(route_answer(1.20))   # invalid score
```

### How do I cap retries and check tool permissions?

Here `attempt` counts attempts already used. With a limit of three, the allowed counts are 0, 1 and 2. The calling code must increase the count after each attempt.

```python
allowed_tools = {"search_docs", "calculator"}
blocked_tools = {"delete_files"}

def can_invoke(tool_name, attempt, max_attempts):
    within_limit = 0 <= attempt < max_attempts
    permitted = tool_name in allowed_tools and tool_name not in blocked_tools
    return within_limit and permitted

print(can_invoke("search_docs", 1, 3))   # True
print(can_invoke("search_docs", 3, 3))   # False
print(can_invoke("delete_files", 0, 3))  # False
print(can_invoke("send_email", 0, 3))    # False
```

## 18. Putting it together

### Can this request go ahead?

Use the same fictional price as the opening example. A document count tells us how many batches to prepare. A separate token count tells us the estimated input cost. This example assumes all tokens are charged at one rate.

The function below expects a model name as text, positive whole counts and a budget in dollars. Each early `return` stops the function when a check fails. The caller supplies the estimated token count.

```python
from decimal import Decimal

rates = {"fast": Decimal("0.002"), "pro": Decimal("0.005")}

def check_request(prompt, model, tokens, documents, batch_size, budget):
    if not isinstance(prompt, str) or not prompt.strip():
        return "Enter a prompt."

    if model not in rates:
        return "Unknown model."

    for count in (tokens, documents, batch_size):
        if type(count) is not int or count <= 0:
            return "Use positive whole numbers for all counts."

    if type(budget) not in (int, float, Decimal):
        return "Invalid budget."

    budget = Decimal(str(budget))
    if not budget.is_finite() or budget < 0:
        return "Invalid budget."

    cost = rates[model] * tokens / 1000
    if cost > budget:
        return "Over budget."

    batches = (documents + batch_size - 1) // batch_size
    remainder = documents % batch_size
    last_size = batch_size if remainder == 0 else remainder

    return f"{batches} batches, {last_size} in the last batch, cost ${cost:.6f}"

print(check_request("Summarise", "fast", 2500, 25, 10, 0.01))
print(check_request("Summarise", "pro", 2500, 25, 10, 0.01))
print(check_request("Summarise", "fast", 2500, 20, 10, 0.005))
print(check_request("Summarise", "fast", 2500, 20, 10, float("nan")))
```

**Output**

```text
3 batches, 5 in the last batch, cost $0.005000
Over budget.
2 batches, 10 in the last batch, cost $0.005000
Invalid budget.
```

- **Prompt.** If the value is missing or is another type, `or` skips `.strip()`. Removing spaces also catches a blank prompt.
- **Budget.** `Decimal` reads the price from text. Its `is_finite()` method rejects NaN and infinity. Compare the cost before formatting it for display. The third request passes because the cost exactly matches the budget.
- **Batches.** With 25 documents, two groups hold ten each and five remain. With 20 documents, the remainder is zero because the last group is full.
