# 03 · Python integers

## 1. Integer fundamentals

An **integer** is a whole number. Positive integers count up from `1`, negative integers count down from `-1`, and `0` is neither positive nor negative.

### How can I tell what Python stored?

```python
a = 42
b = 42.0
c = "42"

print(type(a))  # <class 'int'>
print(type(b))  # <class 'float'>
print(type(c))  # <class 'str'>
print(a + 10)   # 52
print(b + 10)   # 52.0
print(c + "10") # 4210
print(c * 3)    # 424242
```

With strings, `+` joins text and `*` repeats it. The expression `"42" + 10` raises `TypeError`. Decide whether you want addition (`int("42") + 10`) or text (`"42" + str(10)`).

### What changes when I update a variable?

```python
score = 10
previous = score
score += 5
print(score, previous)  # 15 10
```

Integers are **immutable**. Both names initially refer to `10`. The assignment makes `score` refer to `15` while `previous` still refers to `10`. Python may reuse an existing object for the result.

Python integers have no fixed 32-bit or 64-bit ceiling. Larger values require more memory. Converting a huge number to decimal text has a separate limit covered in the reference section.

---

## 2. Writing integers

### How do I make large numbers easier to read?

- Put underscores (`_`) where you would normally put commas. Python ignores the underscores when it stores the number.

```python
users = 1_000_000
print(users)  # 1000000
```

- Use one underscore between digits. A base prefix can also be followed by one underscore, so `0x_FF` means `255`. Both `100_` and `1__000` are invalid. Python reads `_100` as a variable name.

### Why did `x = 1,000` give me `(1, 0)`?

- In Python, a comma separates items in a **tuple** (a fixed group of values). Writing `1,000` gives Python two numbers: `1` and `000` (which is `0`).

```python
x = 1,000
print(x)        # (1, 0)
print(type(x))  # <class 'tuple'>
```

- **Use underscores (`1_000`), never commas**, when writing large numbers in code.

### Why does `0042` cause an error?

- Python 3 forbids leading zeros on normal whole numbers like `0042`. Running it raises a `SyntaxError`.
- When leading zeros actually matter (PINs, OTPs, roll numbers, postal codes), keep the value as text (`"0042"`).

### How do I write a number in binary, octal or hexadecimal?

- Normally we count in base 10 (digits `0`–`9`). Computers also use base 2 (**binary**, digits `0`–`1`), base 8 (**octal**, digits `0`–`7`) and base 16 (**hexadecimal**, digits `0`–`9` and `A`–`F`).
- Start the number with `0b`, `0o` or `0x`. All four lines below store the exact same integer `42`.

```python
print(42)        # 42  (base 10)
print(0b101010)  # 42  (base 2 — binary)
print(0o52)      # 42  (base 8 — octal)
print(0x2A)      # 42  (base 16 — hexadecimal)
```

---

## 3. Arithmetic and comparisons

### Quick reference for basic operators

| Operator | Meaning | Example | Result |
| --- | --- | --- | --- |
| `+`, `-`, `*` | Add, subtract, multiply | `5 + 3`, `5 - 3`, `5 * 3` | `8`, `2`, `15` |
| `/` | Division (**always returns `float`**) | `10 / 2` | `5.0` |
| `//` | Floor division (rounds **down**) | `11 // 2`, `-11 // 2` | `5`, `-6` |
| `%` | Remainder after division | `11 % 2`, `-11 % 2` | `1`, `1` |
| `**` | Power | `2 ** 5` | `32` |

- Python has **no `++` or `--`**. Write `x += 1` or `x -= 1` to step a number by one. Writing `++x` does not change `x` at all.

### Why did `x /= 2` change my integer into a decimal?

- Single slash `/` always produces a `float`, even when the answer is exact. That means `/=` turns an `int` variable into a `float`. Use `//=` with an integer divisor when you want the floor of the quotient.

```python
x = 10
x /= 2
print(x, type(x))   # 5.0 <class 'float'>

y = 10
y //= 2
print(y, type(y))   # 5 <class 'int'>
```

- Also, if either side of `//` is already a `float` (like `10 // 2.0`), the result is a `float` (`5.0`).

### Why is `-11 // 2` equal to `-6` instead of `-5`?

- **Floor division (`//`)** always rounds **down** to the smaller whole number. On a number line, `-6` is smaller than `-5.5`, so `-11 // 2` gives `-6`.
- **`int(-11 / 2)`** simply drops the `.5`, moving toward zero to give `-5`.

```python
print(-11 / 2)       # -5.5
print(-11 // 2)      # -6
print(int(-11 / 2))  # -5
```

### How does the remainder operator `%` behave with negative numbers?

- Python keeps this rule true for integers `a` and `b` with `b != 0`: `(a // b) * b + (a % b) == a`.
- Because `-17 // 5` is `-4`, the remainder must be `+3` (since `-4 * 5 + 3 == -17`).

```python
print(-17 // 5)        # -4
print(-17 % 5)         # 3
print(divmod(-17, 5))  # (-4, 3)
```

- In everyday code, `%` is the quickest way to check even/odd or divisibility:

```python
number = 14
print(number % 2 == 0)                      # True  (even)
print(number % 7 == 0 and number % 5 == 0)  # False (not divisible by both)
```

### Why is `-2 ** 2` equal to `-4`?

- Python runs `**` **before** a minus sign in front of a number, so `-2 ** 2` means `-(2 ** 2)`. Wrap `-2` in parentheses when you want to square the negative number itself.
- Stacked powers run **from right to left**: `2 ** 3 ** 2` means `2 ** (3 ** 2)`.

```python
print(-2 ** 2)      # -4
print((-2) ** 2)    # 4
print(2 ** 3 ** 2)  # 512
```

### How do I evaluate a longer expression?

Start inside parentheses. Then evaluate powers, unary signs, multiplication and division (`* / // %`), and finally addition and subtraction. Operators in the same arithmetic group usually run left to right. Powers group right to left, and a sign on the right belongs to the exponent.

```python
print(2 + 3 * 4)      # 14
print((2 + 3) * 4)    # 20
print(20 // 3 * 2)    # 12
print(2 ** -2)        # 0.25
print(5 + 2.0)        # 7.0
print(5 % 2.0)        # 1.0
```

A negative integer exponent gives a reciprocal, so `2 ** -2` means `1 / (2 ** 2)`. Mixing an integer with a float in the addition and remainder examples gives a float.

### How do I update a running total?

Each row starts with `x = 10`. Read `x += 3` as “add three and save the result back in x.”

| Update | Expanded form | New value |
| --- | --- | --- |
| `x += 3` | `x = x + 3` | `13` |
| `x -= 3` | `x = x - 3` | `7` |
| `x *= 3` | `x = x * 3` | `30` |
| `x /= 2` | `x = x / 2` | `5.0` |
| `x //= 3` | `x = x // 3` | `3` |
| `x %= 3` | `x = x % 3` | `1` |
| `x **= 3` | `x = x ** 3` | `1000` |

### How do I compare numbers and avoid division by zero?

Use `==` for equality, `!=` for inequality, `<` and `>` for strict comparisons, and `<=` and `>=` to include the boundary. A single `=` assigns a value.

```python
count = 17
size = 5
print(1 <= size <= 100)  # True
if size > 0:
    print(count // size)  # 3 full groups
    print(count % size)   # 2 left over
```

Division, floor division and remainder with zero as the divisor all raise `ZeroDivisionError`. So does `0 ** -1`. A group size must be positive, so the check also excludes negative values.

A nonzero integer remainder has the divisor's sign. For example, `17 % -5` is `-3` because `17 = (-4 × -5) + (-3)`.

---

## 4. Conversion and user input

### How does `int()` convert values to a whole number?

- With no input, `int()` gives you `0`.
- Given a decimal number (`float`), `int()` **chops off the part after the dot** — it moves toward zero and does **not** round.
- Given text, `int()` ignores spaces on either side and accepts underscores inside the digits.

```python
print(int())          # 0
print(int(4.9))       # 4
print(int(-4.9))      # -4
print(int("  42  "))  # 42
print(int("1_000"))   # 1000
print(int(True))      # 1
print(int(False))     # 0
```

### How do I convert binary or hex text into an integer?

- Pass the **base** (from `2` to `36`) as a second value. This works **when the first value is a string, `bytes` or `bytearray`** — `int(42, 16)` raises `TypeError`.
- Pass `0` as the base to let Python read a prefix such as `0b`, `0o` or `0x`.

```python
print(int("101", 2))   # 5
print(int("42", 16))   # 66
print(int("0xff", 0))  # 255
print(int("10", 0))    # 10
```

### Which inputs make `int()` fail or surprise you?

- **`int("4.9")` fails** with `ValueError` because of the decimal point. For whole-number input, reject this value. Use `int(float("4.9"))` only if you intend to accept approximate decimals and discard the fractional part.
- **`int("010", 0)` fails** with `ValueError` because a leading zero is ambiguous when Python guesses the base. Passing `base=10` works (`int("010", 10)` gives `10`).
- **`int(float("inf"))` fails** with `OverflowError`, and **`int(float("nan"))` fails** with `ValueError` (infinity and "not a number" have no whole-number equivalent).
- **Other scripts' digits work too:** `int()` accepts decimal digits from languages beyond English.

```python
print(int("४२"))  # 42  (Devanagari digits)
print(int("௧௨"))  # 12  (Tamil digits)
```

### How do I read a whole number safely?

`input()` returns text. Try converting it, then check whether the number makes sense for the task. The `except` block runs if conversion raises `ValueError`.

```python
try:
    size = int(input("Batch size: "))
except ValueError:
    print("Enter a whole number.")
else:
    if size > 0:
        print("Accepted", size)
    else:
        print("Use a positive size.")
```

Try `20`, `0` and `two`. The first is usable, the second is an integer outside the allowed range, and the third cannot be converted.

### Can converting through a float change my answer?

```python
digits = "9007199254740993"
print(int(digits))         # 9007199254740993
print(int(float(digits)))  # 9007199254740992
```

At this size, a typical Python float cannot represent every consecutive integer. Convert integer text directly with `int()` to preserve its exact value.

---

## 5. Functions, methods and attributes

### What is the difference between `abs(-7)`, `(42).bit_length()` and `(42).numerator`?

Beginners often mix these three forms up. Here is the easiest way to tell them apart:

| Kind | How you write it | Example | Plain-English meaning |
| --- | --- | --- | --- |
| **Built-in function** | `func(value)` | `abs(-7)` | A general tool Python gives you everywhere. No dot needed. |
| **Method** | `value.method()` | `(42).bit_length()` | An action that belongs to the integer itself. Always ends with `()`. |
| **Attribute** | `value.name` | `(42).numerator` | A piece of information sitting on the integer. No `()`. |

### Why does `42.bit_length()` give a `SyntaxError`?

- When Python sees a dot immediately after digits (`42.`), it assumes you are starting a decimal number like `42.5`.
- Wrap the number in parentheses, or store it in a variable first.

```python
n = 42
print(n.bit_length())     # 6
print((42).bit_length())  # 6
```

---

## 6. Useful numeric functions

These built-in tools work anywhere without `import`.

### Which quick built-in helpers work with integers?

```python
print(abs(-7))            # 7       (distance from zero — drops the sign)
print(divmod(17, 5))      # (3, 2)  (gives both quotient and remainder together)
print(bin(42))            # '0b101010'
print(oct(42))            # '0o52'
print(hex(42))            # '0x2a'
print(sum([10, 20, 30]))  # 60
```

- For conditions (`if`), **`0` counts as `False` and every other integer — even `-1` — counts as `True`**.

```python
print(bool(0))   # False
print(bool(-1))  # True
```

### How does `pow()` differ from `**`?

- With two numbers, `pow(2, 10)` does the same thing as `2 ** 10`.
- For nonnegative integer powers and a **nonzero integer modulus**, `pow(a, b, m)` calculates `(a ** b) % m` quickly without building a giant number in between.
- With `-1` as the power and a modulus greater than one that shares no common factor above one with the base, it finds the number that multiplies back to remainder `1` (here `3 * 5 % 7 == 1`).

```python
print(pow(2, 10, 100))  # 24
print(pow(3, -1, 7))    # 5
print(pow(0, 0))        # 1  (Python's rule)
```

### Why does `round(2.5)` give `2`, not `3`?

- Python uses **"round half to even"** (sometimes called banker's rounding). When a value sits exactly halfway between two numbers, Python picks the **even** one so rounding errors balance out over lots of data.
- A negative second argument rounds to tens (`-1`), hundreds (`-2`) or thousands (`-3`) — and keeps an `int` as an `int`.

```python
print(round(2.5))       # 2   (2 is even)
print(round(3.5))       # 4   (4 is even)
print(round(1234, -2))  # 1200
print(round(1250, -2))  # 1200
print(round(1350, -2))  # 1400
```

### Helpful integer functions in the `math` module

Bring these in with `import math` when you need rounding control or classic integer math:

```python
import math

print(math.floor(-3.2))   # -4   (rounds down)
print(math.ceil(-3.2))    # -3   (rounds up)
print(math.trunc(-3.2))   # -3   (drops the decimal part toward zero)
print(math.isqrt(17))     # 4    (largest integer whose square is at most 17)
print(math.gcd(12, 18))   # 6    (largest number dividing both)
print(math.lcm(4, 6))     # 12   (least positive common multiple of 4 and 6)
print(math.factorial(5))  # 120  (5 * 4 * 3 * 2 * 1)
```

- **Gotcha:** `math.pow(2, 10)` always returns a `float` (`1024.0`). Use `2 ** 10` or built-in `pow(2, 10)` when you want an `int` (`1024`).

---

## 7. Formatting integers

Use an f-string with a colon (`:`) to format how an integer looks without changing the value stored in the variable.

```python
n = 1234567
print(f"{n:,}")     # 1,234,567  (adds commas)
print(f"{n:_}")     # 1_234_567  (adds underscores)
print(f"{42:05d}")  # 00042      (pads with zeros to width 5)
print(f"{42:+d}")   # +42        (always shows the sign)
print(f"{42:b}")    # 101010     (binary, no 0b prefix)
print(f"{42:#x}")   # 0x2a       (hex with 0x prefix)
```

- Using `:d` tells Python you expect a whole number. Formatting a float like `f"{3.14:05d}"` raises `ValueError`.

---

## 8. Integer problem solving

### How can I take a number apart?

An integer has no positions to index or iterate over. With `n = 4729`, each of `n[0]`, `len(n)` and `list(n)` raises `TypeError`. Convert to text for characters, or use arithmetic for numeric digits.

```python
n = 4729
print(str(n)[0])       # 4 (a string)
print(len(str(n)))     # 4 (an integer)
rest, digit = divmod(n, 10)
print(rest, digit)     # 472 9
print(rest * 10 + digit)  # 4729
```

Each decimal place is worth ten times the place to its right. Dividing by ten separates the complete tens from the units. Apply the same step to `472` and you get `47` and `2`.

| Goal | Expression | Result for `n = 4729` |
| --- | --- | --- |
| Last digit | `n % 10` | `9` |
| Remove last digit | `n // 10` | `472` |
| Last two digits | `n % 100` | `29` |
| Remove last two digits | `n // 100` | `47` |
| Append a seven | `n * 10 + 7` | `47297` |

Use `abs(n)` first when you want the digits of a negative integer. A numeric result drops leading zeros, so use text if you need to preserve them.

### How many batches do I need?

```python
records = 1050
size = 100
full, leftover = divmod(records, size)
batches = full
if leftover != 0:
    batches += 1
print(batches)  # 11
```

Ten batches hold 1,000 records. The last 50 need one more batch. For nonnegative counts and positive sizes, `(records + size - 1) // size` gives the same answer. Try `1000` and `0` to check exact multiples and empty input.

### Which operations help in other problems?

```python
import math

print(abs(3 - 8))         # 5 units apart
print((3 + 8) // 2)       # 5 (lower midpoint)
print(-(-10 // 3))        # 4 (ceiling division)
n = 25
print(math.isqrt(n) ** 2 == n)  # True
```

Ceiling division rounds up. Negating before floor division and again afterward reverses the rounding direction. The divisor must be nonzero. Use the perfect-square test only for nonnegative integers.

---

## 9. AI and backend examples

- **Good fits for `int`:** token counts, batch sizes, retry limits, page numbers, array indexes and HTTP status codes (`200`, `404`, `429`, `500`).
- **Keep these as `str` instead:** phone numbers, PINs, OTPs, postal codes and IDs with leading zeros — otherwise Python drops the leading zeros or lets someone accidentally do math on them.

---

## 10. Bitwise operators

Most beginners do not need these every day, so skim them now and come back when you see them in code. They work directly on the `0`s and `1`s inside an integer (never on floats).

| Operator | What it does | Example | Result |
| --- | --- | --- | --- |
| `&` | Keeps a `1` only where both numbers have a `1` | `5 & 3` | `1` |
| `\|` | Keeps a `1` where either number has a `1` | `5 \| 3` | `7` |
| `^` | Keeps a `1` where the two bits differ | `5 ^ 3` | `6` |
| `~` | Flips every bit — always gives `-(x + 1)` | `~5`, `~(-6)` | `-6`, `5` |
| `<<` | Shifts bits left (multiplies by `2 ** n`) | `5 << 2` | `20` |
| `>>` | Shifts bits right (floor-divides by `2 ** n`) | `20 >> 2`, `(-7) >> 1` | `5`, `-4` |

- Shifting by a negative amount (`5 << -1`) raises `ValueError`.
- In order of operations, `&`, `|`, `^` run **after** `+`/`*` and **before** `==`/`<`. Add parentheses whenever you mix them so the meaning is obvious at a glance.

---

## 11. Integer methods and attributes

Integers have only a handful of built-in methods (called with a dot and `()`) and read-only attributes (called with a dot and no `()`).

### Methods for inspecting binary bits

- **`.bit_length()`** tells you how many binary digits you need to write the number (ignoring the minus sign and leading zeros). Zero needs `0` bits.
- **`.bit_count()`** counts how many `1`s appear in the binary form of the number's positive value (added in Python 3.10).

```python
print((0).bit_length())    # 0
print((-37).bit_length())  # 6  (bin(-37) is '-0b100101')
print((19).bit_count())    # 3  (bin(19) is '0b10011')
print((-19).bit_count())   # 3
```

### Methods for converting between integers and bytes

- **`.to_bytes()`** packs an integer into raw bytes (useful when working with files or network messages).
- **`int.from_bytes()`** reads raw bytes back into an integer.
- `byteorder='big'` puts the largest part of the number first (`'little'` reverses it). `signed=True` lets you store negative numbers; without it, negative numbers raise `OverflowError`.

```python
print((0).to_bytes())                               # b'\x00'
print((1024).to_bytes(2, 'big'))                    # b'\x04\x00'
print((-1).to_bytes(1, 'big', signed=True))         # b'\xff'
print(int.from_bytes(b'\x04\x00', 'big'))           # 1024
print(int.from_bytes(b'\xff', 'big', signed=True))  # -1
```

- If the chosen `length` is too small to hold the number, Python raises `OverflowError`.
- Default values (`length=1`, `byteorder='big'`) were added in Python 3.11.

### Methods and attributes shared with other number types

These exist so `int` can work smoothly alongside `float`, `fractions.Fraction` and `complex`:

- **`.as_integer_ratio()`** returns `(number, 1)`.
- **`.is_integer()`** always returns `True` (added in **Python 3.12** — earlier versions raise `AttributeError`).
- **`.conjugate()`** returns the integer itself.
- **`.numerator` / `.denominator`** match `fractions.Fraction` (`5` and `1`).
- **`.real` / `.imag`** match `complex` and `float` (`5` and `0`).

```python
n = 5
print(n.as_integer_ratio())         # (5, 1)
print(n.conjugate())                # 5
print(n.numerator, n.denominator)   # 5 1
print(n.real, n.imag)               # 5 0
```

---

## 12. Equality, identity and conversion limits

### Why does `isinstance(True, int)` return `True`?

- In Python, `bool` is built directly on top of `int`: `True` behaves like `1` and `False` behaves like `0`.
- Because `1`, `1.0` and `True` are equal **and** produce the same internal lookup value (`hash()`), sets treat them as duplicates and dictionaries treat them as the **exact same key**.

```python
print(isinstance(True, int))               # True
print(type(True) is int)                   # False
print(True + True)                         # 2
print(hash(1) == hash(1.0) == hash(True))  # True
print(len({1, 1.0, True}))                 # 1
print({1: "a", True: "b"})                 # {1: 'b'}
```

- If you want to accept only real integers and reject `True`/`False`, check `type(x) is int`.

### Why is `hash(-1)` equal to `hash(-2)`?

- Python uses `hash()` under the hood to place items into sets and dictionaries. Inside Python's C code, `-1` already means "an error happened," so `hash(-1)` quietly returns `-2` instead.

```python
print(hash(-1), hash(-2))    # -2 -2
print(hash(-1) == hash(-2))  # True  (even though -1 == -2 is False!)
```

### Does `10**16 + 1 == float(10**16)` return `True`?

- No. Some blog posts warn that large integers silently match rounded floats, but Python compares an `int` and a `float` by their **exact mathematical value**.

```python
print(10**16 + 1 == float(10**16))  # False
```

### Why should I never use `is` to compare integers?

- `==` asks *"do these two numbers have the same value?"*
- `is` asks *"are these two names pointing at the exact same object in memory?"*
- Some CPython versions reuse integers from `-5` through `256`. The range and identity results below depend on the implementation and version. Only the equality results are guaranteed.

```python
a = int("256")
b = int("256")
print(a == b, a is b)  # True True   (possible output)

x = int("257")
y = int("257")
print(x == y, x is y)  # True False  (possible output)
```

- **Extra surprise:** Inside the same script file or function, Python sometimes reuses the same literal number even when it is larger than `256` — so `a = 257; b = 257; a is b` can print `True` in a script and `False` when typed one line at a time.
- **Rule of thumb:** Always use `==` or `!=` to compare numbers. Save `is` for checking `None`.

### Why can printing a huge integer fail?

CPython commonly defaults to a configurable 4,300-digit limit on decimal conversions between integers and text. This limits the work caused by unusually long inputs. It does not cap integer arithmetic. On Python 3.11 or later, `sys.get_int_max_str_digits()` after `import sys` reports the active limit. Zero means disabled.

```python
import sys

print(sys.get_int_max_str_digits())  # 4300
# str(10 ** 4300)  # ValueError: Exceeds the limit (4300 digits) for integer string conversion
```
