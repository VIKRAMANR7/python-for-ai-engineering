# Python syntax, variables and comments

- A **variable** gives a value a name. In `score = 72`, the name is `score` and the value is `72`.
- A **comment** is a note you leave in the code. Python ignores the text after `#` on that line.
- **Syntax** means the rules for writing code that Python can understand. Look at the colon and the spaces before the first `print()`.

```python
# A student needs at least 40 marks to pass.
score = 72

if score >= 40:
    print("Passed")

print("Score:", score)
```

**Output**

```text
Passed
Score: 72
```

- `if score >= 40:` asks “Is the score at least 40?” The first `print()` runs only when the answer is yes.
- The second `print()` starts at the left edge. It runs either way. Change `72` to `35` and you’ll see only `Score: 35`.
- The spaces that show which lines belong together are called **indentation**.

## Creating and updating variables

### What’s the difference between a name, a value and a type?

```python
name = "Vikraman"
age = 32

print(name)        # Vikraman
print("name")      # name
print(age)         # 32
print(type(age))   # <class 'int'>
print(type(name))  # <class 'str'>
```

- Without quotes, `name` tells Python to look up the value you saved. With quotes, `"name"` is the word itself.
- A **type** tells you what kind of value you have. Python calls a whole number an `int` and text a `str`.
- `print()` displays a result. In short examples, the comment beside it shows what you should see.

### What’s the difference between `=` and `==`?

```python
score = 72
print(score == 72)  # True
print(score == 40)  # False
print(score)        # 72
```

- One `=` gives a name to a value. This is called **assignment**.
- Two equal signs ask whether the values are equal. Asking the question leaves `score` unchanged.

### How can `score = score + 5` make sense?

```python
score = 72
score = score + 5
print(score)  # 77
```

- Read the right side first. Python looks up the current score, 72, and adds 5. Then it saves 77 under the name on the left.
- A piece of code that produces a value, such as `score + 5`, is an **expression**. The complete instruction `score = score + 5` is an **assignment statement**.
- You can shorten the same update to `score += 5`. Each line below starts with the result of the previous line.

```python
score = 72
score += 5
print(score)  # 77

score -= 2
print(score)  # 75
```

- The same idea works with multiplication and division. `price *= 2` doubles the price. `price /= 2` divides it by two.

### If I change a score, will the old score change too?

```python
score = 72
old_score = score
score += 5

print(old_score)  # 72
print(score)      # 77
```

- When Python reads `old_score = score`, both names refer to 72. The next line gives only `score` the new value 77. `old_score` still refers to 72.

### Can I give the same name a different kind of value?

```python
value = 42
print(type(value))  # <class 'int'>

value = "forty-two"
print(type(value))  # <class 'str'>
```

- Python works out the type from the value. You can give the same name a number and later give it text. This is called **dynamic typing**.
- If you still need the number for a calculation, keep the text under a separate name, such as `score_text`.

## Choosing names

### Which names can I use?

- Start with a letter or an underscore. After that, you can also use digits.
- Python treats capital and lowercase letters differently.

```python
age = 25
Age = 30
print(age, Age)  # 25 30
```

| Name | Can I use it? | Why? |
| --- | --- | --- |
| `first_score` | Yes | The underscore separates the words. |
| `score2` | Yes | The digit comes after a letter. |
| `2nd_score` | No | It starts with a digit. |
| `first score` | No | A space separates the words. |
| `first-score` | No | Python reads the hyphen as subtraction. |
| `class` | No | Python already uses this word as part of the language. |

- Words such as `if`, `else`, `for`, `def`, `class` and `return` are **keywords**. Python reserves them for particular jobs.
- For an ordinary variable, use lowercase words with underscores, such as `total_marks`. This style is called **snake_case**.

### Why do some names use capital letters?

```python
PASS_MARK = 40
student_score = 52
print(student_score >= PASS_MARK)  # True
```

- The student’s score can change from one student to another. The pass mark stays the same for this test.
- A value you plan to keep fixed is called a **constant**. Capital letters tell readers you intend to keep it fixed. Python still lets you change it.

### Why did `sum()` stop working?

- Python already gives you a function called `sum()`. It adds the numbers in a list.

```python
marks = [12, 15, 18]
total = sum(marks)
print(total)  # 45
```

- If you write `sum = 45`, the name `sum` now refers to the number 45. Calling `sum(marks)` then raises `TypeError` because Python can’t call a number like a function.
- Use names such as `total`, `items` and `user_text` so you can still use `sum()`, `list()` and `str()`. If you’ve already reused one of those names, rename the variable and run the corrected script from the beginning.

## Indentation and code blocks

### Where does an `if` block end?

- A **block** is a group of instructions that belong together. End the `if` line with a colon. Start the lines that belong to it four spaces farther to the right.

```python
age = 15

if age >= 18:
    print("You can vote.")
    print("Welcome!")

print("Done.")
```

**Output**

```text
Done.
```

- Since 15 is less than 18, Python skips both indented lines. Moving `print("Done.")` back to the left ends the block.
- **Four spaces** per level is the usual Python style. Python requires the lines in the same block to line up. Use spaces consistently so the code looks the same in different editors.

### What if I need to check something inside another check?

- Suppose a student can start a test only after signing in and choosing a subject.

```python
signed_in = True
subject = ""

if signed_in:
    print("Signed in")
    if subject:
        print("Start test")
    else:
        print("Choose a subject")
    print("Account ready")

print("Done")
```

**Output**

```text
Signed in
Choose a subject
Account ready
Done
```

- `subject` is empty, so the inner `if` fails. The `else` lines up with the `if` it belongs to.
- `print("Account ready")` moves back to four spaces. It still belongs to `if signed_in:`, so it runs whether or not a subject was chosen.
- This is a **nested block**, a block inside another block. If `signed_in` were `False`, you’d see only `Done`.

### Can I leave a block empty for now?

- A blank line or a comment alone won’t fill a block. Use `pass` to tell Python to do nothing there for now.

```python
age = 15

if age < 18:
    # Add a reminder here later.
    pass

print("Done")  # Done
```

### How do I fix an indentation error?

| Message | What to check |
| --- | --- |
| `IndentationError: expected an indented block` | Look just below the colon. Move the first instruction in the block to the right. |
| `IndentationError: unexpected indent` | Look for extra spaces at the beginning of a line that doesn’t start a new block. |
| `IndentationError: unindent does not match any outer indentation level` | When moving back to the left, line up with an earlier level. |
| `TabError` | Tabs and spaces can look alike but give conflicting indentation. Convert the indentation to spaces. |

- In VS Code, open the Command Palette and choose **Convert Indentation to Spaces** if tabs and spaces have become mixed.

### How do I split a long calculation across lines?

```python
total = (
    1200 * 3
    + 99    # delivery fee
    - 150   # discount
)
print(total)  # 3549
```

- Python keeps reading until it finds the closing `)`. Start with `1200 * 3`, add 99 for delivery and subtract 150 for the discount.
- You can also spread a list inside `[]` or a dictionary inside `{}` across several lines. The extra spaces here make one long instruction easier to read.

## Understanding errors

### Why does the order of the lines matter?

```python
price = 100
print(price)  # 100
price = 80
print(price)  # 80
```

- Python normally runs the instructions in a script from top to bottom. The first `print()` sees 100 because the change to 80 hasn’t happened yet.
- If you move the first `print(price)` above `price = 100` in a fresh script, Python raises `NameError`. It hasn’t seen a value for `price` yet.

### How can I tell what went wrong?

- A **syntax error** means Python can’t read an instruction as written. For example, `if score >= 40` needs a colon at the end. Python checks the syntax of the script before running it.
- A **runtime error** happens when Python reaches an instruction it can’t carry out. For example, `10 / 0` raises `ZeroDivisionError`. Earlier lines may already have run.
- A **logical error** means the program runs but gives the wrong answer. Look at the two ways of calculating the cost of three notebooks.

```python
price = 20
quantity = 3

print(price + quantity)  # 23
print(price * quantity)  # 60
```

- Each notebook costs ₹20. Three cost ₹60. Python can add or multiply these numbers, but only you know which calculation answers the question.
- When Python shows an error, read the last line for the error name and message. Check the line it points to and the line just above it. A missing closing bracket can make Python point farther down.

## Comments and docstrings

### How do I write a comment?

```python
# The first two attempts are free.
# Only later attempts count towards the fee.
attempts = 5
free_attempts = 2
paid_attempts = attempts - free_attempts
print(paid_attempts)  # 3
```

- Start each line of a longer comment with `#`. A comment beside an instruction is an **inline comment**. Leave two spaces before `#` to keep the note easy to read.
- You can temporarily skip a line while testing by putting `#` before it.
- A `#` inside quotes is part of the text.

```python
color = "#FF5733"
print(color)  # #FF5733
```

### What makes a comment useful?

```python
retries = 3  # Set retries to 3

# Limit retries so a slow service doesn't keep the user waiting.
retries = 3
```

- The first comment repeats the code. The second explains why there’s a limit. In your own program, keep the second version.

### Are triple quotes another way to write comments?

- Triple quotes create a string. It can take up one line or several lines. Python still reads it as text.
- A **function** is a named group of instructions you can run again. A string placed as the first statement inside a function can explain what the function does. This is called a **docstring**.

```python
def greet(name):
    """Return a short greeting for the given name."""
    return f"Hello, {name}!"

print(greet.__doc__)  # Return a short greeting for the given name.
```

- `def` creates the function. `return` sends a result back when someone calls it. `greet.__doc__` lets you read the description without running the function.
- A file or a class can have a docstring too. For ordinary notes beside your code, use `#`.

## Working with more than one variable

### How do I give two names their values on one line?

```python
name, score = "Ana", 85
print(name)   # Ana
print(score)  # 85
```

- Python matches the values in order. You can do the same thing with a list. Taking the items out and giving each one a name is called **unpacking**.

```python
student = ["Ana", 85]
name, score = student
print(name, score)  # Ana 85
```

- With two ordinary names on the left, you need exactly two items. One item gives `ValueError` because there aren’t enough values. Three give `ValueError` because there are too many.

### How do I swap two values?

```python
a, b = 10, 20
a, b = b, a
print(a, b)  # 20 10
```

- Before changing either name, Python reads `b, a` as `20, 10`. It then gives 20 to `a` and 10 to `b`.
- If you wrote `a = b` first and `b = a` on the next line, both names would end up with 20. The original 10 would already be gone.

### Why did adding an item to one list change the other?

```python
x = y = []
x.append("python")
print(x, y)      # ['python'] ['python']
print(x is y)    # True
```

- `x = y = []` creates one list with two names. `append()` adds an item to that list, so both names show the change. `is` checks whether the names refer to the same list.
- To start with two separate lists, write `[]` twice.

```python
m, n = [], []
m.append("python")
print(m, n)      # ['python'] []
print(m is n)    # False
```

- If you already have a list of scores and want to keep a copy before adding a new score, use `copy()`.

```python
scores = [72, 85]
backup = scores.copy()
scores.append(90)

print(scores)  # [72, 85, 90]
print(backup)  # [72, 85]
```

- Compare this with two names for the same number.

```python
p = q = 0
p += 1
print(p, q)  # 1 0
```

- Adding an item changes the list itself. Adding 1 to `p` gives `p` a new value. The number that `q` refers to stays the same.

## Where can I use a variable?

### Can I use a name after an `if` block or a loop?

```python
score = 72
result = "Failed"

if score >= 40:
    result = "Passed"

print(result)  # Passed
```

- An `if` block doesn’t keep its own separate set of names. You can still read `result` below it. Giving it a starting value also covers the case where the block is skipped.
- A `for` loop repeats a block for each item. Here we start at zero and add each score to the running total.

```python
total = 0
for score in [10, 20, 30]:
    total += score

print(total)  # 60
```

- If the list is empty, the loop never runs. We can still print `total` because we created it before the loop.

### Why does a name inside a function behave differently?

```python
message = "Welcome"

def show_result():
    message = "Passed"
    print(message)

show_result()
print(message)
```

**Output**

```text
Passed
Welcome
```

- The name inside the function is **local**. It belongs to that function. The name created at the top of the file is **global** to that file.
- The function uses its own `message`. The last line uses the one outside. Where a name is available is called its **scope**.
- To use a result outside a function, return it and save it under a name.

```python
def add_bonus(score):
    new_score = score + 5
    return new_score

final_score = add_bonus(72)
print(final_score)  # 77
```

- `new_score` belongs to the function. The line outside saves the returned number as `final_score`.

### What’s the difference between `None` and `del`?

```python
score = None
print(score)  # None

score = 72
backup = score
del score
print(backup)  # 72
```

- `score = None` keeps the name and gives it a value that can mean “no score yet.”
- `del score` removes the name. After that, `print(score)` would raise `NameError`. The separate name `backup` still works.

## Putting it together

### How do I build a study prompt from a topic?

```python
MAX_WORDS = 50

def build_prompt(topic):
    """Return a short study prompt."""
    # Use a familiar topic when the student leaves the field empty.
    if topic == "":
        topic = "Python variables"
    return f"Explain {topic} in {MAX_WORDS} words or fewer."

print(build_prompt("Python strings"))
print(build_prompt(""))
```

**Output**

```text
Explain Python strings in 50 words or fewer.
Explain Python variables in 50 words or fewer.
```

- The first call supplies a topic. The second supplies empty text, so the function chooses a topic for the student.
- The `f` before the quotes lets Python insert the values of `topic` and `MAX_WORDS` where it sees braces.
- The `return` statement has the same indentation as `if`, so both calls produce a prompt. If you moved `return` inside the `if` block, the first call would reach the end of the function and give you `None`.
