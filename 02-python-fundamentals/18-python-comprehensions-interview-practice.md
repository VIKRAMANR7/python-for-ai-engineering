# Python comprehensions · Interview practice

## 1 List comprehensions

- [ ] **Q001** Build a list of squares from `[-3, 0, 2, -3]`. Keep repeated results in their original positions.

- [ ] **Q002** Given `["  rag", "Python  ", " AI "]`, remove outer spaces and convert each label to lowercase.

- [ ] **Q003** Create a list of word lengths from `["loop", "", "AI", "a b"]`. Count spaces inside a word.

- [ ] **Q004** Convert `["007", "-3", "0"]` into integers. What happens to the leading zeros?

- [ ] **Q005** Turn `"aB 7"` into a list of individual characters in reverse order. Preserve the space.

- [ ] **Q006** Given `[("A", 12), ("B", 8)]`, build one string per pair in the format `"A scored 12"`.

## 2 Rewrite each loop as a comprehension

- [ ] **Q007** Replace the loop with one list comprehension. Keep the original prices unchanged.

  ```python
  prices = [10, 25, 40]
  result = []
  for price in prices:
      result.append(round(price * 1.18, 2))
  ```

- [ ] **Q008** Keep the same output order and handle a line containing only spaces.

  ```python
  lines = ["  first ", "  ", "next", ""]
  result = []
  for line in lines:
      if line.strip():
          result.append(line.strip())
  ```

- [ ] **Q009** Rewrite this loop without using continue.

  ```python
  values = [0, 2, -4, 0]
  result = []
  for x in values:
      if x == 0:
          continue
      result.append(12 / x)
  ```

- [ ] **Q010** Replace the loop with one comprehension that keeps every input position.

  ```python
  values = [3, None, 0, None]
  result = []
  for x in values:
      if x is None:
          result.append("missing")
      else:
          result.append(x)
  ```

- [ ] **Q011** Rebuild the same dictionary in one comprehension.

  ```python
  names = ["Ana", "Raj", "Bo"]
  result = {}
  for name in names:
      result[name] = len(name)
  ```

- [ ] **Q012** Rebuild the same set in one comprehension.

  ```python
  events = [("A", 200), ("B", 500), ("A", 503)]
  result = set()
  for user, status in events:
      if status >= 400:
          result.add(user)
  ```

## 3 Expand each comprehension into ordinary loops

- [ ] **Q013** Rebuild result using an empty list and append. Verify that the original strings are unchanged.

  ```python
  words = ["river", "bank"]
  result = [word[::-1] for word in words]
  ```

- [ ] **Q014** Expand the expression and show which values reach the division.

  ```python
  values = [4, 0, -2, 5]
  result = [20 / x for x in values if x > 0]
  ```

- [ ] **Q015** Write the equivalent loop with a separate line for each decision.

  ```python
  scores = [90, -1, 50, 70]
  result = ["pass" if s >= 70 else "review" for s in scores if s >= 0]
  ```

- [ ] **Q016** Expand this comprehension. Trace the value under each key after every turn.

  ```python
  words = ["sun", "sea", "moon"]
  result = {w[0]: w for w in words}
  ```

- [ ] **Q017** Write an equivalent loop that builds the same set of positions.

  ```python
  flags = [True, False, False, True]
  result = {i for i, flag in enumerate(flags) if not flag}
  ```

- [ ] **Q018** Expand the comprehension using nested loops. Record the order in which pairs are added.

  ```python
  result = [(i, j) for i in range(4) for j in range(i)]
  ```

## 4 Filtering

- [ ] **Q019** Keep only negative numbers in `[-5, 0, 3, -2, 0]`. What should an empty input produce?

- [ ] **Q020** Keep every item except `None` in `[False, 0, None, "", 7]`.

- [ ] **Q021** Keep the original strings whose trimmed length is at least three. Use `["  a ", " cat ", "sky", "  "]`.

- [ ] **Q022** From `"a1B2-03"`, extract the decimal digits as integers in order.

- [ ] **Q023** Keep filenames ending in `.pdf` regardless of case. Preserve each original filename. Try `["A.PDF", "b.pdf.tmp", "c.pdf"]`.

- [ ] **Q024** From `["", "Ada", "eve", "Bob"]`, collect the first character of each nonempty name beginning with an uppercase letter.

## 5 Choosing a value for every item

- [ ] **Q025** Label each integer in `[-3, 0, 4, 7]` as `"even"` or `"odd"`.

- [ ] **Q026** Replace each negative reading with zero. Leave non-negative readings unchanged.

- [ ] **Q027** Replace blank or whitespace-only names with `"Guest"`. Trim the remaining names.

- [ ] **Q028** For each number in `[5, 0, -2]`, produce its reciprocal or `None` when the number is zero.

- [ ] **Q029** Given `["hi", "python", "loop"]`, shorten words longer than four characters to their first four characters followed by `"..."`. Keep shorter words intact.

- [ ] **Q030** Given `[("Ria", True), ("Tom", False)]`, keep the names of active users and put `"inactive"` in every other position.

## 6 Combining conditions

- [ ] **Q031** Keep numbers divisible by both 3 and 5 from the integers 1 through 60.

- [ ] **Q032** Keep words that start with a vowel or end in a digit. Ignore empty words and treat uppercase vowels like lowercase vowels.

- [ ] **Q033** Keep numbers divisible by exactly one of 2 and 3. Test `[2, 3, 6, 7, 12]`.

- [ ] **Q034** From `[None, 0, 2, -3, 8]`, keep positive numbers below 8. Write one version with consecutive filters and another with a single filter.

- [ ] **Q035** Discard scores outside 0 through 100 inclusive. Label the remaining scores `"pass"` at 50 or above and `"fail"` otherwise. Use `[-1, 0, 49, 50, 100, 101]`.

- [ ] **Q036** From a list of strings, ignore blank lines and lines whose first non-space character is `#`. Return the remaining lines with outer spaces removed.

## 7 Ranges, positions and paired inputs

- [ ] **Q037** Generate the positive multiples of 7 up to and including a non-negative limit n. Test n equal to 0, 7 and 15.

- [ ] **Q038** Produce the countdown `[10, 7, 4, 1]` using a negative step.

- [ ] **Q039** Return the zero-based positions of all occurrences of `"red"` in `["red", "blue", "red"]`.

- [ ] **Q040** Number names starting at 1 before skipping empty names. For `["Ana", "", "Bo"]`, produce `["1. Ana", "3. Bo"]`.

- [ ] **Q041** Given `[5, 9, 6, 6]`, return each value minus its immediate predecessor, starting with the second value.

- [ ] **Q042** Pair `["A", "B", "C"]` with `[10, 20]` using ordinary zip. Which record is left out? Repeat with strict length checking and identify the exception.

- [ ] **Q043** Given two equal-length lists of predicted and actual labels, return only the indexes where they disagree.

## 8 Dictionary comprehensions

- [ ] **Q044** Map each word in `["ai", "data", "model"]` to its uppercase spelling.

- [ ] **Q045** Map each name to its last zero-based position in `["Ana", "Bo", "Ana"]`.

- [ ] **Q046** Increase every value in `{"tea": 20, "rice": 50}` by 10 percent. Round each result to two decimal places.

- [ ] **Q047** From a dictionary of stock counts, keep only positive counts and convert the retained keys to uppercase.

- [ ] **Q048** Swap the keys and values of `{"red": 1, "blue": 2}`. Then give an input where the swap loses a name.

- [ ] **Q049** Given `{"active": True, "count": 0, "note": None}`, remove only entries with a missing value represented by None.

- [ ] **Q050** Build a dictionary mapping each distinct character in `"banana"` to all its zero-based positions in ascending order.

## 9 Set comprehensions

- [ ] **Q051** Build a set of unique lowercase tags from `[" AI ", "ai", "", "RAG", "  "]`. Ignore empty tags after trimming.

- [ ] **Q052** Find all distinct remainders when the integers 1 through 12 are divided by 5.

- [ ] **Q053** Extract the distinct email domains from a list of valid addresses with one @ each. Compare domains without regard to case.

- [ ] **Q054** Given a list of integer pairs, build a set where (2, 5) and (5, 2) represent the same pair. Keep self-pairs.

- [ ] **Q055** Given `[[1, 2], [1, 2], [2, 1]]`, build a set of distinct rows while preserving the order within each row.

## 10 Nested loops and pairs

- [ ] **Q056** Generate every combination of models `["A", "B"]` and temperatures `[0, 0.5, 1]`, with model as the outer loop.

- [ ] **Q057** Use models `["A", "B"]` and temperatures `[0, 0.5, 1]` with temperature as the outer loop. Which two output positions stay unchanged?

- [ ] **Q058** Create all ordered pairs of different positions for `["x", "x", "y"]`. Equal values at different positions are allowed.

- [ ] **Q059** Generate each pair of indexes i < j once for which the two values sum to 6. Use `[1, 5, 3, 3, 5]`.

- [ ] **Q060** List every nonempty contiguous slice of `[2, 4, 6]`, ordered by start index and then by length.

- [ ] **Q061** Build all triples of positions i < j < k for a list of length 5. How many triples begin at index 0?

## 11 Rows, columns and flattening

- [ ] **Q062** Flatten `[[2, 3], [], [4], [5, 6]]` into one list in row order.

- [ ] **Q063** From `[[2, 3], [], [4], [5, 6]]`, keep only the even values while preserving every row, including empty rows.

- [ ] **Q064** Build a triangle of n rows where row 1 is `[1]`, row 2 is `[1, 2]`, and so on. Test n equal to 0.

- [ ] **Q065** Create a 3 by 4 grid of independent zero-filled rows. Set the first cell to 9 and check all three rows.

- [ ] **Q066** Transpose `[[1, 2, 3], [4, 5, 6]]` using nested comprehensions without zip.

- [ ] **Q067** Build an n by n identity matrix with 1 on the main diagonal and 0 elsewhere.

- [ ] **Q068** Collect the coordinates of all negative entries in a grid whose rows may have different lengths.

- [ ] **Q069** Reverse the order of columns in every row without reversing the order of the rows. Preserve empty rows.

## 12 Predict the output

- [ ] **Q070** Predict both lines. How many items are in each result?

  ```python
  a = [0, 1, "", "0", None, False]
  print([x for x in a if x])
  print([x for x in a if x is not None])
  ```

- [ ] **Q071** Predict the result or exception. Which inputs reach the expression at the front?

  ```python
  print([12 // n for n in [0, 3, -2, 0] if n])
  ```

- [ ] **Q072** Predict the exact order of the pairs.

  ```python
  print([(i, j) for i in range(3) for j in range(i, -1, -1)])
  ```

- [ ] **Q073** Predict the list and count the number of times the inner loop body runs.

  ```python
  print([x + y for x in [1, 2, 3] if x != 2 for y in [0, 10]])
  ```

- [ ] **Q074** Predict both outputs. Which rows survive in each case?

  ```python
  grid = [[], [0, 1], [2, 3]]
  print([[n for n in row if n] for row in grid])
  print([row for row in grid if row])
  ```

- [ ] **Q075** Predict the dictionary, including the order of its keys.

  ```python
  words = ["apple", "banana", "ant", "blue", "avocado"]
  print({w[0]: len(w) for w in words})
  ```

- [ ] **Q076** Predict the integer. How many distinct elements remain?

  ```python
  print(len({x for x in [1, True, 1.0, 0, False, "1"]}))
  ```

- [ ] **Q077** Predict all printed lines in order.

  ```python
  result = [print(x) for x in range(4) if x % 2]
  print(result)
  ```

- [ ] **Q078** Predict the list. Which numbers appear more than once?

  ```python
  print([x * y for x in range(1, 4) for y in range(1, 4) if x != y])
  ```

## 13 Scope and generators

- [ ] **Q079** Predict both lines in a fresh Python 3 script.

  ```python
  n = 40
  values = [n + 1 for n in range(3)]
  print(values)
  print(n)
  ```

- [ ] **Q080** Predict what prints before any exception. Run as a fresh script.

  ```python
  values = [item for item in "abc"]
  print(values)
  print(item)
  ```

- [ ] **Q081** Predict both lines. Which value supplies the argument to range?

  ```python
  x = 4
  print([x for x in range(x)])
  print(x)
  ```

- [ ] **Q082** Predict all three lines.

  ```python
  data = (x * x for x in range(4))
  print(next(data))
  print(list(data))
  print(list(data))
  ```

- [ ] **Q083** Predict both results after factor changes.

  ```python
  factor = 2
  a = [x * factor for x in [1, 2]]
  b = (x * factor for x in [1, 2])
  factor = 5
  print(a)
  print(list(b))
  ```

- [ ] **Q084** Predict the two printed lists. Which items remain after the first comprehension finishes?

  ```python
  items = iter([1, 2, 3, 4])
  print([n for n in items if n < 3])
  print([n for n in items if n >= 3])
  ```

- [ ] **Q085** Predict both lines, including the quotation marks in the second line.

  ```python
  text = "before"
  result = [text for p in [" Hi ", "  "] if (text := p.strip())]
  print(result)
  print(repr(text))
  ```

## 14 Find and repair the bug

- [ ] **Q086** Keep one result per number. Replace negatives with zero. Identify the error and rewrite the expression.

  ```python
  nums = [-2, 3, 0]
  result = [n for n in nums if n >= 0 else 0]
  print(result)
  ```

- [ ] **Q087** Flatten the grid. Test your repair in a fresh script and again after assigning row = [9].

  ```python
  grid = [[1, 2], [3]]
  print([x for x in row for row in grid])
  ```

- [ ] **Q088** Return the first letter of each nonempty word. Fix the exception.

  ```python
  words = ["cat", "", "dog"]
  print([w[0] for w in words if w[0]])
  ```

- [ ] **Q089** Produce a list of (index, value) tuples. Repair the syntax.

  ```python
  values = ["a", "b"]
  print([i, x for i, x in enumerate(values)])
  ```

- [ ] **Q090** Build a lookup from each word to its length. Fix the result type.

  ```python
  words = ["air", "sky", "sea"]
  print({(w, len(w)) for w in words})
  ```

- [ ] **Q091** Keep only positive readings. Find a second input on which the original code fails.

  ```python
  values = [-2, 0, 1, 4]
  print([x for x in values if x > 0 or x < 0])
  ```

- [ ] **Q092** Convert every price to twice its original value, keeping the product names as keys.

  ```python
  prices = {"tea": 10, "milk": 20}
  print({k: v * 2 for k, v in prices})
  ```

- [ ] **Q093** Return a tuple of doubled values. Verify the corrected type.

  ```python
  nums = [1, 2, 3]
  result = (n * 2 for n in nums)
  print(type(result).__name__)
  ```

- [ ] **Q094** Keep all even values, including zero. Identify which valid input disappears.

  ```python
  nums = [0, 1, 2, 3, 4]
  print([x for x in nums if x and x % 2 == 0])
  ```

- [ ] **Q095** Make the result a set of distinct coordinate pairs. Preserve the order of the two coordinates within each pair.

  ```python
  points = [(1, 2), (1, 2), (2, 1)]
  print({[x, y] for x, y in points})
  ```

- [ ] **Q096** Keep a separate list of names under each city instead of losing earlier names. Decide whether a loop would be clearer.

  ```python
  people = [("Ana", "Chennai"), ("Raj", "Chennai"), ("Bo", "Pune")]
  print({city: name for name, city in people})
  ```

## 15 Complete the missing code

- [ ] **Q097** Fill the blank to produce `[1, 8, 27, 64]` using the cube of each number.

  ```python
  print([____ for n in range(1, 5)])
  ```

- [ ] **Q098** Fill both blanks to produce `["OK", "missing", "NO"]` while preserving positions.

  ```python
  labels = ["ok", None, "no"]
  print([____ if ____ else "missing" for x in labels])
  ```

- [ ] **Q099** Fill the blank to produce `[1, 3]`, the positions of values below 50.

  ```python
  marks = [55, 20, 80, 0]
  print([i for i, mark in ____ if mark < 50])
  ```

- [ ] **Q100** Fill the blank to produce `{"a": 3, "b": 7}`. Reject unequal input lengths. Use Python 3.10 or later.

  ```python
  keys = ["a", "b"]
  values = [3, 7]
  print({k: v for k, v in ____})
  ```

- [ ] **Q101** Fill the blank to produce `[3, 6, 9]` from every third item.

  ```python
  nums = list(range(1, 11))
  print([x for i, x in enumerate(nums, start=1) if ____])
  ```

- [ ] **Q102** Fill both blanks to produce `[[1], [], [3, 5]]` by keeping odd values in each row.

  ```python
  grid = [[1, 2], [], [3, 4, 5]]
  print([[x for x in ____ if ____] for row in grid])
  ```

- [ ] **Q103** Fill the blank to return the main diagonal `[2, 5, 8]` for this square grid.

  ```python
  grid = [[2, 1, 0], [3, 5, 4], [6, 7, 8]]
  print([____ for i in range(len(grid))])
  ```

- [ ] **Q104** Fill the blank to produce `["a", "b", "c"]` from distinct lowercase tags in alphabetical order.

  ```python
  tags = ["B", "a", "C", "b"]
  print(sorted({____ for tag in tags}))
  ```

## 16 AI and data processing

- [ ] **Q105** Given `[{"id": "a", "score": 0.8}, {"id": "b"}, {"id": "c", "score": None}]`, return IDs whose score is present, numeric and at least 0.8. Scores are numbers, None or absent.

- [ ] **Q106** For records containing unique request IDs and token counts, build a cost dictionary using a sample rate of $0.002 per 1,000 tokens. Round each cost to six decimal places.

- [ ] **Q107** From a list of text chunks, return (original index, trimmed text) pairs for nonblank chunks. Skip None and whitespace-only strings.

- [ ] **Q108** Given a list of documents with optional lists of tags, return all distinct lowercase tags across documents. Ignore empty tags after trimming. A missing tag list counts as empty.

- [ ] **Q109** For each query’s ranked list of document IDs, retain only the first k results. Preserve empty query results. Test k equal to zero.

- [ ] **Q110** Given MCQ records with an options list, collect the indexes of invalid records. A valid record must contain exactly four options, each a nonblank string. Include records with no options field.

## 17 Mixed interview challenges

- [ ] **Q111** Given a list of words, group them by length. Keep the words in their original order within each group. Compare the number of input visits for your comprehension and a single ordinary loop.

- [ ] **Q112** For a list of integers, build a list of all neighbouring pairs whose values have opposite signs. A pair containing zero does not qualify.

- [ ] **Q113** Given a rectangular grid, return one list per column containing only nonzero entries. Keep columns that become empty. Assume at least one row and column.

- [ ] **Q114** Given two lists, return the values in the first list that never appear in the second. Keep repeated survivors and their original order. Assume all values are integers.

- [ ] **Q115** Given a string, build every length-k substring together with its starting position. Include overlapping matches. Assume k is positive and return an empty list if k exceeds the string length.

- [ ] **Q116** A stream of readings ends at the first None. Collect only positive readings before that point without consuming later entries. Decide whether an ordinary loop or a filtered comprehension is appropriate and implement your choice.
