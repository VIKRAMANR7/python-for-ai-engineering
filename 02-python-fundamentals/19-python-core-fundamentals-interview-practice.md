# Python core fundamentals · Interview practice

**160 questions · 16 sections · Python 3.11 or newer**

Start with one section. For a mock interview, choose one prediction, one repair and one task from the final section. Give yourself 30 minutes and explain your decisions aloud.

### How to answer

- **Predict or trace** — Write the exact output before running the snippet. If it stops, name the exception and identify what ran first. For a trace, track changed values and skipped expressions.
- **Fix or fill** — Reproduce the failure or replace each `____`. Keep the stated behaviour for valid inputs and check the smallest case that could break your repair.
- **Write** — Start in a blank file. Use the given variables unless the prompt asks you to read input. Print only the requested result. Quotation marks around sample strings show their boundaries.
- **Test or explain** — Give a concrete example, the expected behaviour and the reason. When comparing two rules, find an input on which they disagree.

Treat each question as a fresh script. Some snippets contain deliberate errors. Assume input fits the stated constraints unless validation is part of the task. Use the standard library. Check a box once you can solve the question again without help.

## 1 · Reading and repairing a script

- [ ] **Q001 · Fix**   
  Keep both messages. Make the second one unconditional and the first one conditional on `ready`. Test both Boolean values.

  ```python
  ready = False
  if ready
  print("loaded")
      print("finished")
  ```

- [ ] **Q002 · Predict**   
  Run this as one file. What reaches the screen? How would the result change if the last line were `print(unknown)`?

  ```python
  print("starting")
  print("loading")
  print("done"
  ```

- [ ] **Q003 · Fix**   
  A teammate runs this in a notebook successfully after running an older cell. Why might a fresh script fail? Make the file self-contained.

  ```python
  limit = 30
  print(Limit - 2)
  ```

- [ ] **Q004 · Explain**   
  Which can be assignment targets in Python 3.11? Test `_`, `class`, `class_`, `3d`, `model.v2`, `match` and `total-cost`. Separate plain variable names from attribute assignments.

- [ ] **Q005 · Fix**   
  The script must count characters in a word and still use the built-in later. Identify the first failing expression and repair it without importing anything.

  ```python
  len = 3
  word = "model"
  print(len(word) - len)
  ```

- [ ] **Q006 · Write**   
  Print exactly `#1: Vikraman's "AI" demo`. Add a source comment on the same line that does not appear in the output.

- [ ] **Q007 · Predict**   
  Which text becomes the module documentation? Which strings appear on the screen?

  ```python
  """Request checker."""
  # Internal notes
  """Second note."""
  print(__doc__)
  ```

- [ ] **Q008 · Fix**   
  The intended total is 125. Repair the line break without using a backslash. Explain why no exception exposed the original mistake.

  ```python
  total = 100
  + 25
  print(total)
  ```

- [ ] **Q009 · Trace**   
  List the conditions under which each message appears. Rewrite so `retry` belongs only to a failed attempt when online.

  ```python
  online, ok = False, False
  if online:
      if ok:
          print("saved")
  else:
      print("retry")
  ```

- [ ] **Q010 · Explain**   
  Classify each failure as syntax, runtime or logic. Give a corrected line for each. Assume `n = 4` and the goal is to print its square. Try `print(n ** )`, `print(N ** 2)` and `print(n ^ 2)` separately.

## 2 · Assignment, unpacking and shared objects

- [ ] **Q011 · Trace**   
  Record the values of all three names after each assignment. Which original value disappears from these names?

  ```python
  a, b, c = 2, 5, 8
  a, b = b, a + b
  c, a = a, c - b
  print(a, b, c)
  ```

- [ ] **Q012 · Write**   
  Rotate `first, second, third` one place left in one assignment. Starting from `"A", "B", "C"`, produce `"B", "C", "A"`. Test repeated values.

- [ ] **Q013 · Predict**   
  What type does the middle name have in each case? What changes with just one input item?

  ```python
  a, *middle, z = "AB"
  print(a, middle, z)
  a, *middle, z = "ABCDE"
  print(middle)
  ```

- [ ] **Q014 · Fix**   
  Keep only the first and last readings. Make the assignment accept any sequence with at least two readings.

  ```python
  readings = (8, 2, 6, 5)
  first, last = readings
  print(first, last)
  ```

- [ ] **Q015 · Predict**   
  Which list changes? Explain the difference between the two updates.

  ```python
  a = b = [1]
  a += [2]
  b = b + [3]
  print(a, b, a is b)
  ```

- [ ] **Q016 · Trace**   
  Which position changes, and why? Rewrite so the original index is used for the update.

  ```python
  i = 0
  scores = [4, 6]
  i, scores[i] = 1, 9
  print(i, scores)
  ```

- [ ] **Q017 · Predict**   
  Does removing one name destroy the object? Give the output up to the first error.

  ```python
  draft = ["v1"]
  saved = draft
  del draft
  print(saved)
  print(draft)
  ```

- [ ] **Q018 · Fix**   
  Make `before` preserve the original contents. Explain why the two printed lengths currently agree.

  ```python
  active = ["a", "b"]
  before = active
  active.clear()
  print(len(before), len(active))
  ```

- [ ] **Q019 · Explain**   
  A reviewer says `x += y` always means exactly the same thing as `x = x + y`. Demonstrate one case where an observer sees a difference and one where it does not.

- [ ] **Q020 · Predict**   
  Does the annotation prevent the assignment? Identify the first operation that cannot run.

  ```python
  count: int = "12"
  print(type(count).__name__)
  print(count + 1)
  ```

## 3 · Types, equality and identity

- [ ] **Q021 · Predict**   
  Name the type of every value. Which single comma changes the type?

  ```python
  print(type((3)).__name__, type((3,)).__name__)
  print(type({}).__name__, type(set()).__name__)
  print(type(b"3").__name__, type(None).__name__)
  ```

- [ ] **Q022 · Write**   
  Given one value, print `boolean`, `integer`, `decimal`, `text`, `missing` or `other` for built-in bool, int, float, str, None or anything else. Test `False`, `0`, `0.0`, `"0"`, `None` and `[]`.

- [ ] **Q023 · Predict**   
  Which checks agree? Explain why a counter that accepts integers might accidentally accept a checkbox value.

  ```python
  print(True == 1, False == 0.0)
  print(isinstance(True, int), type(True) is int)
  print(True + True + 4)
  ```

- [ ] **Q024 · Fix**   
  Accept only positive whole-number values of built-in type `int`. Reject `True`, `2.0`, `"2"` and `None` without errors.

  ```python
  units = True
  print(isinstance(units, int) and units > 0)
  ```

- [ ] **Q025 · Predict**   
  Identify the comparisons that inspect the same object and those that inspect equal contents.

  ```python
  x = [1, 2]
  y = [1, 2]
  z = x
  print(x == y, x is y, x is z)
  z[0] = 4
  print(x == y, x == z)
  ```

- [ ] **Q026 · Explain**   
  A program compares two independently read names using `is`. Why might a test using two identical literals mislead you? Write a comparison that works regardless of object reuse.

- [ ] **Q027 · Predict**   
  How many keys survive? Explain which writes replace earlier values.

  ```python
  results = {0: "zero", False: "off", 0.0: "float", "0": "text"}
  print(len(results), results[False], results["0"])
  ```

- [ ] **Q028 · Predict**   
  Which operation fails? Describe the object immediately after the error, including any change that already happened.

  ```python
  record = ("A", [2])
  record[1] += [3]
  ```

- [ ] **Q029 · Write**   
  Given `raw = "தமிழ்"`, encode it as UTF-8 and decode it again. Print whether the text survived unchanged. Compare the number of bytes with the number of Python string elements.

- [ ] **Q030 · Explain**   
  Choose a type for each value and justify it with one operation you need. Consider a PIN code like `"0042"`, a count, a measured temperature, a yes/no answer and a score that has not arrived.

## 4 · Console input, output and formatting

- [ ] **Q031 · Predict**   
  Write the exact output including spaces and blank lines. Mark line endings on paper.

  ```python
  print("A", "B", sep=" / ", end="")
  print("C", end="\n\n")
  print("D", "E", sep="")
  ```

- [ ] **Q032 · Write**   
  Use one `print` call with `sep` and `end` to produce `run/07/ok!` without a final newline. Supply the three fields separately.

- [ ] **Q033 · Predict**   
  Compare printing the object with unpacking it. What is printed for an empty list?

  ```python
  items = ["red", "blue"]
  print(items, sep="|")
  print(*items, sep="|")
  print(*[], sep="|")
  ```

- [ ] **Q034 · Predict**   
  How many lines appear? Distinguish a real tab and newline from their printable representations.

  ```python
  s = "a\tb\nc"
  print(s)
  print(repr(s))
  print(f"{s!r}")
  ```

- [ ] **Q035 · Fix**   
  Produce exactly `Score: 87.50%` for `ratio = 0.875`. Repair the calculation or the format specifier.

  ```python
  ratio = 0.875
  print(f"Score: {ratio * 100:.2%}")
  ```

- [ ] **Q036 · Write**   
  Read a student name, roll code, age and marks on four lines. Preserve leading zeros in the code. For `Meena`, `007`, `019`, `87.5` print `007 | Meena | 19 | 87.50`. Assume valid input.

- [ ] **Q037 · Write**   
  Given `run = 7` and `delta = -2.5`, produce `R0007 [-2.50]`. Positive changes must show a plus sign. Do not cut off a five-digit run number.

- [ ] **Q038 · Trace**   
  The user types two spaces, then `05`, then a space and presses Enter. Predict both lines. What changes if they press Enter on an empty line?

  ```python
  raw = input()
  print(repr(raw), len(raw))
  print(int(raw))
  ```

- [ ] **Q039 · Explain**   
  A progress message has no newline and sometimes appears late when output is redirected. Change `print("Working", end="")` to request immediate flushing. What does this leave unchanged?

- [ ] **Q040 · Write**   
  A script runs as `python report.py 007 3`. Read the two arguments with `sys.argv`, preserve the ID and double the count. Print `007 6`. For the wrong number of arguments print `usage`. Assume a valid integer when present.

## 5 · Conversion and validation

- [ ] **Q041 · Predict**   
  Evaluate each conversion independently. Give its value and type or the exception class. Try `int(" +09 ")`, `int("9.0")`, `float("1e3")`, `int("1_000")` and `int("")`.

- [ ] **Q042 · Fix**   
  Preserve a negative sign and reject fractional text. Accept any input supported by `int(raw)`. Print `invalid` on conversion failure.

  ```python
  raw = "-12"
  if raw.isdigit():
      print(int(raw))
  else:
      print("invalid")
  ```

- [ ] **Q043 · Test**   
  Find a string that passes `isdigit()` but fails `int()`. Then find one that fails `isdigit()` but succeeds with `int()`. Include a non-ASCII character in at least one example.

- [ ] **Q044 · Write**   
  Read a four-character verification code. Accept exactly four ASCII digits, including `0000`. Reject `１２３４`, `+123` and surrounding whitespace. Print `valid` or `invalid`.

- [ ] **Q045 · Predict**   
  Which bases can infer the prefix? Evaluate `int("010", 10)`, `int("010", 0)`, `int("0b101", 0)` and `int("ff", 16)` separately.

- [ ] **Q046 · Fix**   
  Avoid losing precision in a large integer ID. Test the supplied value and compare the converted number with the original digits.

  ```python
  raw = "9007199254740993"
  value = int(float(raw))
  print(value)
  ```

- [ ] **Q047 · Write**   
  Parse a trimmed, case-insensitive switch. Accept `yes/y/true/1` and `no/n/false/0`. Print `True`, `False` or `invalid`. A blank response is invalid.

- [ ] **Q048 · Predict**   
  Predict the numeric results and their types. Which step discards a fractional part?

  ```python
  print(int(-3.99), int(3.99))
  print(float(True), str(False), repr(str(None)))
  print(int(float("2.9e1")))
  ```

- [ ] **Q049 · Write**   
  Read exactly two whitespace-separated integers from one line. Print their product or `invalid`. Test `3   -4`, `2`, `1 2 3`, `x 3` and a blank line.

- [ ] **Q050 · Explain**   
  An empty line and an exhausted input stream reach `input()`. How do their outcomes differ? Write a one-read script that prints `blank`, `end` or `received`. Treat spaces as received text.

## 6 · Integer arithmetic and boundaries

- [ ] **Q051 · Predict**   
  For each pair, predict quotient and remainder before checking with `divmod`. Verify `a == b * q + r` for `(13, -5)`, `(-13, -5)`, `(-2, 5)` and `(0, -5)`.

- [ ] **Q052 · Write**   
  Convert nonnegative seconds into `HH:MM:SS`. Hours may exceed 23. Test `0`, `59`, `3600` and `90061`, which must produce `25:01:01`.

- [ ] **Q053 · Write**   
  Find the number of batches for `n` records with capacity `k`. Use only integer arithmetic. Require `n >= 0` and `k > 0`. Test `0`, `1`, `k`, `k+1` and `10**30 + 1` with `k = 10`.

- [ ] **Q054 · Fix**   
  This average should retain fractions. For an empty group print `no data`. Test `(7, 2)`, `(0, 4)` and `(0, 0)`.

  ```python
  total, count = 7, 2
  print(total // count)
  ```

- [ ] **Q055 · Write**   
  A clock shows hour `h` from 0 to 23. Apply any signed shift in hours. For `h = 2` and `shift = -27` print `23`. Use one arithmetic expression.

- [ ] **Q056 · Predict**   
  Compare the values and types. Which operation changes the left variable's type?

  ```python
  a = 12
  a /= 3
  b = 12.0 // 3
  print(a, b, type(a), type(b))
  print(2 ** -3, 0 ** 0)
  ```

- [ ] **Q057 · Write**   
  Split 101 indivisible credits among four people as evenly as possible. Print the base share and the number of people who receive one extra. Generalise to a nonnegative amount and a positive group size.

- [ ] **Q058 · Fix**   
  The program must give the last digit of the magnitude of a signed integer. Give the smallest negative counterexample by absolute value and correct the expression.

  ```python
  n = -21
  print(n % 10)
  ```

- [ ] **Q059 · Write**   
  Given two integers, print the integer halfway between them, rounding down when necessary. Test `(-5, 2)` and two consecutive integers larger than `10**25`. Avoid floats.

- [ ] **Q060 · Test**   
  Someone claims `int(a / b)` always equals `a // b` for nonzero integer `b`. Produce two failures with different causes, one involving signs and one involving precision.

## 7 · Floating point and exact numbers

- [ ] **Q061 · Predict**   
  Which comparisons succeed? Explain why changing only the print format does not change the stored number.

  ```python
  x = 0.1 + 0.2
  print(x, f"{x:.2f}", x == 0.3)
  print(round(x, 2) == 0.3)
  ```

- [ ] **Q062 · Predict**   
  Predict all four results. Separate ties between integers from the way a decimal literal is stored.

  ```python
  print(round(2.5), round(3.5), round(-2.5), round(2.675, 2))
  ```

- [ ] **Q063 · Fix**   
  Treat values within `0.000001` of zero as close, including the boundary. Show why the original check misses `1e-8`.

  ```python
  import math
  x = 1e-8
  print(math.isclose(x, 0.0, rel_tol=1e-6))
  ```

- [ ] **Q064 · Write**   
  Compare two finite readings using only an absolute tolerance of `0.25`. Test `(8, 8.25)`, `(8, 8.5)` and `(10**10, 10**10 + 1)`. The last pair must fail.

- [ ] **Q065 · Predict**   
  What does a missing numeric measurement do to these comparisons? How would you detect it explicitly?

  ```python
  x = float("nan")
  print(x == x, x != x, x < 0, x >= 0, bool(x))
  ```

- [ ] **Q066 · Fix**   
  Only finite percentages from 0 through 100 are valid. Find a value accepted incorrectly and close the gap.

  ```python
  score = float("nan")
  if score < 0 or score > 100:
      print("invalid")
  else:
      print("valid")
  ```

- [ ] **Q067 · Predict**   
  Which outputs distinguish positive and negative zero? Include the sign returned by `copysign`.

  ```python
  import math
  z = -0.0
  print(z == 0.0, bool(z), str(z), math.copysign(1, z))
  ```

- [ ] **Q068 · Write**   
  Use `Decimal` with text inputs to total three items at `"0.10"` and two at `"0.20"`. Print exactly `0.70`. Compare that total with one constructed from float inputs.

- [ ] **Q069 · Write**   
  Round the text amounts `"2.345"` and `"-2.345"` to two decimal places using `Decimal` and `ROUND_HALF_UP`. Require `2.35` and `-2.35`. Keep trailing zeros for `"2"`.

- [ ] **Q070 · Predict**   
  Which comparisons give exact equality? Explain which input carries a binary approximation.

  ```python
  from fractions import Fraction
  print(Fraction(1, 3) * 3 == 1)
  print(Fraction("0.1") == Fraction(1, 10))
  print(Fraction(0.1) == Fraction(1, 10))
  ```

- [ ] **Q071 · Trace**   
  Identify the first exception and why the final line is skipped. Repair the expression while retaining decimal arithmetic.

  ```python
  from decimal import Decimal
  price = Decimal("1.20")
  print(price * 2)
  print(price + 0.5)
  print("done")
  ```

- [ ] **Q072 · Test**   
  Give inputs for which the two totals differ. Try `1e16`, `1.0` and `-1e16` in different orders. Compare the results with `math.fsum`.

  ```python
  a, b, c = 1e16, 1.0, -1e16
  print((a + b) + c, a + (b + c))
  ```

## 8 · Truthiness, missing values and short-circuiting

- [ ] **Q073 · Predict**   
  Write the exact values and their types. Which results are actually Booleans?

  ```python
  print("" or 0 or "fallback")
  print("ready" and [] and 7)
  print(not "0", bool(" "), bool([False]))
  ```

- [ ] **Q074 · Fix**   
  An explicit limit of zero disables output. Only `None` should activate the default. Test `None`, `0` and `12`.

  ```python
  limit = 0
  effective = limit or 50
  print(effective)
  ```

- [ ] **Q075 · Write**   
  Given one optional string, print `missing` for `None`, `blank` for empty or whitespace-only text and `present` otherwise. Treat `"None"` and `"0"` as present.

- [ ] **Q076 · Predict**   
  Which expressions evaluate their right side? Predict the first error, then evaluate the lines independently.

  ```python
  print(False and 1 / 0)
  print("go" or unknown)
  print(0 or 1 / 0)
  ```

- [ ] **Q077 · Fill**   
  Replace both blanks so the expression always produces a Boolean and never divides by zero. A ratio must be strictly greater than 2.

  ```python
  n, d = 8, 0
  ok = d ____ 0 ____ n / d > 2
  print(ok)
  ```

- [ ] **Q078 · Predict**   
  Give all results and decide whether the empty case suits a form that requires at least one approval.

  ```python
  print(all([]), any([]))
  print(all([1, "0", True]), any([0, None, ""]))
  print(all([True, []]), any([False, [0]]))
  ```

- [ ] **Q079 · Write**   
  A batch may proceed only if it has at least one check and every check is true. Inputs are lists of Booleans. Print a Boolean for `[]`, `[True]` and `[True, False]`. Avoid an explicit loop.

- [ ] **Q080 · Fix**   
  The caller requires exactly `True` or `False` for every input. Preserve the intended rule that a nonempty name is required and it must start with A.

  ```python
  name = ""
  allowed = name and name.startswith("A")
  print(allowed)
  ```

- [ ] **Q081 · Trace**   
  Which labels appear, in what order, and what is assigned to `result`? Explain the role of the value returned by `print`.

  ```python
  result = print("A") or "ok" and print("B") or 9
  print(result)
  ```

- [ ] **Q082 · Explain**   
  A form has three states, `True`, `False` and `None`. Show an input where `if not consent` loses information. Write a three-way decision that preserves every state.

## 9 · Operators and evaluation order

- [ ] **Q083 · Predict**   
  Insert parentheses to show the actual evaluation order. Then calculate the two values.

  ```python
  print(18 - 8 // 3 * 2 + 1)
  print(2 ** 3 * 2 ** 2)
  ```

- [ ] **Q084 · Fill**   
  Use only parentheses to make `2 + 3 * 4 ** 2` produce `400`. Give a different parenthesisation that produces `80`.

- [ ] **Q085 · Predict**   
  Explain how a leading minus sign and a negative exponent interact with powers.

  ```python
  print(-3 ** 2, (-3) ** 2, 3 ** -2)
  print(2 ** 2 ** 3, (2 ** 2) ** 3)
  ```

- [ ] **Q086 · Trace**   
  How many lines of input are consumed if the first line is `-1`? What if it is `5` and the next is `8`? Explain the comparison chain.

  ```python
  print(0 < int(input()) < int(input()))
  ```

- [ ] **Q087 · Fix**   
  The test should allow exactly `"pdf"` or `"txt"`. Show a failing input and repair it in two different ways.

  ```python
  kind = "exe"
  print(kind == "pdf" or "txt")
  ```

- [ ] **Q088 · Predict**   
  Explain why looking for a substring, a list element and a dictionary key can give different results.

  ```python
  print("ai" in "train", "ai" in ["train"])
  print("ok" in {"state": "ok"}, "ok" in {"state": "ok"}.values())
  ```

- [ ] **Q089 · Fix**   
  Reject values outside the inclusive interval from 10 to 20. Use a chained comparison and then write an equivalent test without chaining.

  ```python
  x = 21
  print(10 > x > 20)
  ```

- [ ] **Q090 · Predict**   
  Identify which comparison uses character order. Evaluate the last line separately if it fails.

  ```python
  print("20" < "3", "Z" < "a")
  print(20 == "20")
  print(20 < "20")
  ```

- [ ] **Q091 · Write**   
  Two independent flags indicate whether a text field and a file were supplied. Print `True` only when exactly one is present. Test all four Boolean pairs. Give two expressions.

- [ ] **Q092 · Test**   
  Find Boolean values of `a`, `b` and `c` that distinguish `a or b and c` from `(a or b) and c`. Explain which operands are skipped in each version.

## 10 · Bitwise operations

- [ ] **Q093 · Predict**   
  Write each result in decimal and binary. Identify which bits survive each operation.

  ```python
  a, b = 0b1100, 0b1010
  print(a & b, a | b, a ^ b)
  ```

- [ ] **Q094 · Write**   
  Flags `READ = 1`, `WRITE = 2` and `EXPORT = 4` may be combined. Given `flags = 5`, print separate Booleans for each permission. Then test `0` and `7`.

- [ ] **Q095 · Write**   
  Starting from `flags = 5`, enable bit 1, clear bit 0, then toggle bit 2. Print the value after each change. Bit 0 is the rightmost bit. Use masks, with no arithmetic addition or subtraction.

- [ ] **Q096 · Predict**   
  Compare negative right shifts with division. Which operation fails on the final line?

  ```python
  print(3 << 2, 19 >> 2, -7 >> 1)
  print(4 << -1)
  ```

- [ ] **Q097 · Fix**   
  Invert only the lowest eight bits of an integer from 0 to 255. For `5` the result must be `250`. Test 0 and 255 too.

  ```python
  value = 5
  print(~value)
  ```

- [ ] **Q098 · Explain**   
  Show why `and` cannot replace `&` when checking flags. Use two nonzero integers with no set bits in common. Compare both values and types.

## 11 · Decisions and boundary tests

- [ ] **Q099 · Write**   
  Classify integer ages. Outside 0–120 print `invalid`. Use `child` below 13, `teen` from 13 to 17, `adult` from 18 to 59 and `senior` from 60. Supply tests just below and at every transition.

- [ ] **Q100 · Fix**   
  A mark of 90 or more should earn A, 75–89 B, 50–74 C and below 50 F. Assume integer marks from 0 to 100. Correct the order and test every cutoff.

  ```python
  mark = 94
  if mark >= 50:
      print("C")
  elif mark >= 75:
      print("B")
  elif mark >= 90:
      print("A")
  else:
      print("F")
  ```

- [ ] **Q101 · Write**   
  Print the middle value of three integers using comparisons alone. Do not sort or use `min` or `max`. Test all distinct values, two equal values and three equal values.

- [ ] **Q102 · Write**   
  Given a positive year, print whether it is a leap year. Years divisible by 4 qualify except century years unless divisible by 400. Test 1900, 2000, 2024 and 2100.

- [ ] **Q103 · Write**   
  Given three integer side lengths, reject nonpositive lengths and triangles where any two sides sum to at most the third. Otherwise print `equilateral`, `isosceles` or `scalene`. Test `(1, 2, 3)` and `(3, 3, 4)`.

- [ ] **Q104 · Fix**   
  Print exactly one label. Zero must print only `zero`. Show what happens before the fix.

  ```python
  n = 0
  if n == 0:
      print("zero")
  if n < 0:
      print("negative")
  else:
      print("positive")
  ```

- [ ] **Q105 · Write**   
  A print shop charges ₹2 each for the first 10 pages, ₹1 each for the next 40 and ₹0.50 each thereafter. Print the total with two decimals. For 51 pages expect `60.50`. Reject negative counts.

- [ ] **Q106 · Write**   
  A parcel qualifies when weight is at most 5 kg and the longest side is at most 60 cm. Reject nonpositive measurements first. Print `invalid`, `standard` or `oversize`. Test exactly one failing dimension at a time.

- [ ] **Q107 · Fill**   
  Complete the expression so a positive balance means `credit`, zero means `settled` and a negative balance means `due`. Rewrite using ordinary branches.

  ```python
  balance = -1
  label = "credit" if ____ else "settled" if ____ else "due"
  print(label)
  ```

- [ ] **Q108 · Test**   
  A candidate may enter if their score is at least 60 and either their ID is verified or a supervisor approved them. Find tests that individually demonstrate the effect of all three conditions. Include a below-cutoff score with both approvals.

- [ ] **Q109 · Write**   
  Given a time such as `23:45`, accept only two ASCII digits on each side of one colon, hours 00–23 and minutes 00–59. Test `9:30`, `24:00`, `23:60` and `00:00`. Avoid exceptions on malformed input.

- [ ] **Q110 · Explain**   
  A discount rule says “members or students with orders over ₹500”. Write two plausible interpretations. Give one customer for whom the two interpretations disagree and ask one clarifying question.

## 12 · Pattern matching and control flow

- [ ] **Q111 · Write**   
  Use `match` to map `"start"` and `"resume"` to `running`, `"pause"` to `paused`, `"stop"` to `done` and anything else to `unknown`. Treat case as significant.

- [ ] **Q112 · Fix**   
  The intent is to recognise only the literal text `quit`. Why does this program fail before processing input? Repair the pattern.

  ```python
  command = "save"
  match command:
      case quit:
          print("exit")
      case _:
          print("continue")
  ```

- [ ] **Q113 · Predict**   
  Which branch runs? What happens if the input becomes `("open", "")` or `["open", "a", "b"]`?

  ```python
  command = ["open", "a"]
  match command:
      case ["open", path] if path:
          print(path)
      case ["open", _]:
          print("empty")
      case _:
          print("bad")
  ```

- [ ] **Q114 · Write**   
  Match a dictionary with `"kind": "text"` and a nonempty string under `"body"`. Print the body, allowing extra keys. Otherwise print `invalid`. Test a missing key, `None` and an unrelated extra field.

- [ ] **Q115 · Predict**   
  What happens for `True`, `1` and `1.0`? Rearrange the cases so a Boolean true gets its own label.

  ```python
  value = True
  match value:
      case 1:
          print("one")
      case True:
          print("enabled")
      case _:
          print("other")
  ```

- [ ] **Q116 · Write**   
  Rewrite a nested decision as a flat chain. Missing text has priority, then a blocked account, then a full queue. Otherwise print `accepted`. Supply one test that reaches each outcome.

  ```python
  text, blocked, full = "hello", True, True
  if text:
      if not blocked:
          if not full:
              print("accepted")
          else:
              print("full")
      else:
          print("blocked")
  else:
      print("missing")
  ```

## 13 · Debugging under interview conditions

- [ ] **Q117 · Fix**   
  A teammate expects the character count, but sees a Boolean. Keep the assignment expression `:=` and correct its grouping. Test lengths 0, 3 and 4.

  ```python
  text = "chat"
  if n := len(text) > 3:
      print(n)
  ```

- [ ] **Q118 · Fix**   
  The converter should accept a decimal string or a missing value. Print `missing` for `None` and `bad` for malformed text. Preserve the valid result zero.

  ```python
  raw = None
  try:
      print(float(raw))
  except ValueError:
      print("bad")
  ```

- [ ] **Q119 · Trace**   
  What is printed when the input is `0`, `4` or `bad`? Identify any unhandled exception and add a specific handler.

  ```python
  try:
      n = int(input())
      print(12 / n)
  except ValueError:
      print("bad")
  else:
      print("ok")
  finally:
      print("end")
  ```

- [ ] **Q120 · Fix**   
  Find the input that causes an exception and the one that prints the wrong character. Support `None`, `""`, `"  "` and `" Ready "`. Print the first non-space character or `empty`.

  ```python
  raw = "   "
  if raw.strip() and raw is not None:
      print(raw[0])
  else:
      print("empty")
  ```

- [ ] **Q121 · Fix**   
  Treat two missing ratings as `unrated`. If only one exists, use it. Otherwise print their average. Zero is valid. Demonstrate at least two distinct wrong results before repairing.

  ```python
  a, b = 0, 4
  print((a + b) / 2 if a and b else a or b)
  ```

- [ ] **Q122 · Fill**   
  Complete the guard so only nonempty strings of at most 20 characters after trimming pass. Non-string values must never reach `strip`.

  ```python
  value = 8
  if ____ and ____:
      print("ok")
  else:
      print("bad")
  ```

- [ ] **Q123 · Fix**   
  Charge only for tokens above the free allowance. Give a counterexample where the original prints a negative cost and one where it silently uses the wrong rate.

  ```python
  tokens, free, rate = 3, 5, 2
  print(tokens - free * rate)
  ```

- [ ] **Q124 · Test**   
  An input validator accepts `raw.isnumeric()` and then calls `float(raw)`. Provide one accepted value that crashes and one rejected decimal value that converts. Define a rule for accepting finite floats instead.

- [ ] **Q125 · Trace**   
  Compare a successful and a failed conversion. When does the old binding survive? What would change if the first line were removed?

  ```python
  score = 10
  try:
      score = int("high")
  except ValueError:
      print(score)
  print(score)
  ```

- [ ] **Q126 · Fix**   
  This calculator should support `+`, `-`, `*` and `/`. Print `unsupported` for any other symbol and `zero divisor` only for division by zero. Explain why addition currently fails.

  ```python
  a, b, op = 7, 0, "+"
  choices = {"+": a + b, "-": a - b, "*": a * b, "/": a / b}
  print(choices[op])
  ```

## 14 · AI application scenarios

- [ ] **Q127 · Write**   
  A request has a context limit of 8,192 tokens. System instructions, user text and reserved output all count. Given three nonnegative integers, print `fits` or `over by N`. Test `(512, 7168, 512)` and a request one token larger.

- [ ] **Q128 · Write**   
  Choose between models A and B. A holds 4,096 tokens at 3 credits per request. B holds 16,384 at 8 credits. Given a positive token count, a nonnegative budget and two availability flags, print the cheapest available model that fits both limits, or `none`. Test an unavailable A and an exact budget.

- [ ] **Q129 · Write**   
  Read two nonnegative counts for input and output tokens. Charge ₹0.15 and ₹0.60 per 1,000 respectively, prorated without rounding each component. Use decimal arithmetic and round the total half up to paise. For 500 of each print `0.38`.

- [ ] **Q130 · Write**   
  A model temperature comes from a form. `None` means use `0.7`. Accept finite numeric text from 0 to 2 inclusive, including `"0"`. For blank, malformed or out-of-range input print `invalid`. Print accepted settings to one decimal place.

- [ ] **Q131 · Test**   
  A classifier uses `round(score, 2) >= 0.80` to decide whether to auto-accept. The policy applies to the original score. Find a false acceptance, correct the rule and show how to display a rounded score without affecting the decision.

- [ ] **Q132 · Write**   
  Given an HTTP status and the number of retries already made, print `success` for 200–299. For 429 or 500–599 print `retry` only if fewer than three retries have occurred. Print `stop` otherwise. Test 299, 300, 429, 499, 500 and 600.

- [ ] **Q133 · Write**   
  A retrieved document has an ID and a body, each a string or `None`. Reject a missing or blank ID before checking for missing or blank content. Print `bad id`, `bad body` or `accepted`. Keep the original body unchanged, including whitespace.

- [ ] **Q134 · Write**   
  For one incoming record, a blank body always means `rejected`. Otherwise an ID in `seen` means `duplicate`. For any other record add its ID to `seen` and print `accepted`. Start with `seen = {"A"}`. Check `("A", " ")`, `("B", "text")` and `("B", "again")` in order.

- [ ] **Q135 · Fix**   
  The app must distinguish a missing cache entry from a cached empty answer. The cache contains only strings. Print `hit` for an existing key and `miss` otherwise. Show a test for each.

  ```python
  cache = {"q1": ""}
  key = "q1"
  print("hit" if cache.get(key) else "miss")
  ```

- [ ] **Q136 · Write**   
  You receive a latency in milliseconds as text. Reject malformed, negative and non-finite values. Below 1,000 print milliseconds with one decimal, otherwise print seconds with two decimals. Choose the unit before rounding. Test `"999.99"`, `"1000"` and `"inf"`.

- [ ] **Q137 · Write**   
  A summary may contain at most 30% of the original word count, with a minimum allowance of one word. Round the allowance down using integers. Reject nonpositive source or summary counts. For `(9, 2)` print `ok` and for `(9, 3)` print `too long`.

- [ ] **Q138 · Explain**   
  Two search results both display `0.83` after rounding. Give distinct original scores that produce this display. Write a rule that ranks by the original value and uses the smaller integer document ID on an exact tie. Demonstrate both cases.

## 15 · Reverse reasoning and follow-up questions

- [ ] **Q139 · Write**   
  Find every integer `n` between -20 and 20 for which `n // 4 == -2` and `n % 2 == 1`. Solve on paper first, then verify each candidate using Python.

- [ ] **Q140 · Test**   
  Find a pair of values `a` and `b` such that `a == b` is true, `a is b` is false and `type(a) is type(b)` is false. Then change the pair so all three checks are true without relying on literal caching.

- [ ] **Q141 · Fill**   
  Supply values that cause exactly `B` and then `D` to print. Find two different assignments that do so. Use only integers.

  ```python
  x, y = ____, ____
  if x and y:
      print("A")
  elif x or y:
      print("B")
  else:
      print("C")
  if x < y:
      print("D")
  ```

- [ ] **Q142 · Explain**   
  A terminal displays `007`. Give three different Python values and matching print statements that produce this appearance. How would you tell the original types apart if you could inspect the variables?

- [ ] **Q143 · Test**   
  Find a real number for which truncating toward zero, flooring and rounding to the nearest integer do not all agree. Can all three results be different for one finite float? Defend your answer.

- [ ] **Q144 · Trace**   
  Can the final line print `True True False`? Give concrete integer inputs or explain why the comparisons prevent it.

  ```python
  a, b, c = 1, 2, 3
  print(a < b, b < c, a < c)
  ```

- [ ] **Q145 · Fix**   
  A script rereads input each time a branch is checked. Preserve the first response and consume exactly one line. Demonstrate the error with the two lines `no` and `yes`.

  ```python
  if input() == "yes":
      print("yes")
  elif input() == "no":
      print("no")
  else:
      print("invalid")
  ```

- [ ] **Q146 · Write**   
  Without using `if`, `match` or a conditional expression, print the number of strictly positive values among three integers. Try `(-1, 0, 5)` and `(1, 1, 1)`. Explain the type of the result.

- [ ] **Q147 · Test**   
  A developer replaced `not (p and q)` with `not p and not q`. Produce the complete truth table for Boolean inputs. Provide a correct replacement that pushes the negation onto each input.

- [ ] **Q148 · Explain**   
  After running the snippet, a reviewer says `print` failed because the second line displays `None`. Identify what was displayed and what was stored. Rewrite it so the message can be reused and appears once.

  ```python
  message = print("saved")
  print(message)
  ```

- [ ] **Q149 · Write**   
  Construct a single expression that returns the first value unless it is `None`, then the second unless it is `None`, then `"unknown"`. Preserve `False`, zero and empty strings in either position. Give one test for each position.

- [ ] **Q150 · Test**   
  A function accepts an integer percentage from 0 to 100 inclusive, excluding Booleans. Design a small test suite that detects each of these faulty changes separately. The lower bound becomes strict, the upper bound becomes strict, the bounds use `or`, floats are allowed, or Booleans are allowed. State the expected decision for every test.

## 16 · Mixed live-coding rounds

- [ ] **Q151 · Write**   
  **Examcel scoring.** Read total, correct and wrong counts as integers. Reject negative counts, a zero total or attempts above the total. Award 3 points for each correct answer and subtract 1 for each wrong answer. Unanswered questions score zero. For `100 72 18` print `score=198 unanswered=10`. Include an all-wrong paper.

- [ ] **Q152 · Write**   
  **Passing without rounding.** Given positive maximum marks and earned marks between zero and the maximum, both integers, require at least 60% to pass. Print `PASS` or `FAIL` and a percentage to one decimal place. For `5999/10000` the display rounds to `60.0%` but the decision must be `FAIL`.

- [ ] **Q153 · Write**   
  **Student card.** Read a name, a three-digit ASCII roll code and a score on separate lines. Trim the name, preserve the code and accept only finite scores from 0 to 100. Report the first invalid field in input order. For `"  Ravi "`, `"009"` and `"80"` print `009 - Ravi - 80.00`.

- [ ] **Q154 · Write**   
  **One login attempt.** Use fictional credentials `"learner"` and `"0042"`. A locked account always prints `locked`. Otherwise trim only the username and compare both fields exactly. Print `success` or `failed` without displaying either field. Include a code with leading whitespace.

- [ ] **Q155 · Write**   
  **Safe division.** Read two lines as integers. Print `invalid input` if either conversion fails, `cannot divide` for a zero divisor, otherwise the quotient with three decimals. Use specific exception handlers. Test `bad` paired with `0` and `-1` paired with `8`.

- [ ] **Q156 · Write**   
  **Elapsed time.** Given two valid 24-hour times in `HH:MM` format, print minutes elapsed. A smaller ending time means the next day. Equal times mean zero. Test `23:55 → 00:10`, `00:00 → 00:00` and `12:30 → 13:00`.

- [ ] **Q157 · Write**   
  **Compare two offers.** Offer A deducts 15% capped at ₹120. Offer B deducts ₹90 when the subtotal is at least ₹500 and nothing otherwise. Given a positive whole-rupee subtotal, print the better offer or `tie` and the final total to two decimals. Test ₹499, ₹500, ₹600 and ₹900.

- [ ] **Q158 · Test**   
  **Review a teammate's decision.** A result may be published only when it is reviewed, contains no private data and has either a source or a manual exemption. Find two distinct ways the code can publish an ineligible result. Correct it and show one valid exemption.

  ```python
  reviewed, private = False, True
  source, exempt = False, True
  publish = reviewed and not private and source or exempt
  print(publish)
  ```

- [ ] **Q159 · Write**   
  **One-row import.** Read one line containing exactly three fields separated by `;`. No field contains that delimiter. Trim each field. Require a nonempty ID, an integer quantity above zero and a finite nonnegative decimal price. Print `bad row` on any error. For `007;3;2.50` print `007 7.50`. Round the total half up to two places.

- [ ] **Q160 · Write**   
  **Summariser intake.** Given optional text, an optional integer output limit and a Boolean service flag, report the first failure in this order. Missing or blank text gives `empty`. A limit outside 1–500 or a Boolean limit gives `invalid limit`. An offline service gives `unavailable`. Only `None` selects the default limit of 100. Otherwise print the trimmed character count and limit as `chars=5 limit=100` for `" hello "` with the default. Give a test for each outcome and one with simultaneous failures.
