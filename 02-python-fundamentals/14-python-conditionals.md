# Python conditionals

## 1. What is a condition?

A **condition** is a test Python uses to make a decision. Suppose an app sends an answer for review when its score is below 0.90. You can check the condition before writing an `if` statement.

```python
score = 0.85
print(score < 0.90)   # True
print(score >= 0.90)  # False
```

A **conditional statement** uses the result to choose which lines to run. Each possible path is called a **branch**. The thresholds in this lesson are examples of rules an app might use.

Run each Python block separately. A comment starting with `#` explains the code or shows the expected result.

## 2. The if statement

### What happens when a condition is true?

Write `if`, the condition and a colon. Indent the statements that belong together by four spaces. These statements form a **block**. Here a token is a small piece of text a model processes.

```python
tokens_used = 4200
limit = 4000

if tokens_used > limit:
    print("Warning: prompt exceeded token limit")

print("Check finished")
```

**Output**

```text
Warning: prompt exceeded token limit
Check finished
```

- Change `tokens_used` to `1500` and the warning disappears, while `"Check finished"` still prints because it is not indented under `if`:

```python
tokens_used = 1500
limit = 4000

if tokens_used > limit:
    print("Warning: prompt exceeded token limit")

print("Check finished")
```

**Output**

```text
Check finished
```

## 3. Indentation and execution order

### Which lines will Python skip?

```python
age = 15

if age >= 18:
    print("Eligible")

print("Check finished")
```

**Output**

```text
Check finished
```

The last line starts at the left margin. It runs even when the test fails. Now move it inside the block.

```python
age = 15

if age >= 18:
    print("Eligible")
    print("Check finished")
```

This version prints nothing. The same false condition skips both lines. A missing colon causes a `SyntaxError`. Leaving the block unindented causes an `IndentationError`. Use four spaces consistently to keep the structure visible.

## 4. Choosing between two paths

### How do I handle both yes and no with `if` and `else`?

- Add `else:` when you always want **exactly one** of two branches to run. `else` never takes a condition — it catches everything the `if` did not.

```python
response = {"content": "Hello!", "tokens": 10}

if "content" in response:
    print(f"Got a response: {response['content']}")
else:
    print("No content in response")
```

**Output**

```text
Got a response: Hello!
```

This checks whether the dictionary contains the key `"content"`. A key can exist even when its value is empty. Section 15 shows how to handle that distinction.

## 5. Choosing among several paths

### How do I choose between three or more paths with `elif`?

- Chain as many `elif` branches as you need between `if` and `else`. Python checks them from top to bottom, runs the **first** one that is `True`, and skips the rest.

```python
score = 0.73

if score >= 0.90:
    print("High confidence — auto approve")
elif score >= 0.70:
    print("Medium confidence — needs review")
else:
    print("Low confidence — reject")
```

**Output**

```text
Medium confidence — needs review
```

Read `elif` as “otherwise, if”. Once Python takes a branch, it skips the remaining branches in that chain. The final `else` is optional and takes no condition.

### How can I reuse the same decision?

A **function** gives a block of code a name. Here `def` defines the function, `age` receives the number you supply, and `return` ends that call and sends back a result. For example, `print(classify_age(8))` displays the result for age 8. The age groups below are sample labels.

```python
def classify_age(age):
    if age < 0:
        return "Invalid age"
    elif age < 13:
        return "Child"
    elif age < 20:
        return "Teen"
    elif age < 60:
        return "Adult"
    else:
        return "Senior"

print(classify_age(8))   # Child
print(classify_age(16))  # Teen
print(classify_age(35))  # Adult
print(classify_age(68))  # Senior
print(classify_age(-2))  # Invalid age
```

## 6. Independent checks and exclusive choices

### What is the difference between `elif` and multiple separate `if` statements?

- This is one of the most important distinctions in control flow:
  - Use `if / elif / else` when the branches are **mutually exclusive** (at most **one** path should run, such as picking a single grade or routing a request).
  - Use **separate `if` statements** when the checks are **independent** (more than one can be `True` at the same time, such as collecting all validation errors on a form).

```python
# Separate if statements: every true check runs
prompt = "   "
max_tokens = -10
errors = []

if not prompt.strip():
    errors.append("Prompt cannot be empty")
if max_tokens <= 0:
    errors.append("max_tokens must be positive")

print(errors)  # ['Prompt cannot be empty', 'max_tokens must be positive']
```

- If you had used `elif` for the second check above, Python would have stopped after the first error and silently missed `max_tokens <= 0`.
- Conversely, using separate `if` statements for grades or categories causes multiple branches to fire for the same input:

```python
score = 95

# Wrong: separate if statements trigger multiple labels
if score >= 90:
    print("A")
if score >= 80:
    print("B")
```

**Output**

```text
A
B
```

Use separate checks to collect every error. Use one `if / elif / else` chain to assign just one grade.

## 7. Branch order and boundaries

### Why does the order of `if` and `elif` branches matter?

- Because Python stops at the **first** matching branch, putting a broader condition ahead of a narrower one makes the narrower branch **unreachable dead code**.

```python
# Bug: score >= 0.70 catches 0.95 before score >= 0.90 is ever checked
score = 0.95

if score >= 0.70:
    label = "Medium"
elif score >= 0.90:
    label = "High"
else:
    label = "Low"

print(label)  # Medium (the ordering bug)
```

- Fix it by checking the **most restrictive** (highest or narrowest) condition first:

```python
score = 0.95

if score >= 0.90:
    label = "High"
elif score >= 0.70:
    label = "Medium"
else:
    label = "Low"

print(label)  # High
```

### What happens exactly at a cutoff?

The symbol `<=` includes the boundary. The symbol `<` excludes it. A **chained comparison** such as `0.70 <= score < 0.90` checks both ends of a range.

```python
def classify(score):
    if not 0 <= score <= 1:
        return "Invalid"
    if score >= 0.90:
        return "High"
    if score >= 0.70:
        return "Medium"
    return "Low"

print(classify(0.699))  # Low
print(classify(0.70))   # Medium
print(classify(0.899))  # Medium
print(classify(0.90))   # High
print(classify(1.0))    # High
print(classify(1.01))   # Invalid
```

Here we expect a numeric score. Each `return` ends the call. By the time Python reaches the second cutoff, scores of 0.90 and above have already returned. Check just below, exactly at and just above a cutoff to catch gaps and overlaps.

## 8. Nested conditions

### Which if does an else belong to?

A **nested condition** is a decision inside another decision. Align `else` with the `if` it belongs to.

```python
logged_in = True
is_admin = False

if logged_in:
    if is_admin:
        print("Admin dashboard")
    else:
        print("User dashboard")
```

**Output**

```text
User dashboard
```

Now move the `else` to the left.

```python
logged_in = True
is_admin = False

if logged_in:
    if is_admin:
        print("Admin dashboard")
else:
    print("Please sign in")
```

This prints nothing. The user is signed in, so Python skips the outer `else`. The inner condition fails and has no fallback.

## 9. Leaving a block empty with pass

### What does `pass` do inside an `if` block?

- Python requires at least one indented statement inside every `if`, `elif`, or `else` block. Leaving it empty raises `IndentationError`.
- `pass` is a do-nothing placeholder you can use while sketching out branches you plan to fill in later.

```python
status = "pending"

if status == "pending":
    pass  # No action while pending
elif status == "done":
    print("Completed")
```

`pass` does nothing. Execution continues with the next statement. A comment alone cannot fill an otherwise empty block. Use `pass` temporarily while drafting code.

## 10. Combining conditions

### How do I combine conditions with `and`, `or`, and `not`?

- `and` requires **both** conditions to be `True`.
- `or` requires **at least one** condition to be `True`.
- `not` flips `True` to `False` and `False` to `True`.

```python
is_verified = True
has_credits = True
is_admin = False

if (is_verified and has_credits) or is_admin:
    print("Request allowed")
else:
    print("Request blocked")
```

**Output**

```text
Request allowed
```

### How do I reverse a combined condition?

To deny access when either requirement is missing, you can write the rule in two equivalent ways.

```python
signed_in = True
has_permission = False

print(not (signed_in and has_permission))  # True
print(not signed_in or not has_permission)  # True
```

These two patterns are called **De Morgan’s laws**.

| Original test | Equivalent test |
| --- | --- |
| `not (a and b)` | `not a or not b` |
| `not (a or b)` | `not a and not b` |

## 11. Short-circuit evaluation

### Does Python check every condition?

**Precedence** determines grouping. Among these three operators, `not` binds most tightly, then `and`, then `or`. Python groups `a or b and c` as `a or (b and c)`.

Python starts with the left side. A truthy left side settles `or`. A falsy left side settles `and`. Skipping the unnecessary part is called **short-circuiting**. Truthy means a value passes an `if` test, and falsy means it fails.

```python
print(True or (10 / 0))  # True
print(False and (10 / 0))  # False
```

Neither division runs. Parentheses show how the parts fit together, but Python can still skip a whole group. Here is a practical example.

```python
user = None

# Safe: because 'user is not None' is False, Python never runs user["role"]
if user is not None and user["role"] == "admin":
    print("Admin access")
else:
    print("Standard access")
```

**Output**

```text
Standard access
```

## 12. Truthy and falsy values

### How does truthiness work in `if` statements — and when is it a trap?

- In Python, `if` does not require a strict `bool`. Every value is either **falsy** (`False`, `None`, `0`, `0.0`, `""`, `[]`, `()`, `{}`, `set()`) or **truthy** (almost everything else, such as non-empty collections and non-zero numbers).
- For collections and text, truthiness makes conditions clean and idiomatic:

```python
results = ["doc_1", "doc_2"]
query = "   "

if results:
    print(f"Found {len(results)} results")

if not query.strip():
    print("Please enter a search query")
```

**Output**

```text
Found 2 results
Please enter a search query
```

The string `"False"` is truthy because it contains characters. The list `[0]` is truthy because it contains one item.

## 13. Missing values and None

- **The falsy-value trap:** Never use `if value:` or `if not value:` when `0`, `0.0`, `""`, or `False` is a **valid** setting rather than "missing." For example, LLM `temperature = 0.0` is completely valid (it means deterministic output), not missing!

```python
temperature = 0.0

# Bug: 0.0 is falsy, so Python treats it as missing
if not temperature:
    print("Bug: treated 0.0 as missing!")

# Fix: check explicitly for None
if temperature is None:
    print("No temperature provided")
else:
    print(f"Using temperature: {temperature}")
```

**Output**

```text
Bug: treated 0.0 as missing!
Using temperature: 0.0
```

### Why should I write `if x is None:` instead of `if x == None:` or `if not x:`?

- `None` is a single unique object in Python, so `is None` / `is not None` is the standard, safest check.
- `if not x:` is risky whenever `0`, `0.0`, `""`, `[]`, or `False` could be a real value instead of `None`.

```python
limit = 0

print(limit is None)  # False (0 is a real number, not None)
print(not limit)      # True  (0 is falsy — easy source of bugs!)
```

## 14. Text and user input

### What if someone enters extra spaces or capital letters?

```python
answer = "  YES  "
if answer.strip().casefold() == "yes":
    print("Confirmed")
```

**Output**

```text
Confirmed
```

`strip()` removes spaces at both ends. `casefold()` prepares text for a comparison that ignores letter case.

```python
prompt = "   "
print(bool(prompt))          # True
print(bool(prompt.strip()))  # False
```

### How do I compare a number typed by a user?

`input()` returns text. Convert the text before comparing it with a number. Python tries the code under `try`. If conversion raises `ValueError`, the `except` block handles it. The outer `else` runs only when conversion succeeds.

```python
raw = input("How many pages? ")
try:
    pages = int(raw)
except ValueError:
    print("Enter a whole number.")
else:
    if pages <= 0:
        print("Enter at least one page.")
    elif pages <= 10:
        print("Short document")
    else:
        print("Long document")
```

Entering `ten` shows the whole-number message. Entering `10` prints `Short document` and `11` prints `Long document`.

## 15. Membership and dictionary checks

### How do I check membership cleanly with `in` and `not in`?

- Instead of repeating `==` with `or`, put the allowed values in a tuple or set and use `in`:

```python
role = "assistant"

# Clean and readable
if role in ("system", "user", "assistant"):
    print("Valid message role")

# Case-insensitive keyword check in text
prompt = "Build an AI Agent for invoices"
if "agent" in prompt.lower():
    print("Route to agent tutorial")
```

**Output**

```text
Valid message role
Route to agent tutorial
```

- On a dictionary, `in` checks **keys** (not values), which makes it fast and safe for inspecting API responses:

```python
payload = {"status": "ok", "tokens": 120}

if "error" not in payload:
    print("Tokens used:", payload["tokens"])
```

**Output**

```text
Tokens used: 120
```

### How do I distinguish a missing key from an empty value?

```python
response = {"content": "  "}

if "content" not in response:
    print("Missing key")
elif response["content"] is None:
    print("No value supplied")
elif not isinstance(response["content"], str):
    print("Expected text")
elif not response["content"].strip():
    print("Blank text")
else:
    print(response["content"])
```

**Output**

```text
Blank text
```

The first check protects the later lookups. The type check makes sure `.strip()` runs only on text. Use `.get("content")` when a missing key and an explicit `None` should mean the same thing.

## 16. Checking a collection with any and all

### Must one check pass or must every check pass?

```python
checks = [True, False, True]
print(any(checks))  # True
print(all(checks))  # False
print(any([]))      # False
print(all([]))      # True
```

`any` needs one passing item. An empty list has none. `all` looks for a failing item. An empty list has none of those either, so `all([])` returns `True`.

### How do I require at least one score?

```python
scores = [0.91, 0.85, 0.88]

if scores and all(score >= 0.80 for score in scores):
    print("All scores passed")
else:
    print("Missing or failed scores")
```

**Output**

```text
All scores passed
```

Read `score >= 0.80 for score in scores` as “check each score against 0.80”. The first test catches an empty list. If the list contains scores, `all` stops at the first failure.

## 17. Guard clauses and early returns

A **guard clause** checks for a reason to stop before the main work begins. These two examples assume that a user is either `None` or a record with a name and a Boolean active flag, the prompt is text and the token count is a nonnegative integer.

### What is deep nesting and why is it hard to read?

- Putting an `if` inside an `if` inside another `if` creates "arrow code" that pushes the real work far to the right. By the time you reach the matching `else` at the bottom, you have forgotten which `if` it belongs to.

```python
# Hard to read: 4 levels of nesting
def process_request(user, prompt, tokens):
    if user is not None:
        if user.get("active"):
            if prompt.strip():
                if tokens <= 4000:
                    return f"Processed for {user['name']}"
                else:
                    return "Error: too many tokens"
            else:
                return "Error: empty prompt"
        else:
            return "Error: inactive account"
    else:
        return "Error: missing user"

print(process_request({"name": "Ana", "active": True}, "Hello", 500))
print(process_request({"name": "Ana", "active": False}, "Hello", 500))
```

**Output**

```text
Processed for Ana
Error: inactive account
```

### How do guard clauses flatten nested conditionals?

- A **guard clause** checks an invalid or edge case at the top of a function and exits immediately with `return` (or `raise`).
- Flipping the checks puts every error right next to its condition and leaves the successful result at the end:

```python
# Clean and flat: guard clauses handle edge cases up front
def process_request(user, prompt, tokens):
    if user is None:
        return "Error: missing user"
    if not user.get("active"):
        return "Error: inactive account"
    if not prompt.strip():
        return "Error: empty prompt"
    if tokens > 4000:
        return "Error: too many tokens"

    return f"Processed for {user['name']}"

print(process_request({"name": "Ana", "active": True}, "Hello", 500))
print(process_request({"name": "Ana", "active": False}, "Hello", 500))
print(process_request(None, "Hello", 500))
```

**Output**

```text
Processed for Ana
Error: inactive account
Error: missing user
```

| Style | Best used when | Readability |
|---|---|---|
| Nested `if / else` | At most 1–2 shallow levels with short bodies | Quickly gets hard to track past 2 levels |
| Guard clauses (`if ...: return`) | Validating inputs or rejecting edge cases early in a function | Flat, scannable, easy to add or reorder checks |

## 18. Choosing a value in one line

### How do I write a one-line `if / else` expression?

- A **conditional expression** (often called a **ternary expression**) picks between two values in a single expression:

```text
value_if_true if condition else value_if_false
```

- Use it when you are computing one simple value to assign, return, or embed in an f-string:

```python
score = 0.82
status = "pass" if score >= 0.70 else "fail"
print(status)  # pass

count = 1
label = f"{count} {'token' if count == 1 else 'tokens'}"
print(label)   # 1 token

count = 5
label = f"{count} {'token' if count == 1 else 'tokens'}"
print(label)   # 5 tokens
```

- Notice that the `else` part is **mandatory** in a conditional expression — because an expression must always evaluate to a value.

### Do both options run?

```python
total = 50
count = 0
average = total / count if count > 0 else None
print(average)  # None
```

Python checks `count > 0` first. Only the chosen expression runs, so there is no division by zero.

### When should I avoid conditional expressions?

- Do **not** chain or nest ternary expressions (`a if c1 else b if c2 else c3`). They become a puzzle to read — use normal `if / elif / else` instead.
- Do **not** use a ternary expression just to trigger actions like `print("yes") if ok else print("no")`. Ternaries are for choosing a **value**, not running side effects.

```python
# Clear: normal if / elif / else for 3+ outcomes
score = 0.82

if score >= 0.90:
    tier = "gold"
elif score >= 0.70:
    tier = "silver"
else:
    tier = "bronze"

print(tier)  # silver
```

## 19. Matching values and structures with match and case

These examples use Python 3.10 or later. A **pattern** describes what a value should look like. A pattern can also give names to parts of that value.

### What is `match` / `case` and how is it different from `if` / `elif`?

- A `match` statement takes one value (called the **subject**) and tests it against a list of `case` **patterns** from top to bottom.
- Python runs the first matching case whose guard, if present, passes. It then skips the other cases. No `break` is needed.
- What makes `match` special is **structural pattern matching**: it can inspect both the **shape** of lists, tuples, or dictionaries *and* unpack their values into variables in one step.

### How do I match literal values, multiple choices (`|`), and a fallback (`_`)?

- Use `|` inside a `case` to mean **or** (match any of these values), and use `_` as the wildcard fallback at the bottom (like `else`):

```python
def describe_status(code):
    match code:
        case 200 | 201:
            return "Success"
        case 400:
            return "Bad request"
        case 401 | 403:
            return "Auth error"
        case 429:
            return "Rate limited — retry later"
        case _:
            return f"Unhandled status: {code}"

print(describe_status(200))  # Success
print(describe_status(429))  # Rate limited — retry later
print(describe_status(503))  # Unhandled status: 503
```

- If there is no `case _:` and nothing matches, `match` simply does nothing.

### How do I match a list or tuple?

The pattern `[a, b]` accepts a two-item list or tuple. It does not split a string into characters. Here `split()` turns a command into a list of words. In the tag command, `*others` collects any remaining words into a list.

```python
def run_command(raw_command):
    match raw_command.split():
        case ["help"]:
            return "Commands: help, upper <word>, add <a> <b>, tag <words...>"
        case ["upper", word]:
            return word.upper()
        case ["add", a, b]:
            try:
                return str(int(a) + int(b))
            except ValueError:
                return "Enter two whole numbers"
        case ["tag", first, *others]:
            return f"Primary: {first}, extra: {others}"
        case []:
            return "Empty command"
        case _:
            return f"Unknown command: {raw_command}"

print(run_command("upper python"))         # PYTHON
print(run_command("add 10 25"))            # 35
print(run_command("tag ai python rag"))    # Primary: ai, extra: ['python', 'rag']
print(run_command("add ten 5"))  # Enter two whole numbers
print(run_command(""))                     # Empty command
```

The pattern checks how many words appear. Conversion checks whether the last two words actually represent integers.

### How do I match dictionary shapes (API and JSON payloads)?

- Mapping patterns are especially handy in AI engineering, where API responses and tool calls arrive as dictionaries with different shapes.
- A key rule to remember: dictionary patterns match **extra keys automatically**. As long as the listed keys exist and match, extra fields like `"timestamp"` or `"id"` are ignored.

```python
def handle_event(event):
    match event:
        case {"type": "text", "content": text}:
            return f"Reply: {text}"
        case {"type": "tool_call", "name": name, "args": args}:
            return f"Run tool '{name}' with {args}"
        case {"error": message}:
            return f"API error: {message}"
        case _:
            return "Unrecognized event"

print(handle_event({"type": "text", "content": "Hello!", "tokens": 12}))
print(handle_event({"type": "tool_call", "name": "search", "args": {"q": "RAG"}}))
print(handle_event({"error": "Quota exceeded", "code": 429}))
```

**Output**

```text
Reply: Hello!
Run tool 'search' with {'q': 'RAG'}
API error: Quota exceeded
```

### How do I add an extra `if` condition (a guard) to a `case`?

- You can attach an `if` condition (called a **guard**) after any `case` pattern. Python matches the pattern first, binds the variables, and then checks the guard. If the guard is `False`, Python keeps checking the next `case`.

```python
def route_message(msg):
    match msg:
        case {"role": "user", "tokens": n} if type(n) is not int or n < 0:
            return "Invalid token count"
        case {"role": "user", "tokens": n} if n > 4000:
            return "Summarize before sending"
        case {"role": "user", "tokens": n}:
            return f"Send directly ({n} tokens)"
        case {"role": "system"}:
            return "Store as system prompt"
        case _:
            return "Ignore message"

print(route_message({"role": "user", "tokens": 5200}))  # Summarize before sending
print(route_message({"role": "user", "tokens": 300}))   # Send directly (300 tokens)
print(route_message({"role": "system"}))                # Store as system prompt
```

If a pattern matches but its extra condition fails, Python tries the next case. The first guard rejects invalid counts before comparing them with 4,000.

### When should I use `if / elif`, `match / case`, or a dictionary lookup?

| Tool | Best choice when | Example |
|---|---|---|
| `if / elif / else` | Checking ranges, inequalities, or unrelated conditions | `score >= 0.90`, `0 <= score < 1` |
| `match / case` | Branching on structured shapes (commands, JSON/API events) or grouped literals | `case {"type": "tool_call", "name": name}:` |
| Dictionary lookup | Mapping exact keys directly to simple values or functions | `RATES.get(model_name, 0.002)` |

### How does a dictionary lookup work?

```python
labels = {200: "Success", 404: "Missing"}
print(labels.get(404, "Unknown"))  # Missing
print(labels.get(500, "Unknown"))  # Unknown
```

Use a lookup for exact labels. Use a conditional when the answer depends on a range or several facts.

## 20. Common conditional mistakes

### Why does `if role == "admin" or "editor":` always run?

- This is the most common conditional bug in Python. Python does **not** read `or` like English ("if role equals admin or editor"). It groups it as:

```text
(role == "admin") or ("editor")
```

- Because `"editor"` is a non-empty string, it is always **truthy**, so the branch always runs — even when `role` is `"guest"`:

```python
role = "guest"

# Bug: always True because "editor" is truthy
if role == "admin" or "editor":
    print("Bug: guest got access!")

# Fix: check membership with 'in'
if role in ("admin", "editor"):
    print("Access granted")
else:
    print("Fix: guest blocked")
```

**Output**

```text
Bug: guest got access!
Fix: guest blocked
```

### Can a condition always pass or always fail?

```python
role = "admin"
print(role != "admin" or role != "editor")   # True
print(role not in ("admin", "editor"))       # False

age = 25
print(age < 18 and age > 60)  # False
print(age < 18 or age > 60)   # False
```

A single role differs from at least one of the two strings, so the first test always passes. Use `not in` to exclude both roles.

No age can be below 18 and above 60 at once. The final test selects either group. It correctly rejects 25, but accepts 16 and 65.

### Why should I avoid `if flag == True:` and `if flag == False:`?

- Comparing a boolean to `True` or `False` is redundant. Write `if is_active:` or `if not is_active:`.
- Even worse, in Python `1 == True` and `0 == False` are both `True`, so `== True` does not even guarantee the value is a boolean. If you ever strictly need the exact boolean `True` (and not `1`), use `is True`.

```python
is_active = True

if is_active:
    print("Active")  # Active

# Subtle: 1 == True is True, while 1 is True is False
value = 1
print(value == True)  # True
print(value is True)  # False
```

### Why does a bare variable name in `case CONSTANT:` not compare against the variable?

- This is the #1 gotcha with `match / case`. A bare name like `case NOT_FOUND:` does **not** check `status == NOT_FOUND`. Instead, Python treats a bare name as a **capture variable** that matches *anything* and overwrites `NOT_FOUND` with the subject!

```python
NOT_FOUND = 404
status = 200

match status:
    case NOT_FOUND:  # Bug! Captures 200 into NOT_FOUND and always matches
        print(f"Matched! NOT_FOUND is now {NOT_FOUND}")
```

**Output**

```text
Matched! NOT_FOUND is now 200
```

Use a literal such as `case 404:` for an exact number. You may also see a dotted name such as `Status.NOT_FOUND`. The small class below simply groups two named status codes. A bare name captures any value, so placing it before another case without a guard causes a `SyntaxError`.

```python
class Status:
    OK = 200
    NOT_FOUND = 404

status = 200

match status:
    case Status.NOT_FOUND:
        print("Not found")
    case Status.OK:
        print("OK")
```

**Output**

```text
OK
```

### Why do float comparisons inside `if` sometimes fail unexpectedly?

- Decimal fractions like `0.1` and `0.2` cannot be stored exactly in binary floating point, so `0.1 + 0.2 == 0.3` is `False`. Use `math.isclose()` when comparing calculated floats:

```python
import math

total = 0.1 + 0.2
print(total == 0.3)              # False
print(math.isclose(total, 0.3))  # True
```

### Why does `=` instead of `==` inside `if` cause a `SyntaxError`?

- `=` assigns a value to a variable; `==` compares two values for equality. Python deliberately refuses `if x = 5:` with a `SyntaxError` so you cannot accidentally overwrite a variable inside a condition.

| Gotcha | Buggy code | Safe fix |
|---|---|---|
| English-style `or` | `if role == "admin" or "editor":` | `if role in ("admin", "editor"):` |
| Falsy valid values | `if not temperature:` (breaks on `0.0`) | `if temperature is None:` |
| Wrong branch order | `if score >= 0.7:` before `elif score >= 0.9:` | Put highest / narrowest check first |
| Bare name in `case` | `case NOT_FOUND:` (captures anything!) | Use a literal (`case 404:`) or dotted name (`case Status.NOT_FOUND:`) |
| Float equality | `if 0.1 + 0.2 == 0.3:` | `if math.isclose(0.1 + 0.2, 0.3):` |
| Assignment in `if` | `if x = 5:` | `if x == 5:` |

## 21. Choosing a tool for a request

### Why does a search for sum also find summarise?

```python
print("sum" in "summarise")          # True
print("sum" in "summarise".split())  # False
```

The first check finds letters inside a string. The second looks for a complete item in a list. To handle punctuation at the edges of words, remove it before comparing.

```python
def route_ai_request(prompt):
    if not isinstance(prompt, str) or not prompt.strip():
        return "reject_empty"

    words = [word.strip(".,!?;:") for word in prompt.casefold().split()]
    if any(word in words for word in ("calculate", "sum", "total", "convert")):
        return "calculator_tool"
    if any(word in words for word in ("policy", "refund", "docs", "guide")):
        return "search_docs"
    return "direct_llm_reply"

print(route_ai_request("Calculate 15% of 240"))     # calculator_tool
print(route_ai_request("What is the refund policy?"))  # search_docs
print(route_ai_request("Summarise this article"))   # direct_llm_reply
print(route_ai_request("   "))                      # reject_empty
```

The line starting with `words =` builds a list by cleaning each word. If both groups match, the calculator wins because its check comes first. This example selects a label only. A keyword alone cannot establish what a person intended.

## 22. Putting it together with a support ticket

### How do I check the input before choosing a response?

A **router** chooses what should happen next. In this example a ticket is a dictionary. It needs a channel, a message and a numeric confidence score between 0 and 1. We check those requirements before using the score.

| Rule | Action |
| --- | --- |
| Urgent billing phrase | Escalate to a person regardless of score |
| Other billing ticket | Suggest an automatic reply at 0.90 or above, otherwise request review |
| Support score of 0.90 or above | Suggest an automatic reply |
| Support score of at least 0.70 and below 0.90 | Request review |
| Support score below 0.70 | Escalate to a person |

These are fictional rules. A confidence score alone cannot prove an answer is accurate. The function only returns a decision. It sends no messages.

```python
def route_ticket(ticket):
    match ticket:
        case {"channel": channel, "text": text, "confidence": score}:
            pass
        case {"error": reason}:
            return {"action": "review_error", "reason": reason}
        case _:
            return {"action": "reject", "reason": "Missing ticket details"}

    if channel not in ("billing", "support"):
        return {"action": "reject", "reason": "Unknown channel"}
    if not isinstance(text, str) or not text.strip():
        return {"action": "reject", "reason": "Expected a message"}
    if type(score) not in (int, float) or not 0 <= score <= 1:
        return {"action": "reject", "reason": "Invalid confidence"}

    if channel == "billing":
        urgent = ("charged twice", "fraud", "unauthorized")
        if any(phrase in text.casefold() for phrase in urgent):
            return {"action": "escalate_human"}
        return {"action": "auto_reply" if score >= 0.90 else "agent_review"}

    if score >= 0.90:
        return {"action": "auto_reply"}
    elif score >= 0.70:
        return {"action": "agent_review"}
    else:
        return {"action": "escalate_human"}


print(route_ticket({"channel": "billing", "text": "Charged twice!", "confidence": 0.95}))
print(route_ticket({"channel": "support", "text": "Reset my key", "confidence": 0.90}))
print(route_ticket({"channel": "support", "text": "Export failed", "confidence": 0.70}))
print(route_ticket({"channel": "billing", "text": "Invoice", "confidence": 2.0}))
print(route_ticket({"channel": "support", "text": "Help", "confidence": True}))
print(route_ticket({"channel": "support", "text": None, "confidence": 0.85}))
print(route_ticket({"error": "Service unavailable"}))
```

**Output**

```text
{'action': 'escalate_human'}
{'action': 'auto_reply'}
{'action': 'agent_review'}
{'action': 'reject', 'reason': 'Invalid confidence'}
{'action': 'reject', 'reason': 'Invalid confidence'}
{'action': 'reject', 'reason': 'Expected a message'}
{'action': 'review_error', 'reason': 'Service unavailable'}
```

### Why does the first case use pass?

When the first pattern matches, Python has already assigned `channel`, `text` and `score`. The `pass` statement lets execution continue after the entire `match` block. The other cases return immediately.

The text check protects `.strip()`. The score check rejects Booleans even though Python treats `True` like 1 in numeric comparisons. It also rejects text before trying a numerical comparison. NaN and infinity fail the range check.

For the first ticket, the score is high enough for an automatic reply, but the urgent phrase takes priority. Moving the score check above that phrase check would change the decision.
