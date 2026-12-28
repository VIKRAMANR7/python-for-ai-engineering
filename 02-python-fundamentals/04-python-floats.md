# Python floats

- A **float** is a number that can have a part smaller than one whole unit. For example, `1.5` litres means one litre and another half a litre.
- Python calls this type of number `float`. A whole number like `5` can also be written as a float.
- See what happens when you put quotes around `5.0`.

```python
print(5 + 5)          # 10
print(5.0 + 5.0)      # 10.0
print("5.0" + "5.0")  # 5.05.0
```

- The first two lines add numbers. In the last line, the quotes tell Python that `"5.0"` is text, so `+` joins the two pieces of text.
- `print()` displays the result. The text after `#` is a **comment**. Python ignores it.

## Writing and using floats

### How do I know whether a value is a float?

- `type()` tells you what kind of value you have. Use `isinstance()` when you want a yes or no answer.

```python
print(type(5))      # <class 'int'>
print(type(5.0))    # <class 'float'>
print(type("5.0"))  # <class 'str'>

print(isinstance(5.0, float))  # True
print(isinstance(5, float))    # False
```

- `5` and `5.0` have the same value. Their types are different. The first is an integer (`int`) and the second is a float.

### What do the underscores and the letter `e` mean?

- An underscore separates digits to make them easier to read. Put it between two digits. Python ignores it when working out the value.
- `.5` is short for `0.5` and `5.` is short for `5.0`.
- In `2.5e3`, move the decimal point three places to the right. You get `2500.0`. In `1e-5`, move it five places to the left. You get `0.00001`. This way of writing a number is called **scientific notation**.

```python
print(1_000.5)              # 1000.5
print(1_000.500_25)         # 1000.50025
print(.5, 5.)               # 0.5 5.0
print(1e-5, type(1e-5))     # 1e-05 <class 'float'>
print(2.5e3, type(2.5e3))   # 2500.0 <class 'float'>
print(1E3, type(1E3))       # 1000.0 <class 'float'>
```

- `1e-05` and `1e-5` mean the same thing. Even without a decimal point, `1E3` gives you a float.
- `1_.5` and `1__000.5` raise `SyntaxError` because the underscores are in the wrong places.

### Can I write a thousand and a half as `1,000.5`?

```python
x = 1,000.5
print(x)        # (1, 0.5)
print(type(x))  # <class 'tuple'>
```

- The comma separates two values. Python puts them together in a **tuple**, a group of values that stays in the same order. Write `1_000.5` when you mean one number.

### If I change a price, what happens to the old price?

```python
price = 9.5
old_price = price
price += 1.5

print(price)      # 11.0
print(old_price)  # 9.5
```

- At first, both names refer to `9.5`. Read `price += 1.5` as “add 1.5 to the price and save the result as `price`.”
- Only `price` now refers to `11.0`. The original number stays the same. This is what **immutable** means.

## Converting text and numbers

### How do I turn text into a float?

- `float("3.14")` reads the text between the quotes and gives you a number you can use in a calculation.

```python
print(float())            # 0.0
print(float(5))           # 5.0
print(float("  3.14  "))  # 3.14
print(float("1_234.5"))   # 1234.5
print(float("1e-5"))      # 1e-05
print(float(True))        # 1.0
print(float(False))       # 0.0
print(float("३.५"))       # 3.5  (Devanagari digits)
```

- Spaces at either end are fine. An empty string, `"3.14px"` and `"1,000.5"` raise `ValueError` because Python can’t read them as numbers.
- If you know the text uses a dollar sign and commas to group thousands, remove those first.

```python
raw = "$1,250.75"
cleaned = raw.replace(",", "").removeprefix("$")
print(float(cleaned))  # 1250.75
```

- `replace(",", "")` removes the commas. Then `removeprefix("$")` removes the dollar sign at the start. For billing, keep the cleaned text and pass it to `Decimal` as shown later.

### Does `int()` round a float?

```python
print(int(3.9))   # 3
print(int(-3.9))  # -3
```

- `int()` drops the part after the decimal point. Both answers move closer to zero. That’s why `int(-3.9)` gives `-3`.
- `int("3.9")` raises `ValueError`. The text contains a decimal point. Use `float("3.9")` to keep the fractional part.

## Calculating with floats

### Why does `10 / 2` give `5.0`?

- When you divide two integers with `/`, Python gives you a float even when the answer is a whole number.

```python
print(10 / 2, type(10 / 2))      # 5.0 <class 'float'>
print(5 + 2.0, type(5 + 2.0))    # 7.0 <class 'float'>
print(7 // 2.0, type(7 // 2.0))  # 3.0 <class 'float'>
```

- Adding, subtracting or multiplying an integer and a float also gives a float. If `x = 10`, then `x /= 2` saves `5.0` in `x`.

### How many full bottles can I fill?

- You have 7.5 litres of water. Each bottle holds 2 litres. Use `//` to count the full bottles and `%` to find the water left over.

```python
water = 7.5
print(water // 2)  # 3.0
print(water % 2)   # 1.5
```

- Three bottles hold 6 litres. That leaves 1.5 litres. `divmod()` gives you both answers together.
- With negative numbers, `//` rounds down. Half of `-7.0` is `-3.5`. The whole number below it is `-4`.

```python
print(-7.0 // 2.0)       # -4.0
print(7.5 % 2.0)         # 1.5
print(-7.5 % 2.0)        # 0.5
print(divmod(7.5, 2.0))  # (3.0, 1.5)
```

- Why is `-7.5 % 2.0` equal to `0.5`? Start with four groups of `-2`. That gives `-8`. Add `0.5` to get back to `-7.5`.
- A nonzero remainder from `%` has the sign of the number you divide by. `math.fmod(-7.5, 2.0)` gives `-1.5` because it keeps the sign of the first number instead.
- Dividing by `0.0` with `/`, `//` or `%` raises `ZeroDivisionError`.

### How do I find a square root?

- The square root of 9 is 3 because `3 * 3` gives 9. Python’s `math` module is a collection of maths tools. Use `import math` to make them available.

```python
import math

print(math.sqrt(9))  # 3.0
print(9 ** 0.5)      # 3.0
```

- No ordinary positive or negative number gives `-1` when multiplied by itself. That’s why `math.sqrt(-1)` raises `ValueError`.
- `(-1) ** 0.5` can give a **complex number**. Python uses `j` for the part that represents the square root of `-1`. The tiny number before `+1j` comes from rounding.

```python
print(9 ** 0.5, type(9 ** 0.5))  # 3.0 <class 'float'>
print((-1) ** 0.5)               # (6.123233995736766e-17+1j)
```

## Why some answers look slightly wrong

### Why does `0.1 + 0.2` give extra digits?

```python
print(0.1 + 0.2)             # 0.30000000000000004
print(0.1 + 0.2 == 0.3)      # False
print(format(0.1, ".20f"))   # 0.10000000000000000555
```

- Think about writing one third as `0.3333`. You can add more threes, but there’s always a small gap between what you wrote and exactly one third.
- Computers usually store floats using just two digits, `0` and `1`. This is called **binary**. In binary, one half fits exactly. One tenth needs a repeating pattern.
- Python keeps the closest value it can store. Normally it displays that value as `0.1`. The last line asks for 20 places after the decimal point, so you can see the difference.

### Why does `1.0 // 0.1` give `9.0`?

```python
print(1.0 / 0.1)   # 10.0
print(1.0 // 0.1)  # 9.0
print(1.0 % 0.1)   # 0.09999999999999995
```

- The stored value of `0.1` is slightly bigger than one tenth. Ten of those pieces would take slightly more than one whole unit.
- The answer from `/` rounds to `10.0`. The `//` calculation counts only nine complete pieces. The leftover part is almost another tenth.

### What happens if I keep adding `0.1`?

- The next example repeats the same addition ten times. The underscore means we don’t need the number of the current turn.

```python
total = 0.0
for _ in range(10):
    total += 0.1

print(total)         # 0.9999999999999999
print(total == 1.0)  # False
```

- Each addition can introduce a tiny change. Here the total stops just short of `1.0`.
- `[0.1] * 10` makes a list with ten copies of `0.1`. Depending on your Python version, `sum()` may give a different answer from the loop.

```python
import math

values = [0.1] * 10
print(sum(values))        # 1.0 or 0.9999999999999999
print(math.fsum(values))  # 1.0
```

- `math.fsum()` keeps track of small parts that ordinary addition can lose.

### How do I count in steps of `0.1`?

- `range(0, 1, 0.1)` raises `TypeError` because `range()` needs whole-number steps. Count from 0 to 5 and divide each count by 10.

```python
for i in range(6):
    print(i / 10)
```

**Output**

```text
0.0
0.1
0.2
0.3
0.4
0.5
```

- Each answer starts from a fresh count. A small error in one answer won’t carry over to the next.

### How close is close enough?

- `==` checks whether two values are equal. `is` checks whether two names refer to the same object. Use `==` for exact values and `math.isclose()` when you can allow a small difference.

```python
import math

print(math.isclose(0.1 + 0.2, 0.3))              # True
print(math.isclose(0.0, 1e-12))                  # False
print(math.isclose(0.0, 1e-12, abs_tol=1e-9))    # True
```

- The allowed difference is called a **tolerance**. By default, Python allows a gap of one billionth of the larger distance from zero. This is the **relative tolerance**. It changes with the size of the numbers.
- In the second line that allowance is much smaller than the gap between zero and `1e-12`. The third line sets a fixed allowance with `abs_tol`, short for **absolute tolerance**.
- Suppose two timings count as equal if they differ by at most 0.01 seconds. Set `rel_tol=0` to use only that fixed allowance.

```python
import math

print(math.isclose(2.0, 2.006, rel_tol=0, abs_tol=0.01))  # True
print(math.isclose(2.0, 2.020, rel_tol=0, abs_tol=0.01))  # False
```

## Rounding and displaying numbers

### How do I show two decimal places?

```python
price = 3.5
rounded = round(price, 2)
label = f"{price:.2f}"

print(rounded, type(rounded))  # 3.5 <class 'float'>
print(label, type(label))      # 3.50 <class 'str'>
```

- `round(price, 2)` gives you a number you can use in another calculation. The extra zero doesn’t change its value.
- The `f` before the quotes lets you put a value inside `{}`. After the colon, `.2f` tells Python to display exactly two decimal places. The result is text.

### Should I round up, round down or drop the decimal part?

- Suppose 13 people need a ride and each car seats 5. You need `13 / 5`, or `2.6` cars. Two cars would leave three people behind, so you need to round up.

```python
import math

print(math.ceil(13 / 5))  # 3
print(math.floor(13 / 5)) # 2
print(round(13 / 5))      # 3
```

- `ceil()` goes up to the next whole number if needed. `floor()` goes down. `round()` chooses the nearest whole number.
- `math.trunc()` and `int()` drop the fractional part. Look at the negative numbers to see how that differs from rounding down.

| Number | `round()` | `math.floor()` | `math.ceil()` | `int()` or `math.trunc()` |
| --- | --- | --- | --- | --- |
| 3.7 | 4 | 3 | 4 | 3 |
| 3.2 | 3 | 3 | 4 | 3 |
| -3.2 | -3 | -4 | -3 | -3 |
| -3.7 | -4 | -4 | -3 | -3 |

### Why does `round(2.5)` give `2`?

- `2.5` sits exactly halfway between 2 and 3. Python chooses the even neighbour, 2. For `3.5` the even neighbour is 4.

```python
print(round(0.5))  # 0  (0 is even)
print(round(1.5))  # 2  (2 is even)
print(round(2.5))  # 2  (2 is even)
print(round(3.5))  # 4  (4 is even)
```

- With a float, `round(x)` gives a whole number of type `int`. Pass `0` as the second argument and the result stays a float. Use `-1` for tens or `-2` for hundreds.

```python
print(type(round(2.5)))         # <class 'int'>
print(type(round(2.5, 0)))      # <class 'float'>
print(round(1234.56, -2))       # 1200.0
print(type(round(1234.56, -2))) # <class 'float'>
```

### How do I separate the two parts of `12.75`?

```python
import math

print(math.modf(12.75))   # (0.75, 12.0)
print(math.modf(-12.75))  # (-0.75, -12.0)
print(abs(-12.75))        # 12.75
```

- `math.modf()` gives the fractional part first and the whole part second. Both keep the original sign. Use `abs()` when you only want the distance from zero.

### How do I add commas or extra zeros?

```python
amount = 1234.5678

print(f"{amount:.2f}")    # 1234.57   (2 decimal places)
print(f"{amount:.0f}")    # 1235      (0 decimal places, rounded)
print(f"{amount:,.2f}")   # 1,234.57  (commas + 2 decimal places)
print(f"{amount:_.2f}")   # 1_234.57  (underscores + 2 decimal places)
print(f"{3.14:+.2f}")     # +3.14     (always show the sign)
print(f"{3.14:08.2f}")    # 00003.14  (zero-padded to total width 8)
```

- Read `:,.2f` one piece at a time. The comma groups thousands. The `.2` asks for two decimal places. The `f` keeps the number in ordinary decimal form.
- In `08.2f`, the `8` counts the entire result, including the decimal point. The first `0` tells Python to fill unused spaces with zeros.
- These choices change the text you see. The original `amount` is still `1234.5678`. Using `:d` here raises `ValueError` because that format expects an integer.

### What’s the difference between decimal places and significant digits?

```python
print(f"{0.012345:.3f}")  # 0.012
print(f"{0.012345:.3g}")  # 0.0123
```

- **Decimal places** count every position after the point. The first zero after the point counts.
- **Significant digits** start at the first nonzero digit. Here the first three are 1, 2 and 3.
- `g` switches to scientific notation for very small or large numbers based on the size of the number and the number of digits requested. It removes unnecessary trailing zeros.

### How do I display a percentage?

- `%` multiplies the number by 100 for display and adds the percent sign. `e` and `E` show powers of ten.

```python
print(f"{0.875:.1%}")      # 87.5%
print(f"{0.875:.0%}")      # 88%
print(f"{0.875:.2%}")      # 87.50%
print(f"{0.0000123:.2e}")  # 1.23e-05
print(f"{0.0000123:.2E}")  # 1.23E-05
print(f"{12345.6:.3g}")    # 1.23e+04
print(f"{0.0012345:.3g}")  # 0.00123
```

- `format()` lets you give the same instructions separately. Inside an f-string, `=` shows the name and value together.

```python
print(format(3.14159, ".2f"))  # 3.14

score = 0.942
print(f"{score=}")             # score=0.942
```

## Working with prices and fractions

### Why does `round(2.675, 2)` give `2.67`?

- The number Python stores is just below `2.675`. Use `Decimal` here to see exactly what the float contains.

```python
from decimal import Decimal

print(round(2.675, 2))  # 2.67
print(Decimal(2.675))   # 2.67499999999999982236431605997495353221893310546875
```

- The stored number is closer to `2.67` than to `2.68`. The rule for an exact halfway value doesn’t apply here.

### How can I keep the exact price I typed?

- For ₹19.99 you can store `1999` paise as an integer. If you want to work in rupees, use `Decimal("19.99")`. The quotes let `Decimal` read the original digits directly.

```python
from decimal import Decimal

price = Decimal("0.1") + Decimal("0.2")
print(price)                     # 0.3
print(price == Decimal("0.3"))   # True
```

- Now remove the quotes around `0.1`. Python creates a float first. `Decimal` then keeps the exact value of that float, including the small difference.

```python
from decimal import Decimal

print(Decimal(0.1))  # 0.1000000000000000055511151231257827021181583404541015625
```

- Whole numbers work too. `Decimal(5)` gives exactly five. Adding `Decimal("0.1") + 0.2` raises `TypeError` because one amount is a float.
- If your rule says to round halfway amounts away from zero, use `ROUND_HALF_UP`. In `quantize()`, `Decimal("0.01")` asks for two decimal places and `Decimal("1")` asks for a whole number.

```python
from decimal import Decimal, ROUND_HALF_UP

print(Decimal("2.675").quantize(Decimal("0.01"), rounding=ROUND_HALF_UP))  # 2.68
print(Decimal("2.5").quantize(Decimal("1"), rounding=ROUND_HALF_UP))       # 3
```

- With the same rule, `-2.5` becomes `-3`. It moves away from zero too.

### Can I keep exactly one third?

- Even with decimal digits, one third repeats forever. `Fraction` keeps the top and bottom numbers separately.

```python
from fractions import Fraction

share = Fraction(1, 3)
print(share)      # 1/3
print(share * 3)  # 1
```

## Large and small numbers

### How large can a float get?

- On most computers Python uses 64 binary digits in total to store a float. There’s room for about 15 decimal digits you can reliably keep. You may see up to 17 digits when Python prints a float.
- `sys.float_info.max` gives the largest ordinary positive float. `dig` tells you how many decimal digits you can reliably keep when converting a number within range to a float and back.

```python
import sys

print(sys.float_info.max)  # 1.7976931348623157e+308
print(sys.float_info.dig)  # 15
```

- A number can fit within that range and still lose its last digit. Compare these two lines.

```python
n = 9007199254740993
print(n)              # 9007199254740993
print(int(float(n)))  # 9007199254740992
```

- At this size, neighbouring floats are two whole units apart. Converting back to `int` can’t recover the lost digit. Keep large whole-number IDs as integers or text.

### What happens if a number is too large or too small?

- `1e400` is too large to store as an ordinary float. You get `inf`, short for **infinity**. This is called **overflow**. Converting a huge integer with `float(10 ** 400)` raises `OverflowError` instead.
- `1e-400` is so close to zero that Python stores it as `0.0`. Losing accuracy this close to zero is called **underflow**.

```python
print(1e400)                  # inf
print(-1e400)                 # -inf
print(float("INF"))           # inf
print(float("Infinity"))      # inf
print(float("NaN"))           # nan

inf = float("inf")
print(inf + 1)                # inf
print(inf * 2)                # inf
print(inf - inf)              # nan
print(0.0 * inf)              # nan
```

- `nan` means **not a number**. For example, subtracting infinity from infinity doesn’t give a single meaningful answer. Python uses `nan` for that result.
- After `import math`, you can also write `math.inf` and `math.nan`. Dividing by zero still raises an error in Python.

### How do I check for a missing or unusable reading?

- Some datasets use `nan` for missing readings. Even when you compare it with itself, `nan` doesn’t count as equal.

```python
nan = float("nan")

print(nan == nan)  # False
print(nan != nan)  # True
print(nan < 0)     # False
print(nan > 0)     # False
print(nan <= 0)    # False
print(nan >= 0)    # False
```

- Use `math.isnan()` to check for `nan`. Use `math.isfinite()` when you want to accept ordinary numbers, including zero, and reject both infinities and `nan`.

```python
import math

inf = float("inf")
ninf = float("-inf")
nan = float("nan")

print(math.isnan(nan))      # True
print(math.isinf(inf))      # True
print(math.isinf(ninf))     # True
print(math.isfinite(3.14))  # True
print(math.isfinite(inf))   # False
print(math.isfinite(nan))   # False
```

- Converting infinity to `int` raises `OverflowError`. Converting `nan` to `int` raises `ValueError`.

### Why does the order matter when I use `min()`?

```python
nan = float("nan")
print(min(1.0, nan, 2.0))  # 1.0
print(min(nan, 1.0, 2.0))  # nan
```

- `min()` starts with the first value. It replaces that value only if it finds a smaller one. Nothing compares smaller than `nan`, so when `nan` comes first, it stays. The same issue affects `max()`.
- If you want only finite readings, keep those before looking for the smallest one.

```python
import math

readings = [math.nan, 2.0, 1.0]
valid = [x for x in readings if math.isfinite(x)]
if valid:
    print(min(valid))  # 1.0
```

- Read the middle line as “keep each reading `x` if it’s finite.” The last check avoids calling `min()` on an empty list.
- A set usually keeps one copy of each value. Two separately created `nan` values compare unequal. Reusing the same object gives a different result.

```python
nan = float("nan")
print(len({float("nan"), float("nan")}))  # 2
print(len({nan, nan}))                    # 1
```

### Can I use `if score:` to check whether a score exists?

```python
print(bool(0.0))           # False
print(bool(-0.0))          # False
print(bool(0.1))           # True
print(bool(float("inf")))  # True
print(bool(float("nan")))  # True
```

- A real score of zero would be skipped, while `nan` would pass. For a score that’s already a float, use `math.isfinite(score)`.
- Python remembers the sign of zero even though the two zeros compare equal. `math.copysign(1.0, neg_zero)` copies the sign onto `1.0` so you can see it.

```python
import math

neg_zero = -1.0 * 0.0
print(neg_zero)                   # -0.0
print(str(neg_zero))              # -0.0
print(neg_zero == 0.0)            # True
print(math.copysign(1.0, neg_zero))  # -1.0
```

## Checking input and using floats in a program

### How do I accept a number between zero and two?

- `input()` gives you text. First check whether Python can turn it into a number. Then check whether that number is allowed.

```python
import math

raw = input("Temperature (0.0 to 2.0): ")
try:
    temp = float(raw)
except ValueError:
    print("Enter a valid number.")
else:
    if math.isfinite(temp) and 0.0 <= temp <= 2.0:
        print("Accepted:", temp)
    else:
        print("Enter a finite number between 0.0 and 2.0.")
```

- Enter `hello` and the conversion fails. Python runs the `except` block. Enter `3` and the conversion succeeds, but the number is too large. Enter `0.7` and you’ll see `Accepted: 0.7`.
- `0.0 <= temp <= 2.0` includes both ends. The range is a rule for this example.

### How do I check whether a float is a whole number?

- `is_integer()` returns `True` when a finite float has no fractional part. `as_integer_ratio()` shows the stored value as two integers you can divide.

```python
print((4.0).is_integer())        # True
print((4.5).is_integer())        # False
print((0.5).as_integer_ratio())  # (1, 2)
print((0.1).as_integer_ratio())  # (3602879701896397, 36028797018963968)
```

- `(1, 2)` means exactly one half. The longer pair for `0.1` shows why the stored number differs slightly from one tenth.

### How do I show a model’s score and response time?

- Suppose a model took `0.2456` seconds to answer and reported a confidence score of `0.942`. Here we display the time in seconds and the score as a percentage.

```python
latency_s = 0.2456
confidence = 0.942
print(f"Latency: {latency_s:.2f}s | Confidence: {confidence:.1%}")
# Latency: 0.25s | Confidence: 94.2%
```

- If you send these values as JSON, use `json.dumps(data, allow_nan=False)` after `import json`. Python then raises `ValueError` for `nan` or infinity because standard JSON can’t store them as numbers.

### Should I store a version number as a float?

```python
print(1.10 == 1.1)      # True   (loses the trailing zero!)
print("1.10" == "1.1")  # False  (keeps the real version string)
```

- A release called `"1.10"` can come after `"1.9"`. Treating it as a float would turn it into `1.1`. Keep the version as text so you don’t lose the zero.
