# Python data types

## What is a data type?

- A **value** is a piece of data, such as `15` or `"Python"`.
- A **variable** is a name you give a value. In `age = 15`, the name is `age` and the value is `15`.
- A **data type** tells Python what kind of value it has and which operations it supports.

**Why do the same digits give different answers?**

```python
print(15 + 5)        # 20
print("15" + "5")    # 155
```

- Without quotes, Python adds two numbers. With quotes, Python joins two pieces of text.
- `15 + "5"` raises `TypeError` because Python cannot add an integer and a string directly. Use `15 + int("5")` for addition.

## How are Python data types classified?

- **No value yet** — use `None` when a result is missing.
- **One value** — a score, a name, a yes-or-no answer or a date.
- **Several items** — a list of marks, a pair of coordinates or a record with named fields.
- These are useful ways to think about your data. The groups overlap. For example, `"Python"` is one name and also a sequence of six characters.

### Quick reference for common built-in types

| Kind of data | Python type | Example | What it represents |
| --- | --- | --- | --- |
| Missing value | `NoneType` | `None` | A score that hasn’t arrived |
| Number | `int` | `15` | A whole number |
| Number | `float` | `3.15` | A number that can have a fractional part |
| Text | `str` | `"Hello"` | A sequence of characters |
| Boolean | `bool` | `True`, `False` | The answer to a yes-or-no question |
| Sequence | `list` | `[10, 20, 10]` | Items you can change by position |
| Sequence | `tuple` | `(10, 20)` | Items in fixed positions |
| Sequence | `range` | `range(1, 4)` | A pattern of whole numbers |
| Mapping | `dict` | `{"name": "Ana"}` | Values you look up by key |
| Set | `set` | `{"AI", "Python"}` | Distinct items |
| Set | `frozenset` | `frozenset([1, 2])` | A set whose members are fixed |
| Binary data | `bytes` | `b"AI"` | Binary data from a file or network |

- **Built-in** means you can use it straight away. All the examples in the table work without imports.
- The **standard library** includes tools that come with Python. For dates and times, import the types you need from the `datetime` module.

## How do I check a value’s type?

### What does `type()` tell me?

- `type(value)` tells you the exact type. Read `<class 'int'>` as “this value is an integer.”

```python
print(type(15))       # <class 'int'>
print(type(15.0))     # <class 'float'>
print(type("15"))     # <class 'str'>
print(type(True))     # <class 'bool'>
print(type(None))     # <class 'NoneType'>
```

**Why does Python show `<class 'int'>` instead of just `int`?**

- Every value in Python is an **object**. Its **class** tells you what kind of object it is. For example, `15` belongs to the `int` class, while `"15"` belongs to `str`.
- `type(15)` returns the class itself. When you print it, Python adds the angle brackets `< >` and the word `class` for display.
- Use `.__name__` to get just the class name as a string.

```python
print(type(15).__name__)    # int
print(type("15").__name__)  # str
```

- We’ll cover classes and objects in more detail in **Object-Oriented Programming (OOP)**.

### Can a variable’s type change?

- Python determines the type from the value while the program runs. This is called **dynamic typing**. You can reuse a name for a different kind of value.

```python
score = "95"
print(type(score))   # <class 'str'>

score = int(score)
print(type(score))   # <class 'int'>
print(score + 5)     # 100
```

- `int(score)` creates the number `95` from the text `"95"`. The `=` assigns that result back to `score`.

### When should I use `isinstance()`?

- Use `type()` to ask “What type is this?” Use `isinstance()` to ask “Does this value belong to this type?”
- Put the value first and the type second. Use `int` without quotes because you are naming the type.

```python
score = 95
print(isinstance(score, int))           # True
print(isinstance(score, str))           # False
print(isinstance(95.5, (int, float)))   # True
```

- The last line accepts either an integer or a float.
- One detail matters when checking numbers. Python treats `bool` as a special kind of `int`. Use `type(value) is int` when you need exactly an integer and want to exclude `True` and `False`.

```python
print(type(True))            # <class 'bool'>
print(isinstance(True, int))  # True
print(type(True) is int)      # False
```

## Missing values and yes-or-no answers

### How is `None` different from zero?

- `None` is a value Python uses to represent something missing. Its type is `NoneType`.
- A student waiting for a result has no score yet. A student who scored zero has a result.

```python
score = None
print(score is None)      # True

score = 0
print(score is None)      # False
print(score is not None)  # True
```

- Use `is None` to check for a missing result. `"None"` is a string containing four letters.
- `""` means empty text. `[]` means an empty list. Both are different from `None`.

### When should I use `==` and `is`?

- `==` compares values. Two separate lists with the same items in the same order compare equal.
- `is` checks whether both names refer to the very same object. Use `reply is None` to check for a missing reply.

```python
first = [80, 90]
second = [80, 90]
print(first == second)  # True
print(first is second)  # False
```

### What does `bool` mean?

- A **Boolean** has one of two values, `True` or `False`. Capital letters matter.
- A comparison produces a Boolean. Here `>=` means “greater than or equal to”.

```python
marks = 72
passed = marks >= 40
print(passed)        # True
print(type(passed))  # <class 'bool'>
```

### Why does `bool("False")` give `True`?

- `bool()` shows how Python treats a value in a condition such as `if`.
- Zero, `None` and empty strings or collections count as false. A non-empty string counts as true, even if its letters spell `False`.

```python
print(bool(False))    # False
print(bool("False"))  # True
print(bool(0))        # False
print(bool("0"))      # True
print(bool(""))       # False
print(bool(" "))      # True
print(bool([]))       # False
print(bool([0]))      # True
```

- `" "` contains one space. `[0]` contains one item. Neither is empty.
- To interpret a typed answer, compare the text with the answer you expect. Here `strip()` removes extra spaces and `lower()` makes the letters lowercase.

```python
answer = " YES "
print(answer.strip().lower() == "yes")  # True
```

## Numbers and text

### How do `int` and `float` differ?

- Use `int` for whole numbers such as `-3`, `0` and `15`.
- Use `float` for measurements or scores that may include a fraction, such as `36.5`. The decimal point makes `15.0` a float even though it equals `15`.

```python
print(15 == 15.0)     # True
print(3 + 0.5)        # 3.5
print(type(10 / 2))   # <class 'float'>
```

- Adding an integer to a float gives a float. Dividing two integers with `/` also gives a float.
- Python stores many decimal fractions approximately. For display, `.2f` shows two digits after the decimal point.

```python
total = 0.1 + 0.2
print(total)           # 0.30000000000000004
print(f"{total:.2f}")  # 0.30
```

### What is floor division?

- `/` gives the result of division. `//` rounds the result down to the nearest whole number.
- If you have 11 photos and put 2 on each page, you can fill 5 complete pages. One photo remains.

```python
print(10 / 2)    # 5.0
print(10 // 2)   # 5
print(11 / 2)    # 5.5
print(11 // 2)   # 5
print(-11 // 2)  # -6
```

- For negative numbers, down means towards the smaller number. The whole number just below `-5.5` is `-6`.

### When should a number stay as a string?

- A `str` stores text. Keep a roll number, PIN or product code as text when the digits are a label and leading zeros matter.
- A string is a **sequence**. Each character has a position, called an **index**, starting at `0`.

```python
roll_number = "0042"
print(roll_number)       # 0042
print(roll_number[0])    # 0
print(len(roll_number))  # 4
print(int(roll_number))  # 42
```

- `len()` counts the characters. Converting to an integer loses the two leading zeros.

## Collections

- A **collection** groups items together. Decide whether you need their positions, unique items or a label for each value.

### How do I choose between a list, tuple, set and dictionary?

| If you want to… | Choose | Example |
| --- | --- | --- |
| Keep marks in order, including repeated marks | `list` | `[80, 90, 80]` |
| Keep a pair of coordinates together | `tuple` | `(12.97, 77.59)` |
| Keep each hobby only once | `set` | `{"chess", "music"}` |
| Look up marks by subject | `dict` | `{"Math": 90, "English": 80}` |

### List — items you can change

- Use square brackets `[]`. Order matters and duplicates are allowed.
- `marks[0]` reads the first mark. Use `=` to replace it and `append()` to add one at the end.

```python
marks = [80, 90, 80]
print(marks[0])   # 80
marks[0] = 85
marks.append(95)
print(marks)      # [85, 90, 80, 95]
```

- `append()` changes the list and returns `None`. Writing `marks = marks.append(95)` would make `marks` refer to `None`.

### Tuple — items that stay in their positions

- A tuple keeps items in order. You can read them by index, but you cannot replace, add or remove items in that tuple.
- **Unpacking** gives each item its own name, in order.

```python
point = (12.97, 77.59)
latitude, longitude = point
print(point[0])    # 12.97
print(longitude)   # 77.59
```

- `point[0] = 13` raises `TypeError`. You can still assign a new tuple to the name `point`.
- **The comma makes a one-item tuple.** Parentheses alone just group the expression.

```python
print(type((5)))   # <class 'int'>
print(type((5,)))  # <class 'tuple'>
```

### How do I get the last item or the first two items?

- `[-1]` selects the last item. `[0:2]` takes positions `0` and `1`, stopping before position `2`. A slice keeps the original sequence type.

```python
print("cat"[-1], "cat"[0:2])            # t ca
print([1, 2, 3][-1], [1, 2, 3][0:2])    # 3 [1, 2]
print((1, 2, 3)[-1], (1, 2, 3)[0:2])    # 3 (1, 2)
```

### Range — a pattern of whole numbers

- `range(start, stop, step)` describes a sequence without building a full list. It includes the start and leaves out the stop.
- With one argument, `range(4)` starts at `0` and stops before `4`. The default step is `1`. Use `list()` here to see all the numbers.

```python
print(list(range(4)))         # [0, 1, 2, 3]
print(list(range(2, 6)))      # [2, 3, 4, 5]
print(list(range(2, 9, 2)))   # [2, 4, 6, 8]
print(list(range(5, 0, -1)))  # [5, 4, 3, 2, 1]
```

- In `range(2, 9, 2)`, start at 2, move forward by 2 and stop before 9. A negative step moves backwards.

### Set — unique items

- A set keeps each distinct item once. It has no guaranteed order, so you cannot ask for the first item with `hobbies[0]`.
- `add()` includes an item. `discard()` removes it if present. `in` checks whether an item is present.
- `sorted()` gives us a list in a predictable order for printing.

```python
hobbies = {"chess", "music", "chess"}
print(len(hobbies))          # 2
hobbies.add("reading")
hobbies.discard("music")
print("chess" in hobbies)    # True
print(sorted(hobbies))       # ['chess', 'reading']
```

**How can I compare two groups?**

- **Intersection** (`&`) finds students in both classes.
- **Union** (`|`) includes everyone in either class, counting each student once.
- **Difference** (`-`) keeps students in the first class who are missing from the second.

```python
python_class = {"Ana", "Ravi"}
ai_class = {"Ravi", "Sam"}

print(sorted(python_class & ai_class))  # ['Ravi']
print(sorted(python_class | ai_class))  # ['Ana', 'Ravi', 'Sam']
print(sorted(python_class - ai_class))  # ['Ana']
```

### Dictionary — values you look up by key

- A **mapping** connects a label, called a **key**, to a value. In `"marks": 92`, the key is `"marks"` and the value is `92`.
- A dictionary keeps keys in the order you first add them. A key can appear only once. Assigning to the same key updates its value.

```python
student = {"name": "Ana", "marks": 92}
print(student["name"])        # Ana
student["marks"] = 95
student["passed"] = True
print(student["marks"])       # 95
print(student.get("city"))    # None
print("name" in student)      # True
print("Ana" in student)       # False
```

- `student["city"]` raises `KeyError` because the key is missing. `get("city")` returns `None` by default.
- `in` checks the keys. `"Ana"` is a value. Use `"Ana" in student.values()` to check the values.
- Strings and integers work as keys. A list cannot be a dictionary key or a set member. It can be a dictionary value.

### What do empty brackets create?

```python
print(type([]))     # <class 'list'>
print(type(()))     # <class 'tuple'>
print(type({}))     # <class 'dict'>
print(type(set()))  # <class 'set'>
```

- **Use `set()` for an empty set.** Inside braces, `{"AI"}` is a set with one item. `{"topic": "AI"}` is a dictionary with one key and value.

### How do I read a list inside a dictionary?

- A single student can have several marks. Use the key `"marks"` to get the list, then an index to pick a mark.

```python
student = {"name": "Ana", "marks": [80, 95]}
print(student["marks"])      # [80, 95]
print(student["marks"][1])   # 95
```

## Changing a value or reassigning a variable

- **Mutable** means you can change the existing object. Lists, dictionaries and sets are mutable.
- **Immutable** means the object itself cannot be changed. Numbers, Booleans, strings, tuples, ranges and bytes are immutable.
- **Reassignment** means pointing a name at another value. You can reassign a variable in either case.

### Can a list inside a tuple change?

- A tuple fixes which items it holds. If one item is a list, you can still change the contents of that same list.

```python
record = ("Ana", [80, 90])
marks = record[1]
marks.append(95)
print(record)  # ('Ana', [80, 90, 95])
```

- `record[1]` still points to the same list. You added a mark to that list without replacing the tuple’s second item.

### Why did two lists seem to change together?

```python
marks = [80, 90]
saved = marks
marks.append(95)

print(marks)  # [80, 90, 95]
print(saved)  # [80, 90, 95]
```

- `saved = marks` gives the same list a second name. There is still only one list.
- Use `copy()` to make a separate list before editing it.

```python
marks = [80, 90]
saved = marks.copy()
marks.append(95)

print(marks)  # [80, 90, 95]
print(saved)  # [80, 90]
```

- `copy()` copies the outer list. If there are lists inside it, those inner lists are still shared.
- To copy the inner lists too, run `import copy` and use `saved = copy.deepcopy(marks)`.

### What happens with a string?

```python
name = "ana"
saved = name
name = name.upper()

print(name)   # ANA
print(saved)  # ana
```

- `upper()` returns uppercase text. Reassigning `name` leaves `saved` pointing at the original text.

## Converting between types

- **Type conversion**, also called **type casting**, means getting a value of another type from the original.
- `input()` returns text. If someone types `25`, Python gives you `"25"`. The next example uses that same text so you can run it without typing anything.

```python
age_text = "25"
print(age_text + "1")     # 251
print(int(age_text) + 1)  # 26
print(float("89.5"))      # 89.5
print("Age " + str(25))   # Age 25
```

### Does `int()` round a number?

- `int()` drops the fractional part of a float, moving towards zero. `round()` gives the nearest integer when called with one argument.

```python
print(int(4.9))     # 4
print(int(-4.9))    # -4
print(round(4.9))   # 5
```

- `int("4.9")` raises `ValueError` because the text contains a decimal point. Use `float("4.9")` to keep the fraction.
- `int("four")` also raises `ValueError`. Python expects digits here.

### Can I convert one collection into another?

```python
print(list("AI"))              # ['A', 'I']
print(tuple([10, 20]))         # (10, 20)
print(sorted(set([3, 1, 3])))  # [1, 3]
```

- `set()` removes the extra `3`. Then `sorted()` puts the remaining numbers in order and returns a list.

## Type hints

### How do I read a type hint?

- A **type hint** tells readers and tools such as VS Code what kind of value you expect. Read `age: int = 25` as “age should be an integer, and its current value is 25.”
- The colon introduces the expected type. The equals sign assigns a value. Writing only `age: int` gives the hint without assigning a value.

```python
age: int = 25
tags: list[str] = ["Python", "AI"]
reply: str | None = None

print(age + 1)         # 26
print(tags[0])         # Python
print(reply is None)   # True

reply = "Ready"
print(reply)           # Ready
```

- `list[str]` means a list whose items should all be strings. In a hint, `[str]` describes the item type. In `tags[0]`, the brackets select an item.
- In Python 3.10 and later, `|` means “or” in a type hint. `str | None` allows text or a missing reply. The final `= None` sets the starting value.

### Does a hint convert or check the value?

- Python alone does not enforce a variable’s type hint. VS Code may warn you about the next line, but Python still runs it.

```python
age: int = "25"
print(type(age))       # <class 'str'>
print(int(age) + 1)    # 26
```

- `int(age)` performs the conversion. The hint alone leaves `"25"` as text.
- **Pydantic** uses hints on model fields to check incoming values. **FastAPI** can use those models to check a request before your function runs.

## Dates, times and durations

- `date.today()` gives today’s local date. `datetime.now()` includes the local time as well.
- `fromisoformat()` reads text in a standard date or date-and-time format. `timedelta` represents a duration you can add or subtract.

```python
from datetime import date, datetime

today = date.today()
now = datetime.now()
print(type(today))  # <class 'datetime.date'>
print(type(now))    # <class 'datetime.datetime'>
```

- `"2026-12-25"` starts as text. Convert it to a date before adding seven days. In a date and time written together, `T` separates the two parts.

```python
from datetime import date, datetime, timedelta

day = date.fromisoformat("2026-12-25")
start = datetime.fromisoformat("2026-12-25T18:05:30")
print(day + timedelta(days=7))         # 2027-01-01
print(start + timedelta(minutes=45))   # 2026-12-25 18:50:30
```

## Text and bytes

### How do I convert between `str` and `bytes`?

- `str` holds text. `bytes` holds binary data, such as the contents of an uploaded file. The `b` in `b"Hello"` tells you the value is bytes.
- **UTF-8** is a set of rules for turning characters into bytes and back. `encode()` takes text to bytes. `decode()` takes bytes back to text.

```python
message = "Hello"
data = message.encode("utf-8")
print(data)          # b'Hello'
print(type(data))    # <class 'bytes'>

text = data.decode("utf-8")
print(text)          # Hello
print(type(text))    # <class 'str'>
```

- A character can take more than one byte. The rupee symbol is one character and takes three bytes in UTF-8.

```python
print(len("₹"))                  # 1
print(len("₹".encode("utf-8")))  # 3
```

- If a text file uploaded to FastAPI or an API response contains UTF-8 bytes, use `.decode("utf-8")` to read the text. Keep images and audio as bytes.

## How do these types work together in an AI application?

- Imagine a chat app storing messages in the order they were sent. Each message has a sender, called the `role`, and some text, called the `content`.
- A list keeps the order. Each dictionary holds one message. Other fields can store numbers, yes-or-no settings or a missing reply.

```python
request = {
    "messages": [
        {"role": "user", "content": "Explain Python lists."}
    ],
    "max_tokens": 100,
    "temperature": 0.5,
    "stream": False,
    "reply": None
}

messages = request["messages"]
first_message = messages[0]

print(type(request))             # <class 'dict'>
print(type(messages))            # <class 'list'>
print(first_message["content"])  # Explain Python lists.
print(request["reply"] is None)  # True
```

- `request["messages"]` looks up a key. `messages[0]` selects the first item. `first_message["content"]` reads the text inside that item.
- A **token** is a small piece of text. Here `max_tokens` is an integer that limits how many tokens the model can generate.
- `temperature` is a float setting for variation. `stream` is a Boolean that controls whether the reply arrives in pieces.
- `reply` starts as `None` because no answer has arrived. This example stores data locally and makes no API call.

### Is JSON the same as a Python dictionary?

- **JSON** is a text format applications use to exchange data. A dictionary is a Python value. The `json` module converts between them.
- `json.dumps()` writes a value as JSON text. `json.loads()` reads JSON text back into a Python value.

```python
import json

data = {"ready": True, "reply": None}
text = json.dumps(data)
print(type(text))      # <class 'str'>
print(text)            # {"ready": true, "reply": null}

result = json.loads(text)
print(type(result))    # <class 'dict'>
print(result["ready"])  # True
```

- JSON uses `true`, `false` and `null` where Python uses `True`, `False` and `None`.
- A JSON object becomes a dictionary. A JSON array such as `[10, 20]` becomes a list. The outer shape tells you whether to start with a key or an index.
