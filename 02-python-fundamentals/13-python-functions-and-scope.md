# Python functions and scope

## 1. Why use a function?

A **function** is a reusable block of code. Suppose five parts of an app estimate how much it costs to process text. If the price changes, you want to update the calculation in one place.

A **token** is a small piece of text a model processes. Suppose 1,000 tokens cost $0.002. The first two calls below use that price. The third supplies a different price.

```python
def calculate_cost(tokens, rate=0.002):
    return (tokens / 1000) * rate

print(calculate_cost(500))         # 0.001
print(calculate_cost(2000))        # 0.004
print(calculate_cost(2000, 0.005)) # 0.01
```

- `def` starts the definition. The name `calculate_cost` comes next, followed by inputs in parentheses `()` and a colon `:`.
- Everything indented beneath `def` belongs to the function body. `return` sends the answer back to the caller.
- In the examples, `#` starts a comment. The comments beside `print()` show what you should see.

The **caller** is the code that asks a function to run. Here each `print()` receives the number returned by `calculate_cost()`. Run each code block separately. All prices and limits in this lesson are examples.

## 2. Defining and calling functions

### How do I define and call a simple function?

- Defining a function only teaches Python the recipe. Nothing inside it runs until you **call** it with parentheses `()`.

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Ana")
greet("Ravi")
```

**Output**

```text
Hello, Ana!
Hello, Ravi!
```

### What changes when I add parentheses?

```python
def greet(name):
    return f"Hello, {name}!"

say_hello = greet
message = greet("Ana")

print(say_hello("Ravi"))  # Hello, Ravi!
print(message)            # Hello, Ana!
```

`say_hello` is another name for the function. `message` holds the text produced by one call. Writing `message()` would try to call a string and raise `TypeError`.

### How is a method different?

```python
text = "hello"
print(len(text))     # 5
print(text.upper())  # HELLO
```

You call the built-in function `len` with the text as an argument. A **method** is a function you access through an object, as in `text.upper()`.

## 3. How does Python run a function?

```python
print("Step 1")

def greet():
    print("Step 3")

print("Step 2")
greet()
print("Step 4")
```

**Output**

```text
Step 1
Step 2
Step 3
Step 4
```

When Python reaches `def`, it creates the function and gives it a name. It skips the body until `greet()` runs. After the call, execution resumes at the next statement.

If you move the call above the definition in a fresh script, Python raises `NameError` because the name does not exist yet.

## 4. Four ways to use inputs and results

A **parameter** is a name in the definition that receives an input. A **return value** is what the caller gets back.

```python
def say_hello():
    print("Hello!")

def greet(name):
    print(f"Hello, {name}!")

def default_limit():
    return 100

def add(a, b):
    return a + b

say_hello()             # Hello!
greet("Ana")            # Hello, Ana!
print(default_limit())  # 100
print(add(10, 20))      # 30
```

| Call | Input supplied | Displays by itself | Returns |
| --- | --- | --- | --- |
| `say_hello()` | None | Hello! | `None` |
| `greet("Ana")` | A name | Hello, Ana! | `None` |
| `default_limit()` | None | Nothing | `100` |
| `add(10, 20)` | Two numbers | Nothing | `30` |

A function that reaches the end of its body returns `None`. A bare `return` also gives the caller `None`.

## 5. Parameters and arguments

### What is the difference between a parameter and an argument?

- A **parameter** is the placeholder variable name inside `def`.
- An **argument** is the actual value you pass in when you call the function.

```python
# 'role' and 'text' are parameters
def build_message(role, text):
    return {"role": role, "content": text}

# "user" and "What is RAG?" are arguments
msg = build_message("user", "What is RAG?")
print(msg)  # {'role': 'user', 'content': 'What is RAG?'}
```

In `build_message("user", "What is RAG?")`, Python gives `role` the value `"user"` and `text` the value `"What is RAG?"`. Each call receives its own local names.

## 6. Displaying a value and returning it

### What is the difference between `print()` and `return`?

`print()` displays a value and returns `None`. The statement `return value` hands the value back to the caller, which can use it in another calculation.

```python
def add_and_print(a, b):
    print(a + b)

def add_and_return(a, b):
    return a + b

result_1 = add_and_print(3, 4)
result_2 = add_and_return(3, 4)

print("result_1:", result_1)
print("result_2:", result_2)
print("result_2 * 10:", result_2 * 10)
```

**Output**

```text
7
result_1: None
result_2: 7
result_2 * 10: 70
```

- When an ordinary function finishes without returning a value, its result is `None`.

### Why do I sometimes get None?

```python
def describe(number):
    if number > 0:
        return "positive"

print(describe(5))   # positive
print(describe(-5))  # None
```

The second call reaches the end without taking the positive branch. Add `return "zero or negative"` after the `if` block if you want a description for every number.

## 7. Early returns and loops

### How do I exit a function early with `return`?

- When Python hits `return`, the function stops **immediately**. Nothing after that `return` runs inside the same call.
- Early returns make validation clean and avoid deeply nested `if / else` blocks.

```python
def safe_divide(a, b):
    if b == 0:
        return "Error: Cannot divide by zero"
    return a / b

print(safe_divide(10, 2))  # 5.0
print(safe_divide(10, 0))  # Error: Cannot divide by zero
```

- The same pattern works nicely for routing languages or statuses:

```python
def greet_user(name, language="english"):
    if language == "english":
        return f"Hello, {name}!"
    if language == "hindi":
        return f"Namaste, {name}!"
    return f"Hi, {name}!"

print(greet_user("Ana"))            # Hello, Ana!
print(greet_user("Ravi", "hindi"))  # Namaste, Ravi!
print(greet_user("Sam", "tamil"))   # Hi, Sam!
```

### Why does the position of return matter?

```python
def first_even(numbers):
    for number in numbers:
        if number % 2 == 0:
            return number
    return None

print(first_even([1, 3, 6, 8]))  # 6
print(first_even([1, 3]))        # None
print(first_even([]))            # None
```

The function skips 1 and 3, then returns 6 without checking 8. Move `return None` one level deeper, directly inside the loop after the `if` block, and the first odd number would end the search too soon.

| Statement | What happens next? |
| --- | --- |
| `continue` | Skip the rest of this pass and continue the loop. |
| `break` | Leave the nearest loop and continue after it. |
| `return` | Leave the function and give control back to its caller. |

## 8. Returning several results

### How do I return multiple values from a function?

- Return values separated by commas — Python automatically packs them into a **tuple**. You can unpack them right where you call the function.

```python
def score_bounds(scores):
    if not scores:
        return None, None
    return min(scores), max(scores)

low, high = score_bounds([72, 85, 60, 90])
print(low, high)          # 60 90
print(score_bounds([]))   # (None, None)
```

- When you return three or more related fields, a **dictionary** is often easier to read because callers look up values by name instead of remembering positions:

```python
def get_model_info(name, cost_per_token):
    return {
        "name": name,
        "cost_per_token": cost_per_token,
        "cost_per_1000": cost_per_token * 1000,
    }

info = get_model_info("model-fast", 0.003)
print(info)  # {'name': 'model-fast', 'cost_per_token': 0.003, 'cost_per_1000': 3.0}
```

## 9. Positional, keyword and default arguments

### How do positional and keyword arguments differ?

- With **positional arguments**, Python matches values by order (left to right).
- With **keyword arguments**, you name the parameter (`role="user"`), so order doesn’t matter and calls become much easier to read.

```python
def send_message(role, content, model="model-a"):
    return {"role": role, "content": content, "model": model}

# Positional arguments (order matters)
print(send_message("user", "Hi"))

# Keyword arguments (order does NOT matter)
print(send_message(content="What is AI?", role="user"))

# Mixing positional and keyword arguments
print(send_message("assistant", content="AI is...", model="model-b"))
```

**Output**

```text
{'role': 'user', 'content': 'Hi', 'model': 'model-a'}
{'role': 'user', 'content': 'What is AI?', 'model': 'model-a'}
{'role': 'assistant', 'content': 'AI is...', 'model': 'model-b'}
```

- In a normal call, plain positional arguments come **before** keyword arguments. Writing `send_message(role="user", "Hi")` raises `SyntaxError`.

### How do default parameter values work?

- Give a parameter a fallback value with `=` in the `def` line. Callers can omit it or override it whenever they need to.

```python
def calculate_salary(bonus, basic_salary=20000):
    return basic_salary + bonus

print(calculate_salary(5000))                            # 25000
print(calculate_salary(5000, 50000))                     # 55000
print(calculate_salary(bonus=8000, basic_salary=35000))  # 43000
```

## 10. How do I read argument errors?

Use this definition for every row in the table.

```python
def add(a, b):
    return a + b

print(add(10, 20))      # 30
print(add(b=20, a=10))  # 30
print(add(10, b=20))    # 30
```

| Call | What went wrong? | Correction |
| --- | --- | --- |
| `add(10)` | `TypeError` because `b` is missing | `add(10, 20)` |
| `add(10, 20, 30)` | `TypeError` because there are three values for two parameters | `add(10, 20)` |
| `add(10, a=20)` | `TypeError` because `a` receives two values | `add(10, b=20)` |
| `add(a=10, c=20)` | `TypeError` because there is no parameter named `c` | `add(a=10, b=20)` |
| `add(a=10, 20)` | `SyntaxError` because a plain positional argument follows a keyword argument | `add(10, 20)` |

A `SyntaxError` prevents Python from reading the code as a valid statement. The other examples are valid statements, but Python cannot match the inputs to the parameters when the call runs.

## 11. Why can a default list remember earlier calls?

- **Default parameter values are evaluated only once**, when Python reads the `def` line — **not** each time you call the function.
- If the default is a mutable object like a list `[]` or dictionary `{}`, every call that omits that argument shares the **exact same list**!

```python
# BUG: shared default list across calls
def add_tag_buggy(tag, tags=[]):
    tags.append(tag)
    return tags

print(add_tag_buggy("python"))  # ['python']
print(add_tag_buggy("ai"))      # ['python', 'ai']  <-- surprising!

# FIX: use None as the default, then create a fresh list inside
def add_tag(tag, tags=None):
    if tags is None:
        tags = []
    tags.append(tag)
    return tags

print(add_tag("python"))  # ['python']
print(add_tag("ai"))      # ['ai']
```

- Use the exact same `None` pattern whenever a default would otherwise be `{}` or `set()`.

Use `if tags is None` here. Writing `if not tags` would also replace an empty list that the caller deliberately supplied.

## 12. Positional-only and keyword-only parameters

### What does a lone `*` in a function definition do?

- Putting `*` in a parameter list makes every parameter **after** it **keyword-only**. Callers are forced to write its name, which prevents accidental order mix-ups on flags and thresholds.

```python
def search_docs(query, *, top_k=5, min_score=0.7):
    return {"query": query, "top_k": top_k, "min_score": min_score}

print(search_docs("Python functions", top_k=3, min_score=0.8))

try:
    search_docs("Python functions", 3)
except TypeError:
    print("top_k must be passed by name.")
```

**Output**

```text
{'query': 'Python functions', 'top_k': 3, 'min_score': 0.8}
top_k must be passed by name.
```

### What does a slash mean in a definition?

```python
def request(prompt, /, model="fast", *, limit):
    return prompt, model, limit

print(request("Hello", limit=10))                # ('Hello', 'fast', 10)
print(request("Hello", model="pro", limit=5))    # ('Hello', 'pro', 5)
```

- Before `/`, supply `prompt` by position only.
- Between `/` and `*`, supply `model` by position or by name, or omit it.
- After `*`, supply `limit` by name. It has no default, so it is required.

For parameters that accept positional values, required ones come before those with defaults. A required keyword-only parameter can follow an optional parameter, as `limit` does here.

## 13. Collecting extra arguments

### How do I accept any number of positional or keyword arguments?

- `*args` collects extra **positional** arguments into a **tuple**.
- `**kwargs` collects extra **keyword** arguments into a **dictionary**.
- You can pick any names, though `args` and `kwargs` are the universal Python convention.

```python
def average(*numbers):
    if not numbers:
        return 0.0
    return sum(numbers) / len(numbers)

print(average(10, 20))           # 15.0
print(average(10, 20, 30, 40))   # 25.0
print(average())                 # 0.0

def build_config(model, **options):
    return {"model": model, **options}

print(build_config("model-a", temperature=0.3, stream=True))  # {'model': 'model-a', 'temperature': 0.3, 'stream': True}
```

Returning `0.0` for an empty input is a choice in this example. When zero is a meaningful score, consider returning `None` for an empty collection instead.

### Where do the extra values go?

The following example combines the most common parameter types. Trace the first two numbers, then look at where 3 and 4 land.

```python
def show_all(required, default="hi", *args, flag=False, **kwargs):
    print("required:", required)
    print("default:", default)
    print("args:", args)
    print("flag:", flag)
    print("kwargs:", kwargs)

show_all(1, 2, 3, 4, flag=True, user="Ana")
```

**Output**

```text
required: 1
default: 2
args: (3, 4)
flag: True
kwargs: {'user': 'Ana'}
```

| Position | Syntax | Collected as |
| --- | --- | --- |
| 1 | `required` | Single value (required) |
| 2 | `default="hi"` | Single value (optional) |
| 3 | `*args` | `tuple` of extra positional arguments |
| 4 | `flag=False` | Keyword-only parameter (after `*args` or `*`) |
| 5 | `**kwargs` | `dict` of extra keyword arguments |

## 14. Unpacking arguments in a call

### How do I unpack a list or dictionary when calling a function?

- At the **call site**, `*` spreads a list or tuple into positional arguments, and `**` spreads a dictionary into keyword arguments.

```python
def area(width, height):
    return width * height

size = (4, 5)
dims = {"width": 4, "height": 5}

print(area(*size))   # 20
print(area(**dims))  # 20
```

In a definition, the stars **collect** extra values. In a call, they **unpack** values you already have. Both calls above supply `width=4` and `height=5`. The keys used with `**` must be strings. With this definition, they must match the parameter names.

## 15. How can functions work together?

```python
def clean_text(text):
    return text.strip().lower()

def count_words(text):
    cleaned = clean_text(text)
    return len(cleaned.split())

print(count_words("  Python is Powerful  "))  # 3
```

The outer call pauses while `clean_text` runs. It receives `"python is powerful"`, splits it into words, and returns the number of words.

### Can I use a return value directly in another call?

```python
def double(number):
    return number * 2

def add_five(number):
    return number + 5

print(add_five(double(10)))  # 25
```

Python needs the value of `double(10)` before it can call `add_five`. If the expression gets hard to follow, save the intermediate result in a variable.

## 16. Variable scope and LEGB

### Can the same name have two meanings?

```python
model = "fast"

def show_model():
    model = "pro"
    print(model)

show_model()  # pro
print(model)  # fast
```

The assignment inside the function creates a local name. The name outside still refers to `"fast"`.

### How does Python decide which variable a name refers to?

- **Scope** determines where a variable can be seen and used.
- Whenever you read a variable name, Python searches four scopes in order — known as the **LEGB rule**:
  1. **L — Local:** inside the current function
  2. **E — Enclosing:** inside any outer function wrapping the current function
  3. **G — Global:** at the top level of the file (module)
  4. **B — Built-in:** Python’s built-in names like `len`, `sum`, `print`

```python
model_name = "model-a"  # Global

def outer():
    tier = "pro"        # Enclosing

    def inner():
        status = "ok"   # Local
        print(model_name, tier, status, len(status))

    inner()

outer()

try:
    print(tier)
except NameError:
    print("'tier' does not exist outside outer().")
```

**Output**

```text
model-a pro ok 2
'tier' does not exist outside outer().
```

- Never name your own variables after built-ins like `list`, `dict`, `sum`, or `len` — doing so shadows the built-in inside that scope.

## 17. Changing a name outside a function

### Why can reading a name before assigning it cause `UnboundLocalError`?

- Unless you declare it as `global` or `nonlocal`, if a function **assigns** to a variable name anywhere inside its body, Python treats that name as **local** throughout the entire function — even on lines above the assignment.

```python
calls = 0

def track_buggy():
    calls += 1  # Python sees assignment, so treats 'calls' as local!

try:
    track_buggy()
except UnboundLocalError:
    print("UnboundLocalError: cannot read local 'calls' before assigning it.")
```

**Output**

```text
UnboundLocalError: cannot read local 'calls' before assigning it.
```

### What does global change?

```python
calls = 0

def record_call():
    global calls
    calls += 1

record_call()
print(calls)  # 1
```

`global calls` makes assignments update the name at the top of this file. You can read a global value without this declaration. Passing the count in and returning the updated value makes the change easier to follow and test.

```python
# Preferred: pass in, return updated value (no global needed)
def record_call(call_count):
    return call_count + 1

calls = 0
calls = record_call(calls)
calls = record_call(calls)
print(calls)  # 2
```

- Here is the same idea applied to a leave-balance check (avoiding `global` mutation):

```python
TOTAL_LEAVES = 20

def request_leave(employee, used, requested):
    available = TOTAL_LEAVES - used
    if requested > available:
        raise ValueError("Requested leave exceeds the available leave balance.")
    remaining = available - requested
    return {"employee": employee, "requested": requested, "remaining": remaining}

print(request_leave("Rahul", used=0, requested=5))
```

**Output**

```text
{'employee': 'Rahul', 'requested': 5, 'remaining': 15}
```

## 18. Nested functions, closures and nonlocal

### What is a closure?

- When an inner function remembers variables from its enclosing outer function **even after the outer function has finished running**, Python calls that inner function a **closure**.

```python
def make_threshold_checker(cutoff):
    def is_passing(score):
        return score >= cutoff
    return is_passing

strict_check = make_threshold_checker(0.90)
lenient_check = make_threshold_checker(0.70)

print(strict_check(0.85))   # False
print(lenient_check(0.85))  # True
```

- Each returned function keeps its own remembered `cutoff` value (`0.90` vs. `0.70`).

### What if the inner function needs to update the remembered value?

```python
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment

first = make_counter()
second = make_counter()
print(first())   # 1
print(first())   # 2
print(second())  # 1
```

`nonlocal` selects a name already defined in an enclosing function. Each call to `make_counter()` creates a separate count. `return increment` hands back the function itself. Writing `return increment()` would run it immediately and hand back a number.

## 19. Changing an object and reassigning a name

### Can a function change my list?

A parameter is a local name for the object supplied by the caller. Assigning a new object to that name leaves the original object alone. Editing a shared object changes what every name referring to it sees.

```python
def replace_list(items):
    items = [100, 200]

numbers = [1, 2]
replace_list(numbers)
print(numbers)  # [1, 2]
```

Lists, dictionaries and sets are **mutable**, which means you can edit them in place. Numbers and strings are **immutable**, so an operation such as `number += 1` only changes what the local name refers to.

### How do I choose between editing and copying?

```python
def add_score_in_place(scores, new_score):
    scores.append(new_score)

def add_score_copy(scores, new_score):
    return scores + [new_score]

original = [80, 90]
add_score_in_place(original, 95)
print("After in-place:", original)       # After in-place: [80, 90, 95]

updated = add_score_copy(original, 100)
print("Original after copy:", original)  # Original after copy: [80, 90, 95]
print("Returned copy:", updated)         # Returned copy: [80, 90, 95, 100]
```

- If you don’t want a function to surprise the caller, return a new list or dictionary instead of mutating the argument in place.

## 20. Docstrings and input validation

### How do I document what a function does?

A **docstring** is a string that appears as the first statement in a function body. Triple quotes are customary. Explain the job, the expected inputs and the result. Python makes the text available through `__doc__`.

```python
def count_words(text):
    """Count whitespace-separated words in text and return an integer."""
    return len(text.split())

print(count_words("Python functions are reusable"))  # 4
print(count_words.__doc__)
```

**Output**

```text
4
Count whitespace-separated words in text and return an integer.
```

Some AI frameworks use this description to explain a tool to a model. Describe exactly what the function does, including any important limits.

### How do I reject an invalid input?

**Validation** means checking a value before using it. Here `raise ValueError(...)` stops the function and reports a problem. The caller puts the call inside `try` and handles that particular error in `except`. The name `err` holds the error. The limit of 100,000 belongs to this example.

```python
def build_llm_request(prompt, max_tokens=500):
    if not isinstance(prompt, str) or not prompt.strip():
        raise ValueError("Prompt cannot be empty")
    if type(max_tokens) is not int or max_tokens <= 0:
        raise ValueError("max_tokens must be a positive integer")
    if max_tokens > 100000:
        raise ValueError("max_tokens cannot exceed 100,000")
    return {"prompt": prompt.strip(), "max_tokens": max_tokens}

for prompt, tokens in [("What is AI?", 500), ("", 500), ("Hi", -10)]:
    try:
        print("OK:", build_llm_request(prompt, tokens))
    except ValueError as err:
        print("Error:", err)
```

**Output**

```text
OK: {'prompt': 'What is AI?', 'max_tokens': 500}
Error: Prompt cannot be empty
Error: max_tokens must be a positive integer
```

- Notice `type(max_tokens) is not int` instead of `not isinstance(max_tokens, int)`. Because `bool` is a subclass of `int`, `isinstance(True, int)` is `True`, whereas `type(True) is int` is `False`.

### How can I check a function quickly?

```python
def word_count(text):
    return len(text.split())

assert word_count("Hello world") == 2
assert word_count("   ") == 0
assert word_count("one   two") == 2
```

A passing `assert` displays nothing. A failed one raises `AssertionError`. Use assertions for development checks. Keep input validation in ordinary `if` statements because Python can disable assertions.

## 21. Functions as values and arguments

### How do I pass a function to another function?

```python
def uppercase(text):
    return text.upper()

def process_text(text, operation):
    return operation(text)

print(process_text("hello", uppercase))  # HELLO
```

We pass `uppercase` without parentheses. Inside `process_text`, the name `operation` now refers to that function. Calling `operation(text)` runs it. Functions are called **first-class values** because you can store, pass and return them just like other values.

### How can I store functions in a dictionary or pass them around?

- In Python, functions are **values** just like numbers or strings. You can assign them to variables, pass them as arguments, and store them in a dictionary to replace long `if / elif` chains (a pattern called **dispatch**).

```python
def cmd_upper(text):
    return text.upper()

def cmd_lower(text):
    return text.lower()

def cmd_words(text):
    return len(text.split())

COMMANDS = {
    "upper": cmd_upper,
    "lower": cmd_lower,
    "words": cmd_words,
}

def run_command(name, text):
    action = COMMANDS.get(name)
    if action is None:
        return f"Unknown command: {name}"
    return action(text)

print(run_command("upper", "hello ai"))  # HELLO AI
print(run_command("words", "hello ai"))  # 2
print(run_command("trim", "hello ai"))   # Unknown command: trim
```

- Notice there are **no parentheses** inside `COMMANDS` — we store the function itself (`cmd_upper`), and only call it later with `action(text)`.

## 22. Choosing a sorting rule with key and lambda

### What does the key function receive?

```python
def get_score(model):
    return model["score"]

models = [{"name": "A", "score": 0.8}, {"name": "B", "score": 0.95}]
ranked = sorted(models, key=get_score, reverse=True)
print(ranked[0]["name"])  # B
```

Python passes each dictionary to `get_score`. The returned number determines its position. `reverse=True` puts the largest score first. The result still contains the complete dictionaries.

### How can I write a short rule with lambda?

A **lambda** creates a function from one expression. In `lambda m: m["score"]`, the input is `m` and the result is its score. The expression supplies the return value automatically.

```python
# Regular function vs lambda
def square(x):
    return x ** 2

square_lambda = lambda x: x ** 2

print(square(8))         # 64
print(square_lambda(8))  # 64

# Most practical use: key= with sorted(), max(), and min()
models = [
    {"name": "model-a", "score": 0.92, "latency_ms": 210},
    {"name": "model-b", "score": 0.95, "latency_ms": 340},
    {"name": "model-c", "score": 0.88, "latency_ms": 120},
]

ranked = sorted(models, key=lambda m: m["score"], reverse=True)
best = max(models, key=lambda m: m["score"])
fastest = min(models, key=lambda m: m["latency_ms"])

print("Ranked:", [m["name"] for m in ranked])
print("Best score:", best["name"])
print("Fastest:", fastest["name"])
```

**Output**

```text
64
64
Ranked: ['model-b', 'model-a', 'model-c']
Best score: model-b
Fastest: model-c
```

- Use `lambda` for short throwaway rules like `key=` in `sorted()`, `min()`, or `max()`.
- Use a normal `def` whenever the logic needs a name, multiple lines, a docstring, or testing.

`max` and `min` return the selected item. If multiple items tie, they choose the first one encountered. For an empty list, `sorted` returns an empty list. Use `max(models, key=get_score, default=None)` when the list might be empty and you want a missing result instead of an error.

## 23. Why do functions created in a loop share the last value?

- This is the **late-binding loop trap**. If you build functions inside a `for` loop, they look up `i` **when called** (after the loop ends), not when created.

```python
# BUG: all three functions see i == 2
buggy = [lambda x: x + i for i in range(3)]
print([fn(10) for fn in buggy])  # [12, 12, 12]

# FIX: capture the current value with a default parameter
fixed = [lambda x, i=i: x + i for i in range(3)]
print([fn(10) for fn in fixed])  # [10, 11, 12]
```

In the first list, all three functions read the same `i` when called. By then its value is 2. In `lambda x, i=i: x + i`, the right-hand `i` is evaluated when that function is created. Each function saves a different default. This is the same timing rule that explained the shared default list earlier.

## 24. Common mistakes and how to spot them

| Gotcha | What goes wrong | Fix |
| --- | --- | --- |
| Forgetting `return` | Function returns `None` instead of the result | Add `return value` |
| Writing `fn` instead of `fn()` | Passes/prints the function object instead of calling it | Add `()` to call it |
| Mutable default (`items=[]`) | Same list is shared across every call | Use `items=None`, create `[]` inside |
| Positional after keyword | `SyntaxError` on `f(a=1, 2)` | Put positional arguments first |
| Default before required | `SyntaxError` on `def f(a=1, b):` | Put required parameters first |
| Reading a local name before assigning it | `UnboundLocalError` inside the function | Pass values in and `return` new values |
| Mutating caller’s list/dict | Silently changes the caller’s data | Return a new list/dict or `.copy()` |
| `lambda` in a loop | Functions read the same loop variable later | Bind with default arg `lambda x, i=i: x + i` |

## 25. Using functions in AI applications

### How do I prepare a message and summarise scores?

A chat message needs a role and some text. Here the role tells us who supplied the message. Each score must be a number from zero to one. An empty list means there is no average yet. A score of zero is a real result.

```python
def build_message(role, content):
    """Create a validated chat message dictionary."""
    if role not in ("system", "user", "assistant"):
        raise ValueError(f"Invalid role: {role}")
    if not isinstance(content, str) or not content.strip():
        raise ValueError("Message content cannot be empty")
    return {"role": role, "content": content.strip()}

def score_summary(scores):
    """Summarize evaluation scores safely, including empty lists."""
    if not isinstance(scores, list):
        raise ValueError("Expected a list of scores")
    for score in scores:
        if type(score) not in (int, float) or not (0 <= score <= 1):
            raise ValueError("Each score must be a number from 0 to 1")
    if not scores:
        return {"count": 0, "average": None, "highest": None, "lowest": None}
    return {
        "count": len(scores),
        "average": round(sum(scores) / len(scores), 2),
        "highest": max(scores),
        "lowest": min(scores),
    }

print(build_message("user", "  Explain embeddings  "))
print(score_summary([0.92, 0.87, 0.95, 0.78, 0.91]))
print(score_summary([]))
```

**Output**

```text
{'role': 'user', 'content': 'Explain embeddings'}
{'count': 5, 'average': 0.89, 'highest': 0.95, 'lowest': 0.78}
{'count': 0, 'average': None, 'highest': None, 'lowest': None}
```

The exact type check excludes `True` and `False`. The range check also rejects infinity and NaN because neither can satisfy both bounds. The function rounds the average only after adding all the scores.

## 26. Putting it together with an AI tool dispatcher

### How can one function choose which tool to run?

A **dispatcher** looks up a function by name and calls it. Here the caller chooses from three local functions. No model, network connection or API key is required.

1. Count words, optionally ignoring capital letters. Words are separated by whitespace, so punctuation stays attached.
2. Estimate the price of a token count at a fictional rate per 1,000 tokens.
3. Rank search results from highest to lowest score. This example expects a list of dictionaries with scores between zero and one.

Read the three small tools first. Then follow `call_tool` from the name lookup to the returned dictionary.

```python
import math

def tool_word_count(text, *, ignore_case=False):
    """Count total and distinct words in nonempty text."""
    if not isinstance(text, str) or not text.strip():
        raise ValueError("Text cannot be empty")
    if type(ignore_case) is not bool:
        raise ValueError("ignore_case must be True or False")

    if ignore_case:
        text = text.lower()
    words = text.split()
    return {"total": len(words), "unique": len(set(words))}


def tool_estimate_cost(tokens, rate_per_1k=0.002):
    """Estimate the cost in dollars for zero or more tokens."""
    if type(tokens) is not int or tokens < 0:
        raise ValueError("tokens must be a non-negative integer")
    if type(rate_per_1k) not in (int, float) or not math.isfinite(rate_per_1k):
        raise ValueError("Use a finite numeric rate")
    if rate_per_1k < 0:
        raise ValueError("The rate cannot be negative")

    cost = (tokens / 1000) * rate_per_1k
    if not math.isfinite(cost):
        raise ValueError("Cost is too large")
    return {"tokens": tokens, "cost_usd": round(cost, 6)}


def tool_rank_results(results, *, limit=2):
    """Return up to limit results, highest score first."""
    if type(limit) is not int or limit <= 0:
        raise ValueError("limit must be a positive integer")
    if not isinstance(results, list):
        raise ValueError("Expected a list of results")

    for item in results:
        if not isinstance(item, dict) or "score" not in item:
            raise ValueError("Each result needs a score")
        score = item["score"]
        if type(score) not in (int, float) or not (0 <= score <= 1):
            raise ValueError("Scores must be numbers from 0 to 1")

    ranked = sorted(results, key=lambda item: item["score"], reverse=True)
    return ranked[:limit]


TOOLS = {
    "word_count": tool_word_count,
    "estimate_cost": tool_estimate_cost,
    "rank_results": tool_rank_results,
}


def call_tool(name, *args, **kwargs):
    """Run a listed tool and report its result or an input error."""
    if not isinstance(name, str) or name not in TOOLS:
        return {"ok": False, "error": "Unknown tool"}

    tool = TOOLS[name]
    try:
        output = tool(*args, **kwargs)
    except (ValueError, TypeError, OverflowError) as err:
        return {"ok": False, "error": str(err)}

    return {"ok": True, "data": output}


results = [{"id": "d1", "score": 0.8}, {"id": "d2", "score": 0.95}]
print(call_tool("word_count", "AI builds on Python python", ignore_case=True))
print(call_tool("estimate_cost", 1500))
print(call_tool("rank_results", results, limit=1))
print(call_tool("rank_results", [{}]))
print(call_tool("estimate_cost", 100, -1))
print(call_tool("delete_files", "notes.txt"))
```

**Output**

```text
{'ok': True, 'data': {'total': 5, 'unique': 4}}
{'ok': True, 'data': {'tokens': 1500, 'cost_usd': 0.003}}
{'ok': True, 'data': [{'id': 'd2', 'score': 0.95}]}
{'ok': False, 'error': 'Each result needs a score'}
{'ok': False, 'error': 'The rate cannot be negative'}
{'ok': False, 'error': 'Unknown tool'}
```

### What happens during the first call?

- `name` receives `"word_count"`. The dictionary supplies the function `tool_word_count`.
- `args` holds the sentence in a one-item tuple. `kwargs` holds `{"ignore_case": True}`.
- `tool(*args, **kwargs)` passes the sentence and option to the selected function.
- Lowercasing makes `Python` and `python` count as one distinct word. The sentence still has five words in total.
- The caller can check `result["ok"]` before reading either `result["data"]` or `result["error"]`.

The final call stops at the name check. No file operation runs because the dictionary contains no such tool.
