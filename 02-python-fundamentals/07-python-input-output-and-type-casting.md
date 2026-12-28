# Python input, output and type casting

- **Input** is information you give a program. **Output** is what the program gives you back.
- Suppose you type `5` and `7`. Why might Python display `57` instead of `12`?

```python
a = input("First number: ")
b = input("Second number: ")

print("Joined:", a + b)
print("Added:", int(a) + int(b))
```

**Example run**

```text
First number: 5
Second number: 7
Joined: 57
Added: 12
```

- `input()` gives you text. The first `+` joins `"5"` and `"7"`. The second `+` adds the numbers 5 and 7 because `int()` converts each piece of text first.
- Creating a value of one type from a value of another type is called **type conversion** or **type casting**.
- In the examples, `#` starts a comment. We’ll use it to show the expected result beside short lines of code.

## Displaying output with `print()`

### How do I display several values on one line?

```python
name = "Ana"
age = 25

print("Name:", name, "Age:", age)
print()
print("Ready!")
```

**Output**

```text
Name: Ana Age: 25

Ready!
```

- Separate the values with commas. Python displays each value as text and puts one space between them. The number stored in `age` is still an integer.
- `print()` on its own gives you the blank line before `Ready!`.

### Why did I get `None` after printing a message?

```python
message = print("Hello")
print(message)
```

**Output**

```text
Hello
None
```

- The first line displays `Hello`. The value `print()` gives back to the program is `None`, so that’s what gets saved in `message`.
- To keep the greeting for later, write `message = "Hello"` first. Then use `print(message)` whenever you want to display it.

### How do I change the spaces between values?

```python
print("2026", "12", "28")
print("2026", "12", "28", sep="-")
print("Py", "th", "on", sep="")
```

**Output**

```text
2026 12 28
2026-12-28
Python
```

- `sep` is short for **separator**. It goes between the values, so you get two hyphens for three parts of a date.
- `sep=""` puts nothing between the pieces. It doesn’t remove spaces already inside a string.

### How do I keep the next `print()` on the same line?

```python
print("Loading", end="...")
print("Done!")
print("Ready", "Set", "Go", sep=" → ", end="!\n")
```

**Output**

```text
Loading...Done!
Ready → Set → Go!
```

- `end` controls what comes after the last value. Normally it’s `"\n"`, which moves the next output to a new line.
- The first call ends with three dots instead. The next call starts immediately after them. In the last line, `sep` puts arrows between the words and `end` adds one exclamation mark and a line break.

### When does `flush=True` help?

- A program may hold on to some text before sending it to the screen. If you display a progress message without a line break, it might appear only after the work finishes.

```python
import time

print("Loading", end="...", flush=True)
time.sleep(1)
print("Done!")
```

**Output**

```text
Loading...Done!
```

- `flush=True` asks Python to send out any waiting text now. `time.sleep(1)` pauses the program for one second so you can see the effect in a terminal. An editor or notebook may still control when the text appears.
- The same idea helps when an AI reply arrives a few words at a time. For ordinary lines of output, you can leave `flush` out.

### Why does `print(*items)` look different from `print(items)`?

```python
items = ["Python", "SQL", "FastAPI"]
print(items)
print(*items)
print(*items, sep=" | ")
```

**Output**

```text
['Python', 'SQL', 'FastAPI']
Python SQL FastAPI
Python | SQL | FastAPI
```

- `print(items)` receives one list. The brackets and quotes show how the list is arranged.
- The `*` gives `print()` each item separately. This is called **unpacking**. The last line works like `print("Python", "SQL", "FastAPI", sep=" | ")`.

## Combining text and numbers

### Should I use commas, `+` or an f-string?

```python
age = 25

print("Age:", age)         # Age: 25
print("Age: " + str(age))  # Age: 25
print(f"Age: {age}")       # Age: 25
```

- Commas are useful when you want to display several values quickly.
- To join pieces of text with `+`, both pieces must be strings. `str(age)` gives `"25"`. You supply the space after the colon yourself.
- The `f` before the quotes lets you put a value or a calculation inside `{}`. You can also save the finished sentence.

```python
score = 18
total = 20
message = f"You scored {score} out of {total} ({score / total:.1%})."
print(message)  # You scored 18 out of 20 (90.0%).
```

- `score / total` gives `0.9`. After the colon, `.1%` displays that value as a percentage with one decimal place. Use `.2f` for two ordinary decimal places, as in `f"{3.5:.2f}"`, which gives `"3.50"`.

### Why does a name look right but fail a comparison?

```python
name = "Ana "
print(name == "Ana")  # False
print(repr(name))     # 'Ana '
print(len(name))      # 4
```

- There’s a space after the last letter. `str(name)` keeps that space. It’s just hard to see at the end of a printed line.
- `repr()` puts quotes around a string so you can see where it ends. It also makes a line break visible as `\n`.

```python
text = "Hello\nWorld"
print(str(text))
print(repr(text))
```

**Output**

```text
Hello
World
'Hello\nWorld'
```

## Reading input with `input()`

### Where do I type my answer?

```python
name = input("Your name: ")
print(f"Hello, {name}!")
```

**Example run**

```text
Your name: Vikraman
Hello, Vikraman!
```

- The question inside `input()` is called a **prompt**. Python displays it and waits. Type your answer without quotes and press Enter. Only the answer is saved in `name`.
- In a **Jupyter notebook**, run the cell, click the input box if needed, type your answer and press Enter. The box may appear near the cell or elsewhere in your editor. The cell keeps waiting until you answer.
- `input()` also works without a question. That’s useful on coding websites that supply the input and expect only the requested output.

```python
number = int(input())
print(number * 2)
```

**Input**

```text
12
```

**Output**

```text
24
```

### What happens if I just press Enter?

```python
answer = input("Your answer: ")
print(repr(answer))
print(len(answer))
```

**Example run** — press Enter without typing anything.

```text
Your answer:
''
0
```

- `input()` removes the line break from pressing Enter. With nothing before it, you get an empty string, `""`. You still have a string, so its length is zero.
- If you type three spaces before pressing Enter, the length is 3. Those spaces are part of your answer.

### How do I remove extra spaces?

```python
raw = "  Ana  Rao  "
name = raw.strip()

print(repr(raw))   # '  Ana  Rao  '
print(repr(name))  # 'Ana  Rao'
```

- `strip()` removes spaces, tabs and line breaks from both ends. The two spaces between the names stay where they are.
- Save the result. Calling `raw.strip()` on its own leaves `raw` unchanged.

```python
name = input("Your name: ").strip()
if name:
    print("Hello,", name)
else:
    print("Please enter a name.")
```

**Example run** — press Enter without typing a name.

```text
Your name:
Please enter a name.
```

- Read `input(...).strip()` from left to right. First get the answer, then clean its ends. An answer made entirely of spaces becomes empty too.

## Converting values

### Does converting a value change the original?

```python
age_text = "25"
age = int(age_text)

print(repr(age_text), type(age_text))  # '25' <class 'str'>
print(age, type(age))                  # 25 <class 'int'>
print("Next year:", age + 1)           # Next year: 26
```

- `int(age_text)` gives you a number. The text in `age_text` stays as it was.
- If you no longer need the text, you can reuse the same name with `age_text = int(age_text)`. A name like `age` makes the new meaning easier to follow.

### How do I read a whole number or a decimal number directly?

```python
age = int(input("Age: "))
height = float(input("Height in metres: "))

print("Next year:", age + 1)
print(f"Height: {height:.2f} m")
```

**Example run**

```text
Age: 25
Height in metres: 1.7
Next year: 26
Height: 1.70 m
```

- Read `int(input("Age: "))` from the inside out. The inner call gives `"25"`. The outer call turns it into `25`.
- `float()` accepts a decimal point. Both `int(" 25 ")` and `float(" 1.7 ")` already accept spaces at the ends.
- These short forms assume the user enters a suitable number. We’ll handle invalid answers below.

### When does Python convert a value automatically?

```python
print(5 + 2.5)        # 7.5
print(True + 5)       # 6
print(int("5") + 2)   # 7
print("5" + str(2))   # 52
```

- When you add an integer and a float, Python handles the change to a float for you. This is **implicit conversion**. Very large integers can lose digits when converted to floats.
- In arithmetic, `True` counts as 1 and `False` as 0.
- With `"5" + 2`, Python has no rule for adding text and an integer together. You get `TypeError`. Calling `int()` or `str()` yourself is **explicit conversion**.

### Which conversion should I use?

| What you need | Example | Result |
| --- | --- | --- |
| A whole number | `int("42")` | `42` |
| A number that can have a fractional part | `float("3.5")` | `3.5` |
| Text | `str(42)` | `"42"` |
| A true or false check | `bool("")` | `False` |
| A list of characters | `list("AI")` | `['A', 'I']` |
| A tuple with the same items | `tuple([10, 20])` | `(10, 20)` |
| A set of distinct items | `set([2, 1, 2])` | The values `1` and `2`, in no guaranteed order |

- A **list** lets you change its items. A **tuple** keeps its positions fixed. A **set** keeps one copy of each distinct item.
- `list("12 45")` gives separate characters, including the space. To get whole numbers from a line of text, start with `split()`.

### When should I leave digits as text?

```python
code = "0042"
print(code)       # 0042
print(int(code))  # 42
```

- If each digit matters, keep the text. This applies to phone numbers, postal codes, roll numbers and one-time passwords. Convert a quantity when you need to calculate with it.

## Reading several values on one line

### Why does `split()` work better than `split(" ")` for extra spaces?

```python
line = " 12  45 7 "
print(line.split())     # ['12', '45', '7']
print(line.split(" "))  # ['', '12', '', '45', '7', '']
print("   ".split())    # []
```

- With no argument, `split()` treats a run of spaces or tabs as one break and ignores whitespace at the ends.
- `split(" ")` cuts at every single space. Two spaces in a row leave an empty piece between them. Trying to convert that piece with `int("")` would fail.
- If someone types `12,45,7`, use `split(",")`. Plain `split()` won’t cut at commas.

### How do I read exactly two numbers?

```python
first, second = input("Two numbers: ").split()
a = int(first)
b = int(second)
print("Total:", a + b)
```

**Example run**

```text
Two numbers: 10 20
Total: 30
```

- `split()` gives you `["10", "20"]`. The first piece goes to `first` and the second to `second`. This is another example of unpacking.
- If you type only `10`, there aren’t enough pieces for the two names. With `10 20 30`, there are too many. Both raise `ValueError` before Python gets to `int()`.

### What if I don’t know how many numbers there will be?

- Start with an empty list. Take one piece of text at a time, convert it and add it to the list.

```python
parts = "12 45 7".split()
numbers = []

for part in parts:
    numbers.append(int(part))

print(parts)         # ['12', '45', '7']
print(numbers)       # [12, 45, 7]
print(sum(numbers))  # 64
```

- The first time through the loop, `part` is `"12"`. The list becomes `[12]`. After the next two turns, it holds `[12, 45, 7]`.
- A **list comprehension** writes the same steps in one line.

```python
parts = "12 45 7".split()
numbers = [int(part) for part in parts]
print(numbers)  # [12, 45, 7]
```

- Read `for part in parts` first. For each piece, calculate `int(part)`. The square brackets collect the answers into a new list.

### How do I read `map(int, input().split())`?

```python
numbers = list(map(int, input().split()))
print(numbers)
print(sum(numbers))
```

**Input**

```text
12 45 7
```

**Output**

```text
[12, 45, 7]
64
```

- `input()` reads the line. `split()` breaks it into three strings. `map(int, ...)` applies `int` to each piece as it’s requested. `list()` collects the results so you can use them again.
- Write `int` inside `map`. You’re giving it the function to use. Writing `int()` would call the function immediately and give `0`.
- When the question promises exactly two integers, you can put the results straight into two names.

```python
a, b = map(int, input().split())
print(a + b)
```

**Input**

```text
10 20
```

**Output**

```text
30
```

- A blank line gives no pieces. `list(map(int, "".split()))` gives `[]` and `sum([])` gives `0`. If at least one number is required, check that the list has an item before accepting the total.

## Handling invalid input

### Why does `int(3.9)` work but `int("3.9")` fail?

```python
print(int(3.9))      # 3
print(int(-3.9))     # -3
print(float("3.9"))  # 3.9
```

- Given a float, `int()` drops the fractional part and moves towards zero. It doesn’t round to the nearest whole number.
- Given text, `int()` expects a whole number. The decimal point in `"3.9"` makes it invalid. Use `float("3.9")` to keep the fraction. Use `int(float("3.9"))` only when you deliberately want to discard it.

### What’s the difference between `ValueError` and `TypeError`?

| Expression | Error | Why it fails |
| --- | --- | --- |
| `int("hello")` | `ValueError` | Text is allowed, but these letters don’t form a whole number. |
| `int("")` | `ValueError` | There are no digits. |
| `float("1,000.5")` | `ValueError` | The comma isn’t allowed here. |
| `float("₹50")` | `ValueError` | The currency symbol is part of the text. |
| `int(None)` | `TypeError` | `None` is the wrong kind of value for `int()`. |
| `"Age: " + 25` | `TypeError` | You can’t join a string and an integer with `+`. |

### Can I use `isdigit()` to check every number?

```python
print("42".isdigit())    # True
print("-5".isdigit())    # False
print("3.5".isdigit())   # False
print(" 42 ".isdigit())  # False
print(int("-5"))         # -5
print(int(" 42 "))       # 42
```

- `isdigit()` asks whether the string contains one or more digits and nothing else. A minus sign, space or decimal point makes the answer false.
- If the question is “Can Python turn this into an integer?”, try the conversion itself.

### How do I check a rating from 1 to 5?

```python
raw = input("Rating (1 to 5): ")

try:
    rating = int(raw)
except ValueError:
    print("Please enter a whole number.")
else:
    if 1 <= rating <= 5:
        print(f"Saved rating: {rating}/5")
    else:
        print("Rating must be between 1 and 5.")
```

**Example run**

```text
Rating (1 to 5): 4
Saved rating: 4/5
```

- `try` contains the line that might fail. If you enter `four`, `int()` raises `ValueError` and Python runs the `except` block.
- The first `else` belongs to `try`. It runs only when the conversion succeeds. The second `else` belongs to `if` and handles numbers outside the allowed range.

| You enter | Can Python make an integer? | Can the app save this rating? |
| --- | --- | --- |
| `4` | Yes | Yes |
| `0` or `6` | Yes | No, it must be between 1 and 5. |
| `4.5` or `four` | No | No, enter a whole number. |
| Nothing | No | No, enter a whole number. |

### How do I ask again after a mistake?

```python
while True:
    raw = input("Rating (1 to 5): ")
    try:
        rating = int(raw)
    except ValueError:
        print("Please enter a whole number.")
        continue

    if 1 <= rating <= 5:
        break
    print("Rating must be between 1 and 5.")

print(f"Saved rating: {rating}/5")
```

**Example run**

```text
Rating (1 to 5): four
Please enter a whole number.
Rating (1 to 5): 8
Rating must be between 1 and 5.
Rating (1 to 5): 5
Saved rating: 5/5
```

- `while True` repeats the indented lines. `continue` goes straight back to the question after invalid text. If the number is outside the range, Python reaches the bottom of the loop and asks again.
- `break` leaves the loop when the rating is valid. The final `print()` sits outside the loop, so it runs only once.

### How do I reuse the same conversion in several places?

- Suppose you’re reading answers that have already been saved. You can’t ask the person to type them again. Write a function that returns a number when possible and a value of your choice when conversion fails.

```python
def to_int(text, default=None):
    """Convert text to an integer or return the chosen default."""
    try:
        return int(text.strip())
    except ValueError:
        return default

print(to_int(" 42 "))            # 42
print(to_int("-7"))              # -7
print(to_int("0"))               # 0
print(to_int("3.5"))             # None
print(to_int("abc"))             # None
print(to_int("", default=100))   # 100
```

- `text` is the string you supply. `default=None` means the function returns `None` for invalid text unless you choose a different result. `return` sends that result back to the caller.
- `int()` already accepts spaces at the ends. The `strip()` here makes the cleaning step visible. This function expects text.
- Keep `None` when zero is a real answer. Check `if result is None:` to spot failed conversions without rejecting `0`.

## Passing values from the terminal

### How does `sys.argv` differ from `input()`?

- With `input()`, you answer a question after the program starts. With `sys.argv`, you give the program the values when you start it.
- Save this example in a file called `calc.py`. It accepts the word `add` followed by two whole numbers.

```python
import sys

if len(sys.argv) != 4 or sys.argv[1] != "add":
    print("Use: python3 calc.py add 10 25")
else:
    try:
        first = int(sys.argv[2])
        second = int(sys.argv[3])
    except ValueError:
        print("Please enter two whole numbers.")
    else:
        print("Total:", first + second)
```

- Run this command in the terminal from the folder containing `calc.py`. If you usually start Python with `python`, use that in place of `python3`.

```bash
python3 calc.py add 10 25
```

**Output**

```text
Total: 35
```

| Position | Value in this command | Meaning |
| --- | --- | --- |
| `sys.argv[0]` | `"calc.py"` | The script name, which may include a path |
| `sys.argv[1]` | `"add"` | The requested operation |
| `sys.argv[2]` | `"10"` | First number as text |
| `sys.argv[3]` | `"25"` | Second number as text |

- The script name counts too, so there are four items. If the count is wrong, `or` skips the second check. That keeps the program from looking for a missing item.
- Run this example as a script. A Jupyter notebook can have its own startup arguments.

## Using input in an AI app

### Why does `bool("false")` turn a setting on?

```python
print(bool("false"))  # True
print(bool("0"))      # True
print(bool(""))       # False
```

- `bool()` checks whether a string contains anything. To understand the answer, clean the text and compare it with the words your app accepts.
- Suppose `stream` controls whether an AI reply appears a few words at a time. We’ll accept `true` or `yes` to turn it on, and `false` or `no` to turn it off.

```python
raw_stream = "  False  "
answer = raw_stream.strip().lower()

if answer in ("true", "yes"):
    stream = True
elif answer in ("false", "no"):
    stream = False
else:
    stream = None

if stream is None:
    print("Choose yes or no.")
else:
    print("Stream:", stream)
```

**Output**

```text
Stream: False
```

- With `"maybe"`, neither group matches. The program asks for a clear answer. A definite `False` remains a valid choice.

### How do I check a decimal setting before using it?

- Imagine a form that accepts a temperature setting from 0 to 2, including both ends. The setting controls how much the AI’s replies can vary. The allowed range here belongs to this example.

```python
raw = input("Temperature (0 to 2): ")

try:
    temperature = float(raw)
except ValueError:
    print("Enter a number such as 0.2.")
else:
    if 0 <= temperature <= 2:
        print(f"Temperature: {temperature}")
    else:
        print("Choose a value from 0 to 2.")
```

**Example run**

```text
Temperature (0 to 2): 0.2
Temperature: 0.2
```

- `0` is a valid choice. Checking `if temperature:` would wrongly reject it.
- `float()` also accepts special text such as `"nan"` and `"inf"`. Neither passes the range check above. Converting the answer tells you whether Python can read it. The range check tells you whether the app can use it.
