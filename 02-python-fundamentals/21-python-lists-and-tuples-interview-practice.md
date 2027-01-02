# Python lists and tuples · Interview practice

## 1 · Building lists and tuples

- [ ] **Q001 · Predict**   
  Give the contents and length of each result. Which expressions keep the word intact?

  ```python
  s = "AI"
  print([s], list(s), (s,), tuple(s))
  ```

- [ ] **Q002 · Write**   
  Construct an empty list, an empty tuple, a list containing one empty tuple and a tuple containing one empty list. For each, print its type and length.

- [ ] **Q003 · Fix**   
  The caller expects one record containing two fields. Change the expression so `rows[0]` is the tuple `("A", 80)` and the outer object is a list.

  ```python
  record = ("A", 80)
  rows = list(record)
  print(rows[0])
  ```

- [ ] **Q004 · Predict**   
  Which parentheses group an expression? Identify the type and length of each result where a length exists.

  ```python
  a = (7)
  b = 7,
  c = (7,),
  d = [(7), (7,)]
  print(a, b, c, d)
  ```

- [ ] **Q005 · Write**   
  Build `[12, 9, 6, 3, 0]` using `range`. Produce a tuple containing the same values without converting the list.

- [ ] **Q006 · Trace**   
  Which conversion consumes the input? Show how to produce both containers from one pass over the source.

  ```python
  source = iter([4, 5, 6])
  a = list(source)
  b = tuple(source)
  print(a, b)
  ```

- [ ] **Q007 · Fix**   
  Create a list of four zeros. Then create a list containing only the number four. Explain the original failure.

  ```python
  n = 4
  print(list(n))
  ```

- [ ] **Q008 · Predict**   
  Compare repetition, concatenation and nesting. Evaluate the failing operation separately.

  ```python
  print([1, 2] * -1, (3,) * 0)
  print([1, 2] + [3], [1, 2] + [[3]])
  print([1, 2] + (3,))
  ```

- [ ] **Q009 · Fill**   
  Use unpacking inside one list literal to insert every item from `extra` between the two markers. Do not modify `extra`.

  ```python
  extra = (2, 3)
  result = [1, ____, 4]
  print(result)
  ```

- [ ] **Q010 · Explain**   
  Choose a structure for a GPS coordinate pair, a changing queue of coordinates and one route saved for comparison later. State what remains editable at each level.

## 2 · Reading positions and ranges

- [ ] **Q011 · Predict**   
  List the selected positions and the type of each result.

  ```python
  a = ("a", "b", "c", "d", "e")
  print(a[-1], a[-5], a[1:2], a[5:6])
  ```

- [ ] **Q012 · Write**   
  Return the item at a signed index or the string `"missing"` when out of range. Respect Python negative indices. Test `-3`, `-4` and `3` on `[0, None, 9]` and any index on `[]`.

- [ ] **Q013 · Trace**   
  What is printed before the exception? Explain why the two operations handle the same position differently.

  ```python
  a = [10, 20]
  print(a[2:3])
  print(a[2])
  ```

- [ ] **Q014 · Predict**   
  Which slices are empty and which run backwards?

  ```python
  t = (0, 1, 2, 3, 4, 5)
  print(t[4:1], t[4:1:-1], t[::-2], t[-1:-1:-1])
  ```

- [ ] **Q015 · Write**   
  Return two new lists containing the elements before and after a valid index. Omit the indexed element. For `[4, 4, 7]` and index 1 return `([4], [7])`. Support negative indices.

- [ ] **Q016 · Fix**   
  Show the last `k` readings in chronological order. Zero means no readings. Reject negative `k` and allow `k` larger than the list.

  ```python
  readings, k = [8, 2, 9], 0
  print(readings[-k:])
  ```

- [ ] **Q017 · Write**   
  Return the positions of the middle item or middle pair as a tuple of indices. For lengths 0, 1 and 4 return `()`, `(0,)` and `(1, 2)` respectively.

- [ ] **Q018 · Fill**   
  Use a single slice to take every third value starting at the second-to-last item and moving left. Expect `[8, 5, 2]`.

  ```python
  a = list(range(10))
  print(a[____])
  ```

- [ ] **Q019 · Test**   
  Give an input that distinguishes `a[-3:][::-1]` from `a[::-1][-3:]`. Explain when they select the same original positions.

- [ ] **Q020 · Write**   
  Given sorted, unique, valid nonnegative cut positions, split a list at those boundaries. For `[1, 2, 3]` and `[0, 2, 3]` return `[[], [1, 2], [3], []]`. No cuts should produce one segment.

## 3 · Adding items and growing lists

- [ ] **Q021 · Trace**   
  Track the outer length and the final two items after each update.

  ```python
  a = [0]
  a.append([1, 2])
  a.extend((3, 4))
  a.insert(1, (5, 6))
  print(a)
  ```

- [ ] **Q022 · Fix**   
  Keep `"TNPSC"` as one label. Then add the two separate labels from `("GS", "Tamil")`. Preserve the current list object.

  ```python
  labels = ["Examcel"]
  labels.extend("TNPSC")
  labels.append(("GS", "Tamil"))
  print(labels)
  ```

- [ ] **Q023 · Predict**   
  Where do very negative, very large and negative-one insertion positions put the new items?

  ```python
  a = [1, 2]
  a.insert(-50, "a")
  a.insert(50, "b")
  a.insert(-1, "c")
  print(a)
  ```

- [ ] **Q024 · Fix**   
  The function should return the updated list and keep the original object. What does the caller see before the repair?

  ```python
  def add(xs, x):
      return xs.append(x)
  
  a = [1]
  b = add(a, 2)
  print(a, b, a is b)
  ```

- [ ] **Q025 · Write**   
  Insert a batch immediately before the first `"END"` marker. Append the batch if no marker exists. Preserve batch order, including any markers inside the batch. Test `["x", "END", "y"]` with `["a", "b"]`.

- [ ] **Q026 · Predict**   
  Which statement accepts a tuple on the right? Describe the list immediately before the failing line.

  ```python
  a = [1]
  a += (2, 3)
  print(a)
  a = a + (4,)
  ```

- [ ] **Q027 · Write**   
  Build one list from several batches of strings. Each batch is a list or tuple. Skip empty batches, retain empty strings and keep the order. Do not flatten individual words.

- [ ] **Q028 · Trace**   
  Which values were copied into the destination and which object remains shared?

  ```python
  part = [1, 2]
  a, b = [], []
  a.append(part)
  b.extend(part)
  part.append(3)
  print(a, b)
  ```

- [ ] **Q029 · Test**   
  Compare `a.append(a)` and `a.extend(a)` on separate lists initially containing `1`. Inspect lengths and identity with `is`. Draw the references without trying to flatten the results.

- [ ] **Q030 · Explain**   
  You receive 50,000 items in arrival order and need the newest first only at display time. Compare inserting each at position zero with appending and reversing once. Which work grows as the list grows?

## 4 · Finding, removing and resetting

- [ ] **Q031 · Predict**   
  Which item is removed, which is returned and what remains?

  ```python
  a = [4, 1, 4, 2]
  x = a.remove(4)
  y = a.pop(-2)
  print(x, y, a)
  ```

- [ ] **Q032 · Write**   
  Delete only the last occurrence of a target in place. Return its original index or `-1` if absent. For `[5, 7, 5, 5]` and target 5 return 3.

- [ ] **Q033 · Trace**   
  Evaluate each operation on a fresh `[1, 2]`. Name the exception or return value and final list for `pop(2)`, `remove(2)`, `remove(9)` and `clear()`.

- [ ] **Q034 · Fix**   
  Delete the item at index 1, whatever its value. Explain why the original can pass a test on `[0, 1, 2]`.

  ```python
  a = [1, 8, 1]
  a.remove(1)
  print(a)
  ```

- [ ] **Q035 · Predict**   
  Give the count and both indices. Explain where the search starts and where it stops.

  ```python
  t = (2, 0, 2, 2, 5)
  print(t.count(2), t.index(2, 1), t.index(2, -2, 4))
  ```

- [ ] **Q036 · Write**   
  Return all zero-based positions equal to a target in a list of integers. Give two implementations, one using a single pass and one using bounded `index` calls. Test an absent target.

- [ ] **Q037 · Fill**   
  Remove every second element starting at index 1 with one deletion statement. The other name must see `[0, 2, 4]`.

  ```python
  a = list(range(6))
  alias = a
  del a[____]
  print(alias)
  ```

- [ ] **Q038 · Predict**   
  What can each name still access? Identify the first failing expression.

  ```python
  a = [1, 2]
  b = a
  a.clear()
  a.append(8)
  del a
  print(b)
  print(a)
  ```

- [ ] **Q039 · Write**   
  Discard the first `n` queue entries in place and return them in order. If `n` exceeds the length, return everything. Reject negative counts without changing the queue.

- [ ] **Q040 · Test**   
  Construct a list where `remove(False)` removes an integer while a Boolean remains. Write a test that checks types as well as values.

## 5 · Slice assignment and deletion

- [ ] **Q041 · Trace**   
  Give the list and its length after each assignment. What happens to the original object?

  ```python
  a = [0, 1, 2, 3]
  b = a
  a[1:3] = [8]
  a[2:2] = [5, 6]
  a[1:2] = []
  print(b, a is b)
  ```

- [ ] **Q042 · Predict**   
  Which values land in which positions when the target runs backwards?

  ```python
  a = [0, 1, 2, 3, 4, 5]
  a[5:0:-2] = [7, 8, 9]
  print(a)
  ```

- [ ] **Q043 · Fix**   
  Replace the even-indexed entries with consecutive values starting at 10. Keep the length and every odd-indexed value. Generalise to any length.

  ```python
  a = [0, 1, 2, 3, 4]
  a[::2] = [10, 11]
  print(a)
  ```

- [ ] **Q044 · Write**   
  Using slice assignment, move the last two elements to the front in their original order. Keep the object and leave lists of length two or less unchanged.

- [ ] **Q045 · Predict**   
  Does overlap corrupt either update? Draw the intermediate right-hand values.

  ```python
  a = [1, 2, 3, 4, 5]
  a[1:] = a[:-1]
  print(a)
  a[:-1] = a[1:]
  print(a)
  ```

- [ ] **Q046 · Test**   
  Compare `del a[::2]` with `a[::2] = []` on fresh lists. Find the smallest input where their outcomes differ and report the state after each attempt.

- [ ] **Q047 · Fill**   
  Replace the whole list with its nonnegative entries in one assignment. Preserve its identity and the order of retained values.

  ```python
  a = [-1, 0, 4, -3]
  saved = a
  a[____] = ____
  print(saved, saved is a)
  ```

- [ ] **Q048 · Trace**   
  Why does the first assignment add a value while the second does not change the length?

  ```python
  a = [1, 2, 3]
  a[2:1] = [9]
  print(a)
  a[1:3] = "XY"
  print(a)
  ```

- [ ] **Q049 · Write**   
  Replace a half-open interval `[start, stop)` with a tuple of new values and return the removed list. Reject invalid boundaries before changing anything. Test an empty interval and an empty replacement.

- [ ] **Q050 · Fix**   
  Replace one list item with the whole string `"AI"`, keeping the list length fixed. Show two repairs.

  ```python
  a = ["old", "end"]
  a[:1] = "AI"
  print(a)
  ```

## 6 · Shared references and copies

- [ ] **Q051 · Predict**   
  Which identities are shared initially? What changes after replacing an entire row?

  ```python
  a = [[1], [2]]
  b = a[:]
  print(a is b, a[0] is b[0])
  b[0].append(8)
  b[1] = [9]
  print(a, b)
  ```

- [ ] **Q052 · Write**   
  Create three independent score lists for three subjects. Append a mark only to the middle subject. Write a check that catches shared empty lists before any marks are added.

- [ ] **Q053 · Fix**   
  Each learner needs an independent attendance row. Demonstrate why the edit appears more than once and correct the construction.

  ```python
  rows = [[False] * 3] * 2
  rows[0][1] = True
  print(rows)
  ```

- [ ] **Q054 · Trace**   
  Compare the three snapshots after both edits. Which is adequate for a list of lists of integers?

  ```python
  from copy import deepcopy
  a = [[1], [2]]
  x = list(a)
  y = [r.copy() for r in a]
  z = deepcopy(a)
  a[0].append(3)
  a.append([4])
  print(x, y, z)
  ```

- [ ] **Q055 · Predict**   
  Does deep copying make the two references inside the copy independent of each other? Give all three comparisons.

  ```python
  from copy import deepcopy
  row = [7]
  a = [row, row]
  b = deepcopy(a)
  print(a is b, a[0] is b[0], b[0] is b[1])
  ```

- [ ] **Q056 · Test**   
  Give a three-level nested list for which copying each row separately still leaks an edit to the original. Specify the exact edit and the two values you inspect.

- [ ] **Q057 · Write**   
  Each record is `[name, tags]` with a string name and a list of strings. Copy the records so new tags can be added independently. Use no generic deep-copy helper.

- [ ] **Q058 · Explain**   
  A caller holds another name for a list. Contrast `a = []`, `a.clear()` and `a[:] = []`. Provide one identity check and one content check that expose the difference.

- [ ] **Q059 · Fix**   
  Keep the history of all intermediate states. Expect `[[1], [1, 2], [1, 2, 3]]` for the given loop.

  ```python
  history, current = [], []
  for x in (1, 2, 3):
      current.append(x)
      history.append(current)
  print(history)
  ```

- [ ] **Q060 · Write**   
  A configuration is `(name, [limits])` with integer limits. Produce a snapshot using only immutable built-in containers. Verify that later edits to the original list cannot affect the snapshot.

## 7 · Mutation during iteration

- [ ] **Q061 · Trace**   
  Mark the position visited at each step. Which negative entry survives? Repair the loop without replacing the caller's list.

  ```python
  a = [3, -1, -2, 4, -5]
  for x in a:
      if x < 0:
          a.remove(x)
  print(a)
  ```

- [ ] **Q062 · Predict**   
  What changes when a value is appended before the iterator is exhausted? Compare with iterating over `a[:]`.

  ```python
  a = [1, 2]
  for x in a:
      if x == 1:
          a.append(3)
      print(x)
  ```

- [ ] **Q063 · Test**   
  Without running it, explain why appending one item for every item visited in the same list can run indefinitely. Rewrite this to append the square of each original number exactly once.

- [ ] **Q064 · Fix**   
  Increase each number by one in place. Explain why changing the loop variable alone has no effect on the caller.

  ```python
  a = [3, 7, 9]
  for x in a:
      x += 1
  print(a)
  ```

- [ ] **Q065 · Trace**   
  How does this differ from rebinding a loop variable to a new list? Predict both versions.

  ```python
  a = [[1], [2]]
  for row in a:
      row += [0]
  print(a)
  ```

- [ ] **Q066 · Write**   
  Delete entries at a supplied collection of original nonnegative indices. Ignore duplicate indices. Reject any invalid index before making changes. For `["a","b","c","d"]` and `[1, 3, 1]` retain `["a","c"]`.

- [ ] **Q067 · Fix**   
  Drain a stack from the end and print every item exactly once. Explain the first invalid access.

  ```python
  a = [4, 5, 6]
  for i in range(len(a)):
      print(a.pop(i))
  ```

- [ ] **Q068 · Predict**   
  Which values does the iterator observe after the front entry is deleted?

  ```python
  a = [10, 20, 30, 40]
  it = iter(a)
  print(next(it))
  del a[0]
  print(list(it))
  ```

- [ ] **Q069 · Write**   
  Replace each even integer with two copies of itself, keeping the original list object. For `[2, 2, 3]` produce `[2, 2, 2, 2, 3]`. Newly added copies must not trigger another expansion.

- [ ] **Q070 · Explain**   
  A teammate loops over a shallow copy and removes matching elements from the original by value. Give a case with equal but distinct nested lists where the wrong object is removed. Verify with identity.

## 8 · Tuple construction and immutability

- [ ] **Q071 · Predict**   
  Which expressions produce tuples and which produce lists? Include the type of each nested item.

  ```python
  a = 1, 2
  b = (a,)
  c = [*a, b]
  print(a, b, c, len(b))
  ```

- [ ] **Q072 · Fix**   
  Append a new field to a tuple by building another tuple. Preserve the existing pair and keep the new text as one field.

  ```python
  pair = ("TN", 7)
  record = pair + ("ready")
  print(record)
  ```

- [ ] **Q073 · Write**   
  Replace the second field in a three-field tuple `(id, status, score)` with `"review"`. Return a tuple. Show the original is unchanged.

- [ ] **Q074 · Trace**   
  Which change survives the exception? Explain which object each line tries to modify.

  ```python
  t = ("A", [1])
  t[1].append(2)
  try:
      t[1] = [3]
  except TypeError:
      print(t)
  ```

- [ ] **Q075 · Predict**   
  Compare the two operations on fresh records. Why can the list change even when an exception occurs?

  ```python
  for flag in (False, True):
      t = ("A", [1])
      try:
          if flag:
              t[1] += [2]
          else:
              t[1] = t[1] + [2]
      except TypeError:
          print(t)
  ```

- [ ] **Q076 · Test**   
  Classify `(1, "a")`, `(1, [2])`, `((1, 2), 3)` and `(1, {2})` by whether they can be dictionary keys. Test by insertion. Explain the failing component.

- [ ] **Q077 · Write**   
  Convert an integer coordinate list into a key for a grid. Require exactly two built-in integers, excluding Booleans. Reject `[1]`, `[True, 2]` and `[1, [2]]`. Show a successful lookup.

- [ ] **Q078 · Predict**   
  How many entries remain? Explain the effect of component equality on tuple keys.

  ```python
  d = {(1, "A"): "one", (True, "A"): "two", (1, "a"): "three"}
  print(len(d), d[(1.0, "A")])
  ```

- [ ] **Q079 · Explain**   
  Why can sorting a list of tuples work even when some tuples are unsuitable dictionary keys? Give a concrete example using integer lists inside tuples.

- [ ] **Q080 · Write**   
  Represent a route as a tuple of coordinate tuples. Reverse the route, then exchange the first and second components of each point. For `((1, 2), (3, 4))` return `((4, 3), (2, 1))`.

## 9 · Packing, unpacking and return values

- [ ] **Q081 · Trace**   
  Give the state after each line. Which old values are used on the right?

  ```python
  a, b, c = 1, 2, 3
  a, b, c = b, c, a
  a, b = b, a + b
  print(a, b, c)
  ```

- [ ] **Q082 · Fill**   
  Extract the ID, second coordinate and remaining labels in one assignment. For this record print `7 20 ['hot', 'new']`.

  ```python
  row = (7, (10, 20), "hot", "new")
  ____ = row
  print(uid, y, tags)
  ```

- [ ] **Q083 · Predict**   
  What type does the starred name receive? Try removing the last item from the input, then both items.

  ```python
  first, *inside, last = (8, 9)
  print(first, inside, last, type(inside).__name__)
  ```

- [ ] **Q084 · Fix**   
  Accept a record with at least one field. Preserve the first item separately and keep all remaining fields in a tuple. Handle a one-field record.

  ```python
  row = (12, "a", "b", "c")
  uid, rest = row
  print(uid, rest)
  ```

- [ ] **Q085 · Predict**   
  What is assigned before the nested unpacking fails? Show how to avoid exposing a partially updated outer name.

  ```python
  x, y, z = 0, 0, 0
  try:
      x, (y, z) = 9, (4,)
  except ValueError:
      print(x, y, z)
  ```

- [ ] **Q086 · Write**   
  Return `(minimum, maximum, count)` for an integer list in one pass. For empty input return `(None, None, 0)`. Unpack the result and print only the range when available.

- [ ] **Q087 · Test**   
  Predict whether `a, *b, *c = (1, 2, 3)` fails while parsing or while running. Rewrite to capture the first item, last item and all items between them.

- [ ] **Q088 · Trace**   
  Does the underscore discard values or create an ordinary binding in this assignment? Predict the output in a fresh script.

  ```python
  _, name, _ = (7, "Ravi", 91)
  print(name, _)
  ```

- [ ] **Q089 · Write**   
  A function receives either `(id, mark)` or `(id, mark, comment)`. Return a three-field tuple using `None` for an omitted comment. Preserve an explicitly empty comment. Reject all other lengths. Use unpacking.

- [ ] **Q090 · Fix**   
  The function sometimes returns a single value but callers always unpack two. Define a consistent contract that distinguishes a missing result from a match at index zero.

  ```python
  def locate(xs, target):
      if target in xs:
          return True, xs.index(target)
      return False
  
  found, pos = locate([0, 1], 4)
  ```

## 10 · Membership, equality and ordering

- [ ] **Q091 · Predict**   
  Which checks look at complete outer elements? Include all four answers.

  ```python
  a = [1, [2, 3], (4, 5)]
  print(2 in a, [2, 3] in a, [4, 5] in a, (4, 5) in a)
  ```

- [ ] **Q092 · Predict**   
  Explain which comparisons stop at the first differing item and which reach the end.

  ```python
  print([2, 9] < [3], (1, 2) < (1, 2, 0))
  print([1, 2] == (1, 2))
  print([1, 2] < (1, 3))
  ```

- [ ] **Q093 · Trace**   
  Why can the first comparison finish while the second raises an exception?

  ```python
  print((1, None) < (2, "A"))
  print((1, None) < (1, "A"))
  ```

- [ ] **Q094 · Write**   
  Check whether two lists have the same values in the same positions and with exactly the same built-in types. Distinguish `[1, False]` from `[True, 0]`. Inputs contain only scalars.

- [ ] **Q095 · Test**   
  Give two integer lists with the same length and the same set of values but different frequencies. Write an equality check that ignores order while respecting frequency.

- [ ] **Q096 · Fix**   
  Determine whether `[2, 3]` occurs contiguously in a flat list. Treat an empty pattern as present. Include a test where the values appear only in separate positions.

  ```python
  a = [1, 2, 3, 4]
  print([2, 3] in a)
  ```

- [ ] **Q097 · Write**   
  Track how many leading elements two sequences share. Lists and tuples may be mixed. For `[1, 2]` and `(1, 2, 3)` return 2. Stop at the first difference.

- [ ] **Q098 · Predict**   
  How many matches are found and what types remain after removal?

  ```python
  a = [False, 0, 0.0, "0"]
  print(a.count(0))
  a.remove(0.0)
  print([type(x).__name__ for x in a])
  ```

- [ ] **Q099 · Write**   
  Find the earliest occurrence of the largest value in a nonempty list. Return its index and value. Repeat with a rule that chooses the latest tie. Test `[7, 3, 7]`.

- [ ] **Q100 · Explain**   
  You must check whether a code exists and also recover its first position. Compare a membership test followed by `index` with one search that handles absence. Discuss the trade-off for many repeated queries.

## 11 · Sorting, ties and reversals

- [ ] **Q101 · Predict**   
  Which objects are lists, which are tuples and what does the in-place operation return?

  ```python
  t = (3, 1, 2)
  a = sorted(t)
  result = a.sort(reverse=True)
  print(t, a, result)
  ```

- [ ] **Q102 · Trace**   
  For equal scores, which records change order between these approaches?

  ```python
  rows = [("A", 7), ("B", 9), ("C", 7)]
  key = lambda row: row[1]
  print(sorted(rows, key=key, reverse=True))
  print(sorted(rows, key=key)[::-1])
  ```

- [ ] **Q103 · Write**   
  Sort `(subject, mark, roll)` records by subject ignoring case, then mark descending, then integer roll ascending. Keep original order for full ties. Preserve the input.

- [ ] **Q104 · Fix**   
  Rank by decreasing score and increasing latency. For `("A", 9, 30)` and `("B", 9, 10)`, B must rank first.

  ```python
  rows = [("A", 9, 30), ("B", 9, 10)]
  print(sorted(rows, key=lambda r: (r[1], r[2]), reverse=True))
  ```

- [ ] **Q105 · Write**   
  Sort numbers ascending with every `None` at the end. Keep zeros. Test `[None, 0, -2, None, 4]`. Do not replace missing entries with a guessed numeric limit.

- [ ] **Q106 · Fill**   
  Order coordinates by increasing squared distance from the origin and break ties by smaller x, then smaller y. Supply one key function.

  ```python
  points = [(3, 4), (-1, 0), (0, 1), (0, 0)]
  print(sorted(points, key=____))
  ```

- [ ] **Q107 · Predict**   
  How often does the key function run during one successful sort? Show the sorted order and total calls.

  ```python
  calls = []
  def size(x):
      calls.append(x)
      return len(x)
  
  print(sorted(["bb", "a", "cc", "b"], key=size))
  print(len(calls))
  ```

- [ ] **Q108 · Write**   
  Sort a list of words by length descending, then alphabetically ignoring case. Implement once with a compound key and once with two stable sorts. Verify the same result on mixed-case ties.

- [ ] **Q109 · Trace**   
  What is left for the second consumer? Rework the code so both consumers get reversed values without changing the original list.

  ```python
  a = [1, 2, 3]
  back = reversed(a)
  print(next(back), list(back))
  print(tuple(back), a)
  ```

- [ ] **Q110 · Test**   
  Construct three records where default tuple ordering gives the wrong winner for a highest-score contest. Demonstrate a tie policy that keeps the earliest submission without sorting the entire list.

## 12 · Pairing data and working with iterators

- [ ] **Q111 · Predict**   
  What is silently excluded? What does the second conversion receive?

  ```python
  pairs = zip(["A", "B", "C"], [10, 20])
  print(list(pairs))
  print(list(pairs))
  ```

- [ ] **Q112 · Trace**   
  At what point is a length mismatch detected? Give the output before failure.

  ```python
  pairs = zip([1, 2], ["x"], strict=True)
  print("created")
  print(next(pairs))
  print(next(pairs))
  ```

- [ ] **Q113 · Fix**   
  Reject unequal lengths before appending anything to `saved`. Both inputs are lists. Show the state of `saved` after the original failure.

  ```python
  saved = []
  for pair in zip(["A", "B"], [8], strict=True):
      saved.append(pair)
  ```

- [ ] **Q114 · Write**   
  Pair two lists through the longer length. Use a unique marker for a missing position because `None` is a valid measurement. Test `[None, 8]` and `[3]`. Show which side was absent.

- [ ] **Q115 · Fill**   
  Display one-based rank, label and score without indexing. Require equal lengths.

  ```python
  labels, scores = ["A", "B"], [9, 7]
  for rank, (name, mark) in ____:
      print(rank, name, mark)
  ```

- [ ] **Q116 · Predict**   
  Explain why using the same iterator twice gives a different pairing from using the same list twice.

  ```python
  a = [1, 2, 3, 4]
  it = iter(a)
  print(list(zip(it, it)))
  print(list(zip(a, a)))
  ```

- [ ] **Q117 · Write**   
  Return successive differences from a list of readings. For `[7, 2, 2, 9]` return `[-5, 0, 7]`. Then accept a one-pass iterator without converting it to a list.

- [ ] **Q118 · Test**   
  Prepare tests for pairing IDs and scores where both lists are empty, the IDs run out first, the scores run out first and a valid score is zero. Require a clear failure for either mismatch.

- [ ] **Q119 · Write**   
  Turn `[("A", 8), ("B", 9)]` into `[("A", "B"), (8, 9)]`. Reject rows of inconsistent length. Define the empty input result as `[]`.

- [ ] **Q120 · Explain**   
  A program uses `zip(a, a[1:])` to compare neighbours. What additional object does the slice create? Rewrite using `itertools.pairwise` and describe what changes for a generator.

## 13 · Nested lists, matrices and uneven rows

- [ ] **Q121 · Write**   
  Build a grid of `r` rows and `c` columns where every cell holds an independent empty list. For a 2 by 2 grid, append a tag to one cell and show that the other three remain empty.

- [ ] **Q122 · Fix**   
  Extract the first element of every nonempty row. Keep zero values. Test with two consecutive empty rows.

  ```python
  grid = [[0], [], [], [4, 6]]
  print([row[0] for row in grid])
  ```

- [ ] **Q123 · Write**   
  Report whether all rows have equal length. Treat `[]` and `[[], []]` as rectangular. Return the first index whose row length differs from the length of row zero. For a match return `None`.

- [ ] **Q124 · Predict**   
  Give the exact outputs. Why does one empty row affect every column?

  ```python
  rows = [[1, 2], [3], [4, 5]]
  print(list(zip(*rows)))
  print(list(zip(*rows, [])))
  ```

- [ ] **Q125 · Write**   
  Transpose uneven rows, padding missing entries with `None`. For `[[1, 2], [], [3]]` return `[[1, None, 3], [2, None, None]]`. Do not change the input.

- [ ] **Q126 · Write**   
  Flatten exactly one level. For `[[1, [2]], [], [3]]` return `[1, [2], 3]`. Preserve the identity of deeper nested objects.

- [ ] **Q127 · Write**   
  Return the maximum value and its `(row, column)` position in an uneven grid of integers. For ties prefer the earliest row, then column. Return `None` when there are no cells.

- [ ] **Q128 · Write**   
  Rotate a rectangular matrix clockwise by 90 degrees. For `[[1, 2, 3], [4, 5, 6]]` return `[[4, 1], [5, 2], [6, 3]]`. Reject uneven rows. Return `[]` if there are no cells.

- [ ] **Q129 · Test**   
  A square matrix task sums both diagonals, counting the centre once. Give cases for sizes 0, 1, 2 and 3 that catch double counting. Include negative values. Write the implementation after the tests.

- [ ] **Q130 · Write**   
  Reshape a flat list into `r` rows and `c` columns in reading order. Dimensions are nonnegative. Reject a length mismatch. For `r = 3` and `c = 0` produce three independent empty lists.

## 14 · Functions that accept sequences

- [ ] **Q131 · Fix**   
  Each call without a basket should start fresh. An explicitly supplied empty basket must be updated in place. Show why using `basket or []` fails that last condition.

  ```python
  def add(item, basket=[]):
      basket.append(item)
      return basket
  
  print(add("a"))
  print(add("b"))
  ```

- [ ] **Q132 · Trace**   
  Which names refer to the same list after the call? Give the two contents and the identity result.

  ```python
  def edit(xs):
      xs.append(2)
      xs = xs + [3]
      return xs
  
  a = [1]
  b = edit(a)
  print(a, b, a is b)
  ```

- [ ] **Q133 · Write**   
  Implement `without_missing(xs)` and `remove_missing(xs)`. The first returns a new list. The second changes the supplied list and returns `None`. Keep `0`, `False` and empty strings. Test both with an alias.

- [ ] **Q134 · Fix**   
  A helper may receive a tuple or a list. Return a new sorted sequence of the same built-in type without modifying the input.

  ```python
  def ordered(xs):
      xs.sort()
      return xs
  
  print(ordered((3, 1, 2)))
  ```

- [ ] **Q135 · Predict**   
  Explain which values are collected together. Contrast passing the tuple directly with expanding it.

  ```python
  def capture(*items):
      print(len(items), items)
  
  pair = ("a", "b")
  capture(pair)
  capture(*pair)
  capture()
  ```

- [ ] **Q136 · Fill**   
  Call the function using the existing coordinate tuple without indexing or changing its definition.

  ```python
  def distance(x, y):
      return abs(x) + abs(y)
  
  point = (-3, 4)
  print(distance(____))
  ```

- [ ] **Q137 · Write**   
  Implement `swap_at(xs, i, j)` in place with signed indices. Validate both before changing anything. Return `None`. Test a single element, two indices referring to the same position and an invalid second index.

- [ ] **Q138 · Test**   
  A helper promises a fresh outer list even when the input is already sorted. Design tests that catch returning the original object, mutating the original and discarding duplicates. Use only integers.

- [ ] **Q139 · Write**   
  A batch update contains `(index, value)` pairs with nonnegative indices. Apply all updates to the caller's list only if every index is valid. Later writes to the same index win. Return a Boolean success flag. Test a late failure.

- [ ] **Q140 · Explain**   
  A function returns two lists inside a tuple. A caller says the result cannot change. Demonstrate a change visible through another reference and redesign the result for a read-only snapshot of integer data.

## 15 · Stacks, queues and cost of operations

- [ ] **Q141 · Trace**   
  Treat the right end as the top of a stack. Record each returned value and the remaining stack.

  ```python
  a = ["start"]
  a.extend(["edit", "save"])
  print(a.pop())
  a.append("undo")
  print(a.pop(), a[-1], a)
  ```

- [ ] **Q142 · Write**   
  Model browser history with back and forward lists and one current page. Visiting a new page clears forward history. An impossible move changes nothing. Trace `A → B → C → back → D → forward` starting on A.

- [ ] **Q143 · Fix**   
  Process jobs in arrival order. Give one repair using a list and another using `collections.deque`. Compare the work required to remove the next job.

  ```python
  jobs = ["first", "second", "third"]
  while jobs:
      print(jobs.pop())
  ```

- [ ] **Q144 · Write**   
  Keep only the latest `k` readings after each arrival. For `k = 3` and `[4, 8, 7, 2]` return `[8, 7, 2]`. Support `k = 0` and reject negative capacities. Limit storage to the retained readings.

- [ ] **Q145 · Test**   
  Build a queue from two lists using only end pushes and pops for moving items. Test adding A and B, removing A, adding C and removing twice. Explain when to transfer between lists.

- [ ] **Q146 · Explain**   
  Contrast repeatedly doing `out = out + [x]` with `out.append(x)` for `n` items. Count how many old entries are copied by the concatenation approach for `n = 4` and derive the general sum.

- [ ] **Q147 · Write**   
  Validate a sequence of `("open", id)` and `("close", id)` events. The most recently opened ID must close first. Return the first invalid index, the length if any opening remains, or `-1` if valid.

- [ ] **Q148 · Predict**   
  What remains after capacity is exceeded at each end? Explain which entry is discarded.

  ```python
  from collections import deque
  q = deque([1, 2], maxlen=3)
  q.extend([3, 4])
  q.appendleft(9)
  print(list(q))
  ```

- [ ] **Q149 · Explain**   
  Compare a list, a tuple and a deque for repeated random indexing, removing from the front and representing a fixed two-field record. Choose a structure for each use and justify the choice.

- [ ] **Q150 · Write**   
  Evaluate a list of integer operands and operators in postfix order. Each operator consumes the last two numbers, with the older one on the left. Support `+`, `-` and `*`. For `[8, 3, "-", 2, "*"]` return 10. Reject missing operands or extra final values.

## 16 · In-place interview challenges

- [ ] **Q151 · Write**   
  Move every `None` to the end of a list in place. Preserve the relative order of the other values, including zeros. For `[None, 0, 4, None, 2]` produce `[0, 4, 2, None, None]`. Use constant extra space.

- [ ] **Q152 · Write**   
  A sorted integer list may keep at most two copies of each number. Overwrite the front in place and return the kept length. For `[1, 1, 1, 2, 3, 3, 3]` return 5 with prefix `[1, 1, 2, 3, 3]`. The suffix is ignored.

- [ ] **Q153 · Write**   
  Rotate a list left by a signed distance without slicing or allocating another list. For `[1, 2, 3, 4]` and `-1` produce `[4, 1, 2, 3]`. Handle zero length and very large distances.

- [ ] **Q154 · Fix**   
  Reverse a list in place using pairwise swaps. Why does the original finish with the starting order? Test even and odd lengths.

  ```python
  a = [2, 4, 6, 8]
  for i in range(len(a)):
      a[i], a[-1-i] = a[-1-i], a[i]
  print(a)
  ```

- [ ] **Q155 · Write**   
  A sorted list has `m` valid integers followed by exactly `n` empty slots. Merge a second sorted list of `n` integers into it without extra lists. For `[1, 4, None, None]` and `[2, 4]` produce `[1, 2, 4, 4]`.

- [ ] **Q156 · Write**   
  Partition a list containing only 0, 1 and 2 into ascending order without sorting or counting frequencies. Use a single scan with constant extra space. State which region remains unclassified after each swap.

- [ ] **Q157 · Test**   
  For a function that removes every target in place, give an input that exposes each defect. It skips adjacent targets, reorders survivors, returns a new list or drops a final non-target value. Check the original object as well as its alias.

- [ ] **Q158 · Write**   
  Given a sorted list of integers, return a new sorted list of squares in linear time without sorting the result. For `[-5, -1, 0, 3]` return `[0, 1, 9, 25]`. Explain why both ends matter.

- [ ] **Q159 · Write**   
  Return a list where each position contains the product of all other entries. Use no division and constant additional space beyond the result. Test `[2, 0, 4]`, two zeros and a single value, whose result is `[1]`.

- [ ] **Q160 · Explain**   
  An interviewer asks for an in-place operation with constant extra space. Evaluate `a[:] = sorted(a)` and `a.reverse()` separately against both requirements. State how you would test identity and what that test cannot prove.

## 17 · Working with pairs and intervals

- [ ] **Q161 · Write**   
  Find two distinct positions whose integers sum to a target. Prefer the earliest second index, then the earliest first. Return `None` on failure. For `[3, 3, 3]` and target 6 return `(0, 1)`. Aim for one pass.

- [ ] **Q162 · Write**   
  Given two sorted lists, return their common values with repeated occurrences limited by the smaller count. Use two moving positions. For `[1, 1, 2, 4]` and `[1, 2, 2]` return `[1, 2]`.

- [ ] **Q163 · Write**   
  Group consecutive equal readings into `(value, count)` pairs. For `[2, 2, 7, 2]` return `[(2, 2), (7, 1), (2, 1)]`. Accept empty input.

- [ ] **Q164 · Write**   
  Merge overlapping closed intervals. A shared endpoint counts as overlap. For `[(5, 7), (1, 3), (3, 6), (9, 9)]` return `[(1, 7), (9, 9)]`. Reject reversed endpoints. Preserve the input.

- [ ] **Q165 · Test**   
  Change the interval rule to half-open bookings where the end is excluded. Give examples where touching, nested and identical bookings must be distinguished. Reject bookings of zero duration. Write a conflict detector for the full list.

- [ ] **Q166 · Write**   
  Find the earliest free period of at least `k` minutes within `[0, 60)`. Bookings are valid half-open pairs inside the hour and may overlap. For `[(20, 40), (0, 10)]` and `k = 10` return `(10, 20)`. Return exactly `k` minutes or `None`. Require positive `k`.

- [ ] **Q167 · Write**   
  Return the longest strictly increasing contiguous run as `(start, stop)` with stop excluded. Prefer the earliest tie. For `[1, 2, 2, 5, 7, 0]` return `(2, 5)`. Empty input gives `None`.

- [ ] **Q168 · Write**   
  For integer readings and a positive width `k`, return the start and sum of the highest-sum block of exactly `k` items. Keep the earliest tie. For `[-8, -2, -3]` and `k = 2` return `(1, -5)`. Return `None` if too short. Avoid repeated summation.

- [ ] **Q169 · Write**   
  Build cumulative totals once for many range-sum requests. Each pair `(start, stop)` uses a valid half-open range. For `[2, -1, 5]` and `[(0, 3), (1, 1), (1, 3)]` return `[6, 0, 4]`. Each query should take constant time.

- [ ] **Q170 · Write**   
  Find the smallest absolute difference between any two readings. Return the two values in ascending order. Break ties by the smaller first value. For `[8, 2, 5, 11]` return `(2, 5)`. Return `None` for fewer than two readings.

## 18 · AI engineering and data preparation

- [ ] **Q171 · Write**   
  Batch a list of document IDs into lists of at most `k` IDs. Require `k > 0`. Keep the final short batch and return no batches for empty input. For `[7, 7, 9, 2, 3]` and `k = 2` return `[[7, 7], [9, 2], [3]]`.

- [ ] **Q172 · Write**   
  Pack documents in order within a token budget. Each pair contains an ID and a positive integer cost. Start a new batch only when adding the next document would exceed the budget. For costs `[4, 2, 5, 1]` and budget 6 keep the first two together and the last two together. Reject an oversized document.

- [ ] **Q173 · Write**   
  Create fixed-width token rows and matching masks. Truncate on the right, then pad on the right with zero. Mark real tokens with 1 even when their ID is zero. At width 3, `[0, 7]` becomes `[0, 7, 0]` with mask `[1, 1, 0]`. Handle empty rows and width zero.

- [ ] **Q174 · Fix**   
  The pipeline must return an empty token list for a blank document so the output stays aligned with the IDs. Give the correct result, fix the code and add a check that detects future length mismatches.

  ```python
  ids = [7, 8, 9]
  docs = ["red blue", " ", "green"]
  tokens = [d.split() for d in docs if d.strip()]
  print(list(zip(ids, tokens)))
  ```

- [ ] **Q175 · Write**   
  Compute the dot product of two equally long numeric tuples. Reject mismatched lengths. Return zero for empty vectors. For `(1, -2, 3)` and `(4, 5, 6)` return 12.

- [ ] **Q176 · Write**   
  Average vectors component by component. Require at least one nonempty vector and equal dimensions. For `[(1, 4), (3, 8)]` return `(2.0, 6.0)`. Reject inconsistent input before returning any values.

- [ ] **Q177 · Write**   
  Rank `(document_id, score)` pairs. Keep each ID's highest score, then order by decreasing score. Break ties by the ID's first appearance anywhere in the input. For `[("B", 1), ("A", 4), ("B", 4)]` rank B before A. Return at most `k` pairs for nonnegative `k`.

- [ ] **Q178 · Test**   
  A retrieval result is `[(id, score, text), ...]`. Design tests that detect sorting scores separately from texts, dropping equal scores and modifying the input. Include two different texts sharing a score.

- [ ] **Q179 · Write**   
  Keep a system message followed by the newest whole user–assistant pairs that fit a message limit. The first message is always the system message and all later messages form complete pairs. For a limit of four and three pairs, retain the system message and the most recent pair. Require a limit of at least one.

- [ ] **Q180 · Write**   
  A model returns one label per input but results arrive as `(original_index, label)` tuples out of order. Restore input order for `n` inputs. Reject duplicates, missing indices and positions outside `0..n-1`. A label may be `None`. For `n = 0` accept only empty results.

## 19 · Examcel and classroom assignments

- [ ] **Q181 · Write**   
  Convert a student record `[name, roll, marks]` into `(name, roll, tuple_of_marks)`. Keep a roll such as `"007"` unchanged. Demonstrate that appending another mark to the source cannot change the saved record.

- [ ] **Q182 · Write**   
  Given `(roll, name, marks)` records, return the rolls of all students tied for the highest average, in input order. Marks are integer lists of equal length except that missing results use `[]`. Ignore missing results. Return `[]` if no candidate has marks.

- [ ] **Q183 · Write**   
  Read a list of `(question_id, chosen_option)` pairs. A later choice replaces an earlier choice for the same ID. Keep questions in first-seen order. `None` means the student cleared the answer. For `[(2, "A"), (1, "C"), (2, None)]` return `[(2, None), (1, "C")]`.

- [ ] **Q184 · Write**   
  Grade two equal-length lists of correct options and submitted options. Award 3 for a match, subtract 1 for a wrong answer and award zero for `None`. Return `(score, wrong_positions, skipped_positions)` using one-based positions. For `["A","B","C"]` and `["A",None,"B"]` return `(2, [3], [2])`.

- [ ] **Q185 · Write**   
  A question has four options and a zero-based correct index. Reorder using a list of old positions in new order. For `["A","B","C","D"]`, answer 1 and order `[2,0,3,1]` return `(["C","A","D","B"], 3)`. Reject repeated or missing positions. Support duplicate option text.

- [ ] **Q186 · Test**   
  For the option reordering task, generate all 24 possible orders for four choices. For every correct index, verify that applying the inverse order restores the original choices and index. Include identical option text and explain why checking only the restored text can miss an error.

- [ ] **Q187 · Write**   
  Build a revision queue from wrong IDs, skipped IDs and bookmarked IDs, in that priority order. Keep only the first occurrence across all three lists. For `[3,1]`, `[1,7]` and `[7,4,3]` return `[3,1,7,4]`.

- [ ] **Q188 · Write**   
  Group `(subject, question_id)` records into a list of `(subject, list_of_ids)` pairs. Preserve subject order by first appearance and keep duplicates. Verify that editing one subject's list cannot change another.

- [ ] **Q189 · Write**   
  Make a leaderboard of `(roll, score)` pairs using competition ranks. Equal scores share a rank and the next rank skips the tied positions. Scores `[80,90,90,70]` give ranks `[1,1,3,4]` after sorting. Retain original order within ties. Return `(rank, roll, score)` records.

- [ ] **Q190 · Write**   
  A mock test takes questions in rounds from a list of subject queues. Take one from each nonempty queue per round until all are empty. For `[[1,2,3],[],[4,5],[6]]` return `[1,4,6,2,5,3]`. Preserve the source queues and avoid repeatedly deleting from the front.

## 20 · Mixed live-coding rounds

- [ ] **Q191 · Write**   
  **Page results.** Given a list, a one-based page number and a positive page size, return `(items, has_next)`. For five items and size two, page three has one item and no next page. Return `([], False)` beyond the last page. Reject nonpositive page numbers and sizes. Test an exact multiple.

- [ ] **Q192 · Write**   
  **Restore changes.** Given equal-length old and new lists of integers, return only changed entries as `(index, old, new)` tuples. Implement a second operation that reverses those changes on a copy of the new list. Reject a rollback if any recorded new value no longer matches.

- [ ] **Q193 · Write**   
  **Rebuild a seating chart.** Number a hall with `r` rows of `c` seats from 1 in reading order. Given a list of valid occupied seat numbers, return a Boolean grid with independent rows. Duplicates are harmless. For two rows, three columns and `[1, 6]` only opposite corners are occupied.

- [ ] **Q194 · Fix**   
  **Repeated winners.** Return the original indices of the two largest scores in descending score order, earliest index first for ties. Require at least two entries. Do not modify the scores. Diagnose both repeated indices and lost original positions.

  ```python
  scores = [7, 10, 10, 8]
  scores.sort(reverse=True)
  print([scores.index(x) for x in scores[:2]])
  ```

- [ ] **Q195 · Write**   
  **Record audit.** Accept only tuples containing exactly two fields, a nonempty string ID and an integer score from 0 to 100 excluding Booleans. Return accepted tuples and rejected zero-based positions in input order. Test `[("A", 0), ["B", 4], ("C", True), ("D",)]`.

- [ ] **Q196 · Write**   
  **Merge event streams.** Merge two already sorted lists of `(timestamp, message)` pairs in linear time. At equal timestamps keep events from the first stream ahead of those from the second. Preserve order within each stream. Do not compare messages.

- [ ] **Q197 · Write**   
  **Group reservations.** In a list where `True` means occupied, find the earliest block of `k` consecutive vacant seats for positive `k`. Reserve the entire block in place and return its start. Return `-1` without edits if it cannot fit. Test a block ending at the final seat.

- [ ] **Q198 · Write**   
  **Undo the last batch.** A list is extended by a batch, which can be empty. Return an undo record containing the previous length and an immutable snapshot of the added integers. Undo only when both the expected current length and appended values still match. Preserve the caller's list object. Test an empty batch and a changed final item.

- [ ] **Q199 · Test**   
  **Round trip through JSON.** A leaderboard is a list of `(roll, score)` tuples with string rolls and integer scores. Use `json.dumps` and `json.loads` to reproduce a type change. Restore the original structure and reject malformed rows. Include a leading-zero roll and an empty leaderboard.

- [ ] **Q200 · Write**   
  **Reconcile two submissions.** Each submission is a list of unique `(question_id, option)` pairs in any order. A present ID with `None` is different from an absent ID. Return three lists of IDs for added, removed and changed questions. Use new order for added and changed IDs and old order for removed IDs. For old `[(1,"A"),(2,None)]` and new `[(2,"B"),(3,None)]` return `([3],[1],[2])`.
