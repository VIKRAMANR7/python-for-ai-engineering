# Python Booleans and None

- A **Boolean** answers a yes-or-no question. Python calls this type `bool`. Its two values are `True` and `False`.
- What if a student hasn’t taken a test yet? We can’t say whether they passed or failed. We can use `None` to show that we don’t have a result yet.

```python
passed = None
print(passed)  # None

score = 35
passed = score >= 40
print(passed)  # False
```

- At first we didn’t know the answer. Once we had the score, we could ask “Is 35 at least 40?” The answer was no.
- `print()` displays a result. The text after `#` is a **comment**. Python ignores it.

## Working with Booleans

### Does it matter if I put quotes around `True`?

- Yes. Quotes turn `True` into text. Use `type()` to see what kind of value Python has.

```python
print(type(True))    # <class 'bool'>
print(type(False))   # <class 'bool'>
print(type("True"))  # <class 'str'>
print(type(None))    # <class 'NoneType'>
```

- Write `True`, `False` and `None` with a capital first letter. Python treats `true` as a name. If you haven’t given that name a value, you’ll get a `NameError`.

### How do I use a Boolean to decide what happens next?

```python
is_ready = True

if is_ready:
    print("Starting")
else:
    print("Please wait")
```

**Output**

```text
Starting
```

- `if` checks the condition that follows it. The spaces at the start of the next line show which instruction belongs to that condition.
- Change `is_ready` to `False` and Python runs the line under `else` instead.
- When `is_ready` already holds a Boolean, `if is_ready:` asks the whole question. Writing `if is_ready == True:` repeats it. Use `if not is_ready:` to check the opposite.

## Comparing values

### What’s the difference between `=` and `==`?

- `score = 72` saves the number 72 under the name `score`. The expression `score == 72` asks whether the score is 72.

```python
score = 72

print(score == 72)   # True
print(score != 100)  # True
print(score >= 40)   # True
print(score < 50)    # False
print("AI" in "Python for AI")  # True
```

- `!=` means “is different from.” The symbols `>` and `<` mean “greater than” and “less than.” Add `=` to include the boundary. A score of exactly 40 passes the check `score >= 40`.

### Can I check both ends of a range at once?

```python
x = 5

print(1 < x < 10)          # True
print(0 <= x <= 5)         # True
print(1 < x > 10)          # False
```

- Read `1 < x < 10` as “`x` is greater than 1 and less than 10.” Python checks the middle value only once.
- `0 <= x <= 5` includes both 0 and 5. In `1 < x > 10`, the two comparisons face different ways. This asks whether `x` is greater than **both** 1 and 10.

### How do I check whether something is missing from a list?

```python
subjects = ["Python", "SQL"]
print("SQL" in subjects)          # True
print("Java" not in subjects)     # True
print("thon" in "Python")         # True
```

- With a list, `in` looks for a matching item. With text, it looks for a matching piece of text. `not in` asks the opposite question.
- Python can join different comparisons too. For example, `False == False in [False]` checks both `False == False` and `False in [False]`. If you meant to look up the result of the first comparison, write `(False == False) in [False]`. That looks for `True` and gives `False`.

### What’s the difference between `==` and `is`?

```python
a = [1, 2]
b = [1, 2]
c = a

print(a == b)  # True
print(a is b)  # False
print(a is c)  # True

c.append(3)
print(a)       # [1, 2, 3]
print(b)       # [1, 2]
```

- We made two lists with the same contents. `==` checks whether their values are equal. `is` checks whether the two names refer to the very same list.
- `c = a` gives the first list another name. Adding 3 through `c` changes the list you see through `a` too. The separate list `b` stays as it was.

| Check | Question it asks | Answer after adding 3 |
| --- | --- | --- |
| `not a` | Would the list count as false here? | `False` |
| `a != b` | Are the contents different? | `True` |
| `a is not b` | Are these separate lists? | `True` |
| `3 not in b` | Is 3 missing from the second list? | `True` |

### Why does `True + True` give `2`?

- Python builds `bool` on top of `int`. In arithmetic, `True` counts as 1 and `False` counts as 0.

```python
print(isinstance(True, int))  # True
print(type(True) is int)      # False
print(True == 1, False == 0)  # True True
print(True + True)            # 2
print(False * 10)             # 0
```

- `isinstance(True, int)` includes types built on `int`. Use `type(value) is int` when you need exactly the built-in integer type.
- A number can also pass a condition. See how Python treats the number 1.

```python
value = 1
print(bool(value))         # True
print(value == True)       # True
print(value is True)       # False
print(type(value) is bool) # False
```

- Both `if value:` and `if value == True:` would run here. Use `type(value) is bool` if you need to check that the input is actually a Boolean.

### How can I count students who scored at least 70?

```python
scores = [85, 40, 92, 61]
passed = sum(s >= 70 for s in scores)
print(passed)  # 2
```

- Read `s >= 70 for s in scores` as “for each score, check whether it’s at least 70.” The answers are `True`, `False`, `True` and `False`. Adding them gives `1 + 0 + 1 + 0`.
- There’s another place where equality matters. A set keeps one copy of equal values. A dictionary uses a **key** to look up a value. The keys `1`, `1.0` and `True` all lead to the same entry.

```python
print(len({1, 1.0, True}))    # 1
print({1: "one", True: "yes"})  # {1: 'yes'}
```

- The dictionary first stores `"one"` under `1`. Saving `"yes"` under `True` updates that entry.

## Truthy and falsy values

### What happens when I use a number or a list after `if`?

- Python can decide whether to run an `if` block even when you give it something other than a Boolean. A value that makes the block run is called **truthy**. A value that makes Python skip it is called **falsy**.
- `bool(value)` shows which way the decision goes. With nothing inside the parentheses, `bool()` gives `False`.

```python
print(bool())      # False
print(bool(None))  # False
print(bool(0))     # False
print(bool(-10))   # True
print(bool(0.0))   # False
```

- Zero counts as false. Every negative number counts as true.
- Common empty values include `""`, `[]`, `()`, `{}`, `set()` and `range(0)`. Each gives `False` when passed to `bool()`.

### Why does `bool("False")` give `True`?

```python
print(bool(""))           # False
print(bool("False"))      # True
print(bool("0"))          # True
print(bool(" "))          # True
print(bool([]))           # False
print(bool([0]))          # True
print(bool([False]))      # True
print(bool([None]))       # True
print(bool(float("nan"))) # True
```

- Python checks whether the string has any characters. `"False"` has five. Even a single space counts as a character.
- A list containing `False` still has one item. Compare `bool([False])` with `bool([])`.
- `float("nan")` is a special float meaning “not a number.” It counts as true, so `bool()` can’t tell you whether a reading is usable.

## Converting text into Booleans

### How do I tell “no” apart from an answer I don’t recognise?

- `input()` gives you text. If someone types `"no"`, `bool("no")` gives `True` because the text isn’t empty.
- First use `strip()` to remove spaces at both ends. Then use `lower()` to change capital letters to lowercase.

```python
raw = "  NO  "
answer = raw.strip().lower()
print(answer)  # no

if answer in ("yes", "y", "true", "1"):
    result = True
elif answer in ("no", "n", "false", "0"):
    result = False
else:
    result = None

print(result)  # False
```

- `elif` means “if the previous check failed, try this one.” If neither group matches, `else` runs.
- With `"maybe"`, the result is `None`. We can ask again without treating an unclear answer as a definite no.

## Working with `and`, `or` and `not`

### Do these words always give me a Boolean?

- `not` always gives `True` or `False`. It reverses the answer to a condition.
- `and` and `or` give you one of the values you supplied. With two Booleans, the answer is therefore a Boolean.

```python
print(True and False)  # False
print(True or False)   # True
print(not False)       # True
print(10 and 20)       # 20
print(10 or 20)        # 10
```

- For `and`, both sides must pass for the whole condition to pass. If the first value fails, Python returns it immediately. Otherwise it returns the second value.
- For `or`, one passing value is enough. If the first value passes, Python returns it immediately. Otherwise it returns the second value.

```python
print(not "hi")           # False
print(not 0)              # True

print(repr("" and "fallback"))  # ''
print("hello" and "world")  # world
print(0 and 10)           # 0
print(5 and 0)            # 0

print("" or "Guest")      # Guest
print("Ana" or "Guest")   # Ana
print([] or [1, 2])       # [1, 2]
```

- `repr()` adds quotes around the empty string so you can see it. `"Ana" or "Guest"` keeps `"Ana"` because it already contains text. Wrap the whole expression in `bool()` if you only need a yes-or-no answer.

### Why does `role == "admin" or "editor"` let a guest through?

```python
role = "guest"

print(role == "admin" or "editor")                  # editor  (truthy! bug!)
print(role == "admin" or role == "editor")          # False   (fixed)
print(role in ("admin", "editor"))                  # False   (cleaner fix)
```

- The first line checks only whether `role` equals `"admin"`. For a guest that gives `False`, leaving `False or "editor"`. The result is `"editor"`, and that text passes an `if` check.
- The second line repeats the comparison. The last line asks whether the role is in the pair of allowed roles.

### Which check happens first?

- Comparisons such as `==` and `in` group together first. Then comes `not`, followed by `and`, then `or`. Parentheses let you choose a different grouping.

```python
print(True or False and False)    # True   (runs as True or (False and False))
print((True or False) and False)  # False
print(not False and True)         # True   (runs as (not False) and True)
print(not (False and True))       # True
```

- In the first line, `True` is enough for `or` to succeed. In the second, the parentheses give `True`, leaving `True and False`.

### How can a check prevent an error?

```python
count = 0
print(count != 0 and 100 / count > 5)  # False (never divides by zero)

user = None
print(user is not None and user.startswith("A"))  # False (never calls .startswith on None)
```

- `count != 0` gives `False`. Python already knows that both checks can’t pass, so it skips the division. Putting the division first would raise `ZeroDivisionError`.
- In the second example, Python skips `startswith()` because there’s no name to check. Stopping as soon as the answer is known is called **short-circuiting**.

### Can I use `&` and `|` instead?

```python
print(5 and 3)  # 3
print(5 & 3)    # 1
print(5 or 3)   # 5
print(5 | 3)    # 7
```

- With integers, `&` and `|` compare individual binary digits. Write 5 as `101` and 3 as `011`. Only the last position has a 1 in both numbers, giving `001`. Every position has a 1 in at least one number, giving `111`.
- Both sides are evaluated with `&` and `|`. Use `and` and `or` for checks like the division example above.

## Checking several values at once

### When should I use `all()` or `any()`?

- Use `all()` to ask whether every item passes. Use `any()` to ask whether at least one passes.

```python
nums = [2, 4, 6]

print(all([True, True]))               # True
print(all([True, False]))              # False
print(any([False, True]))              # True
print(any([False, False]))             # False

print(all(n % 2 == 0 for n in nums))   # True  (every number is even)
print(any(n > 5 for n in nums))        # True  (at least one is above 5)
```

- `n % 2` gives the remainder after dividing by 2. Every number in the list leaves zero, so every number is even. Only 6 is above 5, but one match is enough for `any()`.
- `all()` stops at the first failure. `any()` stops at the first success.

### Why does `all([])` give `True`?

```python
print(all([]))  # True
print(any([]))  # False
```

- Think of `all()` as asking “Did we get through the list without finding a failure?” An empty list contains no failures.
- `any()` needs to find at least one success. An empty list contains none.
- Suppose you want to say “everyone passed” only when at least one student took the test. Check that you have scores first.

```python
scores = []
all_passed = bool(scores) and all(s >= 40 for s in scores)
print(all_passed)  # False
```

- `bool(scores)` gives `False`, so Python skips the second check. With `[40, 72]`, both checks pass.

## Understanding `None`

### How is `None` different from `False`, `0` and `""`?

- `False` can mean a student failed. `0` can be their actual score. `""` can be a comment they left blank. `None` is a special value you can use when you don’t have a result yet.

```python
print(None == None)   # True
print(None == False)  # False
print(None == 0)      # False
print(None == "")     # False
print(bool(None))     # False
```

- All four count as false in a condition. That doesn’t make them all equal.
- `None + 1` and `None < 0` both raise `TypeError`. Check whether a score is available before doing maths with it.

### Is a name set to `None` the same as a name I never created?

```python
name = None
print(name)  # None
```

- Python knows what `name` refers to. If you try `print(age)` before giving `age` a value, Python raises `NameError` because it can’t find that name.

### Why do we write `is None`?

- Python has one `None` object. Every name you set to `None` refers to that same object.

```python
reply = None

print(reply is None)      # True
print(reply is not None)  # False
```

- `is None` checks directly for that object. An object can have its own rules for deciding what counts as equal with `==`. Those rules don’t affect `is`.
- `reply is not None` reads as “we have a reply.” Even an empty reply passes this check.

## Checking for missing values

### Why did Python say a score of zero was missing?

```python
score = 0

if score:
    print("Score available")
else:
    print("Score missing")

if score is not None:
    print("Score available")
else:
    print("Score missing")
```

**Output**

```text
Score missing
Score available
```

- The first check asks whether the score counts as true. Zero doesn’t. The second asks whether we have a score. We do.

| `value` | `bool(value)` | `value is not None` |
| --- | --- | --- |
| `None` | `False` | `False` |
| `False` | `False` | `True` |
| `0` | `False` | `True` |
| `0.0` | `False` | `True` |
| `""` | `False` | `True` |
| `[]` | `False` | `True` |
| `"Hello"` | `True` | `True` |

### What if a dictionary has a key but its value is `None`?

```python
user = {"name": "Vikraman", "city": None}

print(user.get("city"))                # None
print(user.get("country"))             # None
print("city" in user)                  # True
print("country" in user)               # False
print(user.get("city", "Unknown"))     # None
print(user.get("country", "Unknown"))  # Unknown
```

- Without a second argument, `get()` gives `None` in both cases. Use `in` to check whether the key itself exists.
- `"Unknown"` is the **default**, the value to use when the key is missing. The city key exists, so Python keeps its stored value. The country key is missing, so Python uses the default.
- Asking for `user["country"]` directly would raise `KeyError`.

## Common mistakes with `None`

### Why did my function print a greeting but give me `None`?

```python
def greet(name):
    print("Hello,", name)

result = greet("Ana")  # prints: Hello, Ana
print(result)          # None
```

- `print()` shows the greeting on screen. `return` sends a value back to the line that called the function. If the function ends without returning a value, Python gives back `None`. A line with just `return` does the same thing.
- To use the greeting later, return the text and print it separately.

```python
def greet(name):
    return "Hello, " + name

result = greet("Ana")
print(result)          # Hello, Ana
print(result.upper())  # HELLO, ANA
```

- `print()` itself returns `None`. Writing `result = print("Hello")` would display the greeting and save `None`.

### Why did my list disappear after sorting?

```python
nums = [3, 1, 2]
out = nums.sort()
print(nums)  # [1, 2, 3]
print(out)   # None

out2 = nums.append(4)
print(nums)  # [1, 2, 3, 4]
print(out2)  # None
```

- `sort()` puts the original list in order. `append()` adds an item to that same list. Both return `None`.
- In `nums = nums.sort()`, Python sorts the list first and then makes `nums` refer to `None`. Use `nums.sort()` on its own line to keep using the list.
- If you want a separate sorted list, use `sorted()`.

```python
nums = [3, 1, 2]
ordered = sorted(nums)
print(nums)     # [3, 1, 2]
print(ordered)  # [1, 2, 3]
```

### Why did a setting of `0.0` change to `0.7`?

- Imagine an AI app that accepts `0.0` as a temperature setting. We want the app to use `0.7` only when the user hasn’t chosen a value.

```python
temperature = 0.0
print(temperature or 0.7)  # 0.7

if temperature is None:
    chosen = 0.7
else:
    chosen = temperature

print(chosen)  # 0.0
```

- `or` replaces any first value that counts as false. The longer check replaces only `None`.
- You can write the same `if` and `else` choice on one line.

```python
temperature = 0.0
chosen = 0.7 if temperature is None else temperature
print(chosen)  # 0.0
```

- Read the middle of the line first. Is `temperature` set to `None`? If yes, choose the value on the left, `0.7`. Otherwise choose the value after `else`.

### Why did the second call remember the first tag?

- A **default argument** is a value Python uses when you leave something out of a function call. Here we supply a tag but leave out the list.

```python
def add_tag_buggy(tag, tags=[]):
    tags.append(tag)
    return tags

print(add_tag_buggy("python"))  # ['python']
print(add_tag_buggy("ai"))      # ['python', 'ai']  (unexpected!)
```

- Python makes the empty list once, when it reads the function definition. The first call adds `"python"` to that list. The second call gets the same list and adds `"ai"` to it.
- A list is **mutable**, meaning you can change its contents. To start fresh each time the caller leaves out the list, use `None` as the default and create the list inside the function.

```python
def add_tag_safe(tag, tags=None):
    if tags is None:
        tags = []
    tags.append(tag)
    return tags

print(add_tag_safe("python"))  # ['python']
print(add_tag_safe("ai"))      # ['ai']
```

- If you pass your own list, the function adds the tag to it. Even an empty list you supply is kept because `[] is None` is false.

## Booleans and `None` in AI and backend apps

### Why does JSON use `true`, `false` and `null`?

- **JSON** is a text format apps use to exchange data. Python writes `True`, `False` and `None`. JSON writes `true`, `false` and `null`.
- `json.dumps()` turns Python data into JSON text. `json.loads()` reads that text back into Python.

```python
import json

payload = {"stream": False, "enabled": True, "reply": None}
text = json.dumps(payload)

print(text)              # {"stream": false, "enabled": true, "reply": null}
print(json.loads(text))  # {'stream': False, 'enabled': True, 'reply': None}
```

- Look at the value beside `"reply"`. It changes from `None` to `null` and back again. You don’t have to replace the words yourself.

### How do I tell an empty reply from a missing reply?

- Suppose an app gets the following response from an AI service. In this example, `None` means a reply hasn’t arrived yet. An empty string means a reply arrived with no text.

```python
response = {
    "ok": True,
    "temperature": 0.0,
    "reply": "",
    "error": None,
}

temp = 0.7 if response["temperature"] is None else response["temperature"]

if response["ok"] and response["error"] is None:
    if response["reply"] is None:
        print("No reply yet.")
    else:
        print(f"Temp: {temp} | Reply length: {len(response['reply'])}")
# Temp: 0.0 | Reply length: 0
```

- `response["ok"]` is `True` and there’s no error, so Python checks the reply.
- `""` is different from `None`. Python runs the `else` block and `len("")` counts zero characters.
- The temperature stays at `0.0` because the user supplied a setting. Change just the reply to `None` and you’ll see `No reply yet.`
