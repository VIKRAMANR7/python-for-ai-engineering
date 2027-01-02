# Python strings · Interview practice

## 1 · Literals, quotes and invisible characters

- [ ] **Q001 · Write**   
  Print exactly `She said, "It's ready."` using two different choices of outer quotes. Show which characters need escaping in each.

- [ ] **Q002 · Predict**   
  Give the length and visible output of each string. Which one contains an actual newline?

  ```python
  a = "A\nB"
  b = "A\\nB"
  print(len(a), len(b))
  print(a)
  print(b)
  ```

- [ ] **Q003 · Fix**   
  The display should show the literal path `C:\new\test`. Repair it in two different ways and check the result with `repr`.

  ```python
  path = "C:\new\test"
  print(path)
  ```

- [ ] **Q004 · Trace**   
  Mark every space and line break, including those at the edges. How would you remove only the first newline?

  ```python
  s = """
    red
      blue
  """
  print(repr(s), len(s))
  ```

- [ ] **Q005 · Predict**   
  How many entries are in the list? Repair the source to keep all three labels separate.

  ```python
  labels = ["train", "test" "validation"]
  print(len(labels), labels)
  ```

- [ ] **Q006 · Write**   
  Create a string consisting of a single backslash followed by a double quote. Verify that its length is two and print both the value and its representation.

- [ ] **Q007 · Explain**   
  Why can a Python prompt display quotes around a value while `print` omits them? Demonstrate with a string containing both a tab and an apostrophe.

- [ ] **Q008 · Fix**   
  The program must display `3 attempts`. Repair it once with conversion and once with interpolation.

  ```python
  attempts = 3
  print(attempts + " attempts")
  ```

- [ ] **Q009 · Predict**   
  Which characters survive the line continuation? Compare this with a real newline in the result.

  ```python
  s = "one\
  two"
  print(repr(s), len(s))
  ```

- [ ] **Q010 · Test**   
  Construct three different inputs that look blank in a simple form. Require one empty string, one whitespace-only string and one invisible non-whitespace character such as `"\u200b"`. Show how you distinguish them.

## 2 · Names, methods and immutability

- [ ] **Q011 · Trace**   
  Write both values after every line that changes a name. Which call has no lasting effect?

  ```python
  s = "  AI  "
  original = s
  s.strip()
  s = s.lower()
  print(repr(original), repr(s))
  ```

- [ ] **Q012 · Fix**   
  Correct the first letter without changing the remaining text. Handle an empty string by leaving it empty.

  ```python
  word = "cot"
  word[0] = "h"
  print(word)
  ```

- [ ] **Q013 · Predict**   
  Does the second name see the appended character? What if the first name is later rebound to an integer?

  ```python
  a = "py"
  b = a
  a += "3"
  print(a, b, a == b)
  ```

- [ ] **Q014 · Fix**   
  Repair both mistakes. Explain why the first line of output can succeed while the second fails after a partial repair.

  ```python
  word = "agent"
  print(word.upper)
  print(word.len())
  ```

- [ ] **Q015 · Write**   
  Given a string and a valid nonnegative index, replace exactly that character with `"*"`. For `"level"` at index 2 produce `"le*el"`. Preserve the original for comparison.

- [ ] **Q016 · Explain**   
  Two strings are read from different files. Which test expresses equal contents? Explain why testing object identity can appear to work with literals.

- [ ] **Q017 · Predict**   
  Give the value and type after each step. At what point would calling `lower()` on the entire result fail?

  ```python
  text = "  A B  "
  a = text.strip()
  b = a.split()
  c = "-".join(b)
  print(a, b, c)
  ```

- [ ] **Q018 · Test**   
  Find an input for which `s.strip().removeprefix("#")` and `s.removeprefix("#").strip()` differ. Decide which order suits tags with spaces before the marker.

- [ ] **Q019 · Write**   
  Insert `"AI "` before the word `"lab"` at a supplied position. For `"my lab"` and position 3 produce `"my AI lab"`. Support insertion at either end and reject positions outside `0..len(s)`.

- [ ] **Q020 · Fix**   
  A helper must return cleaned text while the caller retains the original. Explain both printed results before repairing it.

  ```python
  def clean(s):
      s = s.strip()
  
  raw = "  OK "
  print(clean(raw))
  print(repr(raw))
  ```

## 3 · Indexing and safe boundaries

- [ ] **Q021 · Predict**   
  List the character selected by each expression. Which two refer to the same position?

  ```python
  s = "Python"
  print(s[0], s[-1], s[-6], s[-2])
  ```

- [ ] **Q022 · Trace**   
  Identify the first failing line and give the output before it. Evaluate the remaining expression separately.

  ```python
  s = "cat"
  print(repr(s[3:4]))
  print(s[3])
  print(s[-4:])
  ```

- [ ] **Q023 · Write**   
  Print the first and last characters as a pair. For `"x"` print `("x", "x")` with either quote style. For empty input print `empty`.

- [ ] **Q024 · Write**   
  Extract the middle character for odd lengths and the middle pair for even lengths. Test `""`, `"q"`, `"abcd"` and `"abcde"`.

- [ ] **Q025 · Fill**   
  Replace the blank with a negative index expression that selects the same character as `s[i]` for every valid nonnegative `i`.

  ```python
  s, i = "planet", 2
  print(s[____] == s[i])
  ```

- [ ] **Q026 · Fix**   
  Return the last `n` characters for nonnegative `n`. A request for zero must return empty text. A request larger than the string must return everything.

  ```python
  s, n = "record", 0
  print(repr(s[-n:]))
  ```

- [ ] **Q027 · Write**   
  Remove the outermost two characters, one at each end. For inputs shorter than two characters return `""`. Use one slice and no condition.

- [ ] **Q028 · Test**   
  Give the smallest string for which `s[1]` succeeds but `s[-3]` fails. Explain why slicing the same positions behaves differently.

- [ ] **Q029 · Write**   
  Given a one-based seat number, print its letter from `"ABCDEF"`. Reject `0`, `-1` and `7` without accidentally selecting a seat.

- [ ] **Q030 · Explain**   
  An API reports the end of a match as the last included index. Convert inclusive indices 2 through 4 of `"abcdef"` into a Python slice. Generalise to any valid inclusive range.

## 4 · Slices, strides and reversals

- [ ] **Q031 · Predict**   
  For each slice, write the selected indices first, then the resulting string.

  ```python
  s = "0123456789"
  print(s[1:9:3], s[8:1:-3], s[-8:-1:2])
  ```

- [ ] **Q032 · Predict**   
  Explain why an omitted stopping position can differ from an explicit `-1` when moving backwards.

  ```python
  s = "abcd"
  print(repr(s[::-1]), repr(s[:-1:-1]), repr(s[3:-5:-1]))
  ```

- [ ] **Q033 · Fix**   
  Extract `"fdb"` by changing only the stop or step, whichever works. Explain why the original is empty.

  ```python
  s = "abcdef"
  print(s[5:0:2])
  ```

- [ ] **Q034 · Predict**   
  What exception occurs? Does using an empty source change the result?

  ```python
  s = "notes"
  print(s[::0])
  ```

- [ ] **Q035 · Write**   
  Reverse only the section from index `start` up to but excluding `stop`. For `"abcdef"` and `(1, 5)` produce `"aedcbf"`. Require `0 <= start <= stop <= len(s)`.

- [ ] **Q036 · Write**   
  Rotate a nonempty string left by any signed integer `k`. For `"abcd"` and `-1` produce `"dabc"`. Handle empty text without division by zero.

- [ ] **Q037 · Fill**   
  Use two slices so the result contains characters at even indices followed by characters at odd indices. For `"abcdefg"` expect `"acegbdf"`.

  ```python
  s = "abcdefg"
  print(s[____] + s[____])
  ```

- [ ] **Q038 · Trace**   
  Track the intermediate string and explain which original positions survive.

  ```python
  s = "abcdefghij"
  print(s[1:-1][::-2])
  print(s[::-2][1:-1])
  ```

- [ ] **Q039 · Test**   
  Find a nonempty input where `s[::-1][::2]` differs from `s[::2][::-1]`. Explain which lengths guarantee the same positions.

- [ ] **Q040 · Write**   
  A code was scrambled by placing its even-indexed characters before its odd-indexed characters. Recover `"abcdefg"` from `"acegbdf"`. Handle both even and odd lengths.

## 5 · Walking through text

- [ ] **Q041 · Write**   
  Return zero-based positions of uppercase letters in `"aB-3CD"`. Expect `[1, 4, 5]`. Count punctuation in the positions.

- [ ] **Q042 · Trace**   
  Why do the two lists disagree? Which one preserves positions in the original input?

  ```python
  s = "A1-B"
  print([(i, c) for i, c in enumerate(s, 1) if c.isalpha()])
  print(list(enumerate(filter(str.isalpha, s), 1)))
  ```

- [ ] **Q043 · Write**   
  For every adjacent pair that differs, print the index of the second character. For `"aaabbca"` print `3 5 6`. Empty text has no transitions.

- [ ] **Q044 · Fix**   
  Print every adjacent pair exactly once without an exception. Test a one-character input too.

  ```python
  s = "data"
  for i in range(len(s)):
      print(s[i] + s[i + 1])
  ```

- [ ] **Q045 · Write**   
  Interleave two strings, retaining the unused tail. For `"ABC"` and `"12"` return `"A1B2C"`. Test either input empty.

- [ ] **Q046 · Predict**   
  What does the second join receive? How would you obtain the same reversed text twice?

  ```python
  it = reversed("level!")
  print("".join(it))
  print(repr("".join(it)))
  ```

- [ ] **Q047 · Write**   
  Find the first mismatch between two strings. For a proper prefix return the shorter length. For equal strings return `-1`. Test `"cat"` against `"car"` and `"cats"`.

- [ ] **Q048 · Write**   
  Number only letters starting at 1 and print each alongside its original zero-based position. For `"7a-b"` produce `(1, 1, 'a')` and `(2, 3, 'b')`.

- [ ] **Q049 · Explain**   
  A teammate repeatedly appends one character to a string inside a long loop. Show a second approach using a list and a final join. Explain how you would compare their time and memory on the same input.

- [ ] **Q050 · Write**   
  Return the length of the longest uninterrupted run of whitespace. In `"a \t b  c"` the answer is 3. Treat every character separately, including tabs.

## 6 · Searching and counting

- [ ] **Q051 · Predict**   
  Give every result. Which methods count matches and which return positions?

  ```python
  s = "bananana"
  print(len(s), s.count("ana"), s.find("ana"), s.rfind("ana"))
  ```

- [ ] **Q052 · Trace**   
  Which call stops execution? Run the remaining calls separately and compare the missing-match behaviour.

  ```python
  s = "report"
  print(s.find("x"), s.rfind("x"))
  print(s.index("x"))
  print(s.rindex("x"))
  ```

- [ ] **Q053 · Fix**   
  The program reports a match at the wrong times. Demonstrate with a hit at zero, a later hit and a miss. Repair it without searching twice.

  ```python
  s = "AI lab"
  if s.find("AI"):
      print("found")
  else:
      print("absent")
  ```

- [ ] **Q054 · Predict**   
  Draw the gaps between characters and at the ends. Include the case where the source itself is empty.

  ```python
  s = "abc"
  print(s.count(""), s.find(""), s.rfind(""))
  print("".count(""), "" in "")
  ```

- [ ] **Q055 · Predict**   
  Which answers are relative to the original string? Which are relative to a new string?

  ```python
  s = "id:id:id"
  print(s.find("id", 2, 7), s[2:7].find("id"))
  print(s.rindex("id", 0, 6))
  ```

- [ ] **Q056 · Write**   
  Return the index of the second occurrence of a nonempty substring, allowing overlaps. For `"aaaa"` and `"aa"` return 1. Return `-1` when there is no second match.

- [ ] **Q057 · Write**   
  Find the last slash before the first question mark in a path. If there is no question mark search the whole path. For `"/a/b?q=/c"` return 2. Return `-1` if absent.

- [ ] **Q058 · Test**   
  Construct text that contains `"art"` as a substring at least twice but never as a whitespace-separated word. Show both counts.

- [ ] **Q059 · Fill**   
  Accept a filename ending in `.md` or `.txt` regardless of case using a single `endswith` call.

  ```python
  name = "Notes.MD"
  print(name.____.endswith(____))
  ```

- [ ] **Q060 · Predict**   
  Explain the difference between searching an empty slice and supplying an out-of-range start to the search itself.

  ```python
  s = "abc"
  print(s.find("", 3), s.find("", 4), s[4:].find(""))
  print(s.count("", 3), s.count("", 4))
  ```

## 7 · Trimming, affixes and substitution

- [ ] **Q061 · Predict**   
  Which characters are removed from which end? Show the four exact results.

  ```python
  s = "abacab"
  print(s.strip("ab"), s.lstrip("ab"), s.rstrip("ab"), s.removeprefix("ab"))
  ```

- [ ] **Q062 · Fix**   
  Remove exactly one leading `"test_"`. Preserve everything else, including another copy of the prefix.

  ```python
  name = "test_test_score"
  print(name.lstrip("test_"))
  ```

- [ ] **Q063 · Fix**   
  Remove only a final `.json` extension. Show a filename whose stem loses letters with the original code.

  ```python
  name = "lesson.json"
  print(name.rstrip(".json"))
  ```

- [ ] **Q064 · Write**   
  Remove one matched pair of outer single or double quotes. Keep mismatched quotes and a lone quote unchanged. Preserve spaces inside the pair.

- [ ] **Q065 · Predict**   
  How many substitutions are made? What changes when the search string is empty?

  ```python
  print("aaaaa".replace("aa", "X"))
  print("aba".replace("", "-", 3))
  print("abc".replace("a", "z", 0))
  ```

- [ ] **Q066 · Write**   
  Replace only the last occurrence of a nonempty separator. For `"a/b/c"` produce `"a/b:c"`. Leave text without a slash unchanged.

- [ ] **Q067 · Test**   
  Give an input where deleting all spaces changes meaning while trimming only the edges is safe. Include an internal tab and show what `replace(" ", "")` leaves behind.

- [ ] **Q068 · Fix**   
  Swap lowercase `a` and `b` simultaneously while leaving other characters alone. Explain why the order of these two calls loses information.

  ```python
  s = "abba!"
  print(s.replace("a", "b").replace("b", "a"))
  ```

- [ ] **Q069 · Write**   
  Build a translation table with `str.maketrans`. Convert curly double quotes to straight double quotes, long dashes to hyphens and delete zero-width spaces. Test `"“AI”—go"` and `"a\u200bb"`.

- [ ] **Q070 · Explain**   
  A text cleaner should give the same output when run twice. Test `removeprefix("ID:")` on repeated prefixes and propose a rule that removes all consecutive copies at the start only.

## 8 · Case and comparison

- [ ] **Q071 · Predict**   
  Compare the treatment of the first character, later letters and punctuation.

  ```python
  s = "42 hELLO, O'NEIL"
  print(s.capitalize())
  print(s.title())
  print(s.swapcase())
  ```

- [ ] **Q072 · Fix**   
  Preserve `API` and `don't` while capitalising only the very first character of `"use API, don't retry"`. Handle empty input.

  ```python
  s = "use API, don't retry"
  print(s.capitalize())
  ```

- [ ] **Q073 · Predict**   
  Which comparisons succeed? Compare the lengths of the original and folded German word.

  ```python
  a, b = "Straße", "STRASSE"
  print(a.lower() == b.lower(), a.casefold() == b.casefold())
  print(len(a), len(a.casefold()))
  ```

- [ ] **Q074 · Test**   
  Find a character for which applying `swapcase()` twice changes the original. Try `"ß"`. Explain why a one-to-one character mapping cannot be assumed.

- [ ] **Q075 · Predict**   
  Give the first differing code points for each comparison, or identify a shared prefix.

  ```python
  print("Z" < "a", "10" < "2", "app" < "apple")
  print("same " == "same", "A" < "A0")
  ```

- [ ] **Q076 · Write**   
  Sort `["item10", "item2", "item01", "item1"]` by integer suffix. Preserve input order for equal numeric values. All entries have the prefix `item` followed by ASCII digits.

- [ ] **Q077 · Write**   
  Compare two labels ignoring letter case and edge whitespace. Preserve internal whitespace. Test `"  STRASSE "` against `"Straße"` and `"A B"` against `"AB"`.

- [ ] **Q078 · Predict**   
  Decide which results depend on the presence of at least one cased character.

  ```python
  print("123!".isupper(), "X9!".isupper(), "a-3".islower())
  print("AI Lab".istitle(), "Ai Lab".istitle())
  ```

- [ ] **Q079 · Write**   
  For an ASCII name made of letters, spaces, apostrophes and hyphens, uppercase the first letter after each space or hyphen and lowercase other letters. For `"ANNE-MARIE O'NEIL"` expect `"Anne-Marie O'neil"`. Preserve repeated spaces.

- [ ] **Q080 · Explain**   
  A search interface finds `"X"` in the folded version of `"ßX"`. Why is using the folded index on the original string unsafe? Show both indices and propose a way to retain the original position.

## 9 · Splitting and line boundaries

- [ ] **Q081 · Predict**   
  Give the lists including every empty field. Which operation treats a tab as a delimiter?

  ```python
  s = "  red\tblue  green "
  print(s.split())
  print(s.split(" "))
  print(s.split(None, 1))
  ```

- [ ] **Q082 · Predict**   
  Compare splitting from opposite ends with a limit. Which fields retain delimiters?

  ```python
  s = "a::b::c::"
  print(s.split("::", 1), s.rsplit("::", 1))
  print(s.split("::", 0))
  ```

- [ ] **Q083 · Trace**   
  Explain how a zero split limit changes leading and trailing whitespace in these calls.

  ```python
  s = "   one two   "
  print(s.split(None, 0))
  print(s.rsplit(None, 0))
  ```

- [ ] **Q084 · Predict**   
  Compare empty input with a trailing newline. Include the result of retaining line endings.

  ```python
  for s in ("", "a\n", "a\r\nb\rc\n"):
      print(s.split("\n"), s.splitlines(), s.splitlines(True))
  ```

- [ ] **Q085 · Fix**   
  Convert the word into individual Python characters. Explain why an empty separator is rejected.

  ```python
  print("hello".split(""))
  ```

- [ ] **Q086 · Write**   
  Separate a full name into its first word and the remaining words. Trim outside whitespace. For a single word return an empty remainder. For blank input return two empty strings. Preserve spacing inside the remainder.

- [ ] **Q087 · Write**   
  Separate the final word from everything before it. For `"  Mary  Ann Lee  "` return `("Mary  Ann", "Lee")`. A single word is a surname. Reject blank input.

- [ ] **Q088 · Test**   
  Find inputs where joining after `split()` loses information and joining after `split(",")` preserves it. Include consecutive and trailing delimiters.

- [ ] **Q089 · Write**   
  Count nonblank lines in a pasted paragraph with mixed line endings. In `"A\r\n \nB\rC\n"` count 3. Do not count whitespace-only lines.

- [ ] **Q090 · Explain**   
  Why does splitting `'42,"Chennai, TN",active'` on commas produce too many fields? State the intended fields and use the standard `csv` module to recover them.

## 10 · Partitioning and joining

- [ ] **Q091 · Predict**   
  Show the tuples, including where the original string lands if no delimiter is found.

  ```python
  for s in ("a=b=c", "abc", "=x", "x="):
      print(s.partition("="), s.rpartition("="))
  ```

- [ ] **Q092 · Write**   
  Parse `" key = a=b "` into `("key", "a=b")`. Trim both fields, allow an empty value and reject an empty key or missing equals sign.

- [ ] **Q093 · Fill**   
  Split a qualified name at its last dot. For `"app.api.run"` expect `("app.api", "run")`. A bare name has an empty module.

  ```python
  name = "app.api.run"
  module, _, symbol = name.____(".")
  print(module, symbol)
  ```

- [ ] **Q094 · Fix**   
  Join the four values with one comma between fields. Preserve zero and represent `None` as an empty field. Expect `"7,0,,AI"`.

  ```python
  values = [7, 0, None, "AI"]
  print(",".join(values))
  ```

- [ ] **Q095 · Predict**   
  Which objects are iterated, and in which order? Include empty and single-item inputs.

  ```python
  print("-".join("abc"))
  print("/".join({"b": 1, "a": 2}))
  print(repr(",".join([])), ",".join(["only"]))
  ```

- [ ] **Q096 · Fix**   
  The desired sentence is `"learn Python"`. Identify which object should receive the method call.

  ```python
  words = ["learn", "Python"]
  print(words.join(" "))
  ```

- [ ] **Q097 · Write**   
  From `["  red", "", " ", "blue ", "0"]` produce `"red / blue / 0"`. Trim individual entries and omit only empty results. Return empty text if nothing remains.

- [ ] **Q098 · Write**   
  Reassemble separate text fragments without adding spaces before `. , ! ?`. For `["Hi", ",", "AI", "!"]` produce `"Hi, AI!"`. Other tokens are nonempty words. Handle consecutive punctuation.

- [ ] **Q099 · Test**   
  Compare `partition` and `split` when the separator is absent. Show a case in which unpacking the result of one directly into two names fails. Explain what additional information is needed to distinguish a missing separator from an empty value.

- [ ] **Q100 · Write**   
  Extract text between the first `[` and the next `]`. Allow empty content. Return `None` if either required bracket is missing. For `"]x[a]b[c]"` return `"a"`. Ignore nesting.

## 11 · Validation and character classes

- [ ] **Q101 · Predict**   
  List all five Boolean results for each value. Which methods accept empty input?

  ```python
  for s in ("", " ", "A7", "a_b", "தமிழ்"):
      print(s.isalpha(), s.isalnum(), s.isspace(), s.isascii(), s.isprintable())
  ```

- [ ] **Q102 · Predict**   
  Classify each symbol and check which ones `int` can convert individually.

  ```python
  for s in ("7", "７", "²", "½", "௧"):
      print(s, s.isdecimal(), s.isdigit(), s.isnumeric())
  ```

- [ ] **Q103 · Fix**   
  Accept a nonempty ASCII alphanumeric code that contains at least one letter and one digit. Reject `"123"`, `"ABC"`, `"a_2"` and `"é7"`.

  ```python
  code = "ABC"
  print(code.isalnum())
  ```

- [ ] **Q104 · Write**   
  Validate an Examcel question ID with literal prefix `TN-` followed by exactly six ASCII digits. Accept `TN-000042`. Reject surrounding whitespace, lowercase prefixes and extra hyphens.

- [ ] **Q105 · Test**   
  Find a string that passes `isidentifier()` but is a reserved keyword. Find another valid identifier that shadows a built-in. Use `keyword.iskeyword` to distinguish the cases.

- [ ] **Q106 · Write**   
  Return the first invalid character and its index in a username that allows ASCII letters, digits and underscores. Return `None` for no invalid character. Test `"user_7"`, `"a-b"` and `"தமிழ்"`.

- [ ] **Q107 · Predict**   
  Which strings qualify as printable? Compare ordinary spaces with tabs and nonbreaking spaces.

  ```python
  for s in ("a b", "a\tb", "a\u00a0b", "\n", ""):
      print(repr(s), s.isprintable(), s.isspace())
  ```

- [ ] **Q108 · Write**   
  Validate an optional single leading sign followed by one or more ASCII digits. Reject `"--1"`, `"+"`, `"1.2"` and `" 5"`. Do not call `int`.

- [ ] **Q109 · Fix**   
  The label may contain spaces but must contain at least one letter. Accept Unicode letters and ordinary spaces only. Test `"New Town"`, `"  "` and `"A\tB"`.

  ```python
  label = "New Town"
  print(label.isalpha())
  ```

- [ ] **Q110 · Explain**   
  A name validator accepts only `isalpha()`. Test a hyphenated name, an apostrophe and a Tamil name with a vowel sign. Which policy decisions should you clarify before changing it?

## 12 · Unicode and UTF-8

- [ ] **Q111 · Write**   
  Print each character of `"A₹அ"` with its decimal code point and uppercase hexadecimal form such as `U+0041`. Rebuild the original with `chr`.

- [ ] **Q112 · Predict**   
  How many Python characters and UTF-8 bytes are present? What type does indexing the encoded value return?

  ```python
  s = "A₹"
  b = s.encode("utf-8")
  print(len(s), len(b), b[0], b[:1])
  ```

- [ ] **Q113 · Trace**   
  Which slice ends partway through a character? Give the exception class and identify a safe boundary.

  ```python
  b = "₹5".encode("utf-8")
  print(b[:3].decode("utf-8"))
  print(b[:2].decode("utf-8"))
  ```

- [ ] **Q114 · Fix**   
  Recover the original text instead of a printable representation of its bytes. Test a non-ASCII example.

  ```python
  raw = "வணக்கம்".encode("utf-8")
  print(str(raw))
  ```

- [ ] **Q115 · Predict**   
  Compare equality, length and code points before and after normalisation.

  ```python
  import unicodedata as ud
  a, b = "é", "e\u0301"
  print(a == b, len(a), len(b))
  print(ud.normalize("NFC", b) == a)
  ```

- [ ] **Q116 · Write**   
  Given `"கி"`, print each code point and its Unicode name using `unicodedata.name`. Reverse the string by slicing. Explain why the result may look wrong to a Tamil reader.

- [ ] **Q117 · Test**   
  Compare the lengths of `"👍"`, `"👍🏽"` and `"🇮🇳"`. Explain why a displayed symbol may occupy more than one Python position.

- [ ] **Q118 · Write**   
  Return the longest prefix fitting a nonnegative UTF-8 byte budget without breaking a code point. For `"A₹B"`, budgets 3, 4 and 5 should yield `"A"`, `"A₹"` and `"A₹B"`. No replacement characters.

- [ ] **Q119 · Predict**   
  Compare strict decoding with the two recovery policies. What information is lost in each recovery?

  ```python
  raw = b"A\xffB"
  print(raw.decode("utf-8", errors="replace"))
  print(raw.decode("utf-8", errors="ignore"))
  print(raw.decode("utf-8"))
  ```

- [ ] **Q120 · Explain**   
  A file starts with `b"\xef\xbb\xbfID"`. Compare decoding as `utf-8` and `utf-8-sig` using `repr`. How could this affect looking up a column called `ID`?

## 13 · Formatting and alignment

- [ ] **Q121 · Fill**   
  Produce exactly `"Q007 · 87.5%"` using format specifications only.

  ```python
  n, ratio = 7, 0.875
  print(f"Q{n:____} · {ratio:____}")
  ```

- [ ] **Q122 · Predict**   
  Count the spaces between the brackets. What if the value is longer than the requested width?

  ```python
  for s in ("AI", "Python"):
      print(f"[{s:<5}][{s:>5}][{s:^5}]")
  ```

- [ ] **Q123 · Predict**   
  Compare sign placement and the treatment of a value already wider than the target.

  ```python
  for s in ("-7", "+7", "123456"):
      print(s.zfill(5), s.rjust(5, "0"))
  ```

- [ ] **Q124 · Write**   
  Format an integer as signed text with a minimum width of six including the sign. Use zeros for padding. For `42` expect `"+00042"`. Never truncate larger numbers.

- [ ] **Q125 · Fix**   
  Print the literal braces around a variable so the result is `"Use {name} for Ravi"`.

  ```python
  name = "Ravi"
  print(f"Use {name} for {name}")
  ```

- [ ] **Q126 · Write**   
  Use `str.format` to insert a named value twice in `"AI → AI"` while passing it once. Then produce the same output with an f-string.

- [ ] **Q127 · Trace**   
  How many spaces does each tab become for tab stops four positions apart? Show the exact strings.

  ```python
  for s in ("a\tb", "abc\tb", "abcd\tb"):
      print(repr(s.expandtabs(4)))
  ```

- [ ] **Q128 · Write**   
  Build a row with a left-aligned label of width 12 and a right-aligned amount of width 10. Format amounts with thousands separators and two decimals. Separate columns with a single space. Test `"Books"` and `1234.5`.

- [ ] **Q129 · Predict**   
  Which output makes edge whitespace visible? What exactly does the precision limit apply to?

  ```python
  s = "  model\n"
  print(f"{s!r}")
  print(f"[{s:.4}]")
  print(f"{s=}")
  ```

- [ ] **Q130 · Fix**   
  Use a variable field width and a variable number of digits after the decimal point. For width 8 and precision 3 expect five visible characters in `2.500` preceded by three spaces.

  ```python
  width, places, x = 8, 3, 2.5
  print(f"{x:width.placesf}")
  ```

## 14 · Sorting, frequencies and stable order

- [ ] **Q131 · Predict**   
  Give the type and order of each result, including duplicate letters.

  ```python
  s = "bAaB"
  print(sorted(s))
  print("".join(sorted(s, key=str.casefold)))
  print("".join(reversed(s)))
  ```

- [ ] **Q132 · Write**   
  Build a frequency table for `"A a!A"`, preserving case and counting punctuation and spaces. Print entries in order of first appearance. Solve once manually and once with `Counter`.

- [ ] **Q133 · Write**   
  Return the first character that occurs exactly once, or `None`. For `"swiss"` return `"w"`. Explain why returning immediately on a character's first appearance could be wrong.

- [ ] **Q134 · Write**   
  Return the first character whose second appearance you encounter. For `"abccba"` return `"c"`. Explain how that differs from choosing the earliest character that repeats anywhere.

- [ ] **Q135 · Write**   
  Remove repeated characters while preserving their first occurrence. For `"abracadabra"` return `"abrcd"`. Compare with converting directly to a set.

- [ ] **Q136 · Write**   
  Return the most frequent character. Break ties by first appearance in the original string. For `"baab"` return `"b"`. For empty input return `None`.

- [ ] **Q137 · Write**   
  Sort distinct characters by decreasing frequency, then increasing code point. For `"bbaaccd"` return `"abcd"`. Do not repeat characters in the output.

- [ ] **Q138 · Write**   
  Compare two strings as anagrams, ignoring whitespace and case but retaining punctuation. Test `"Dormitory"` against `"Dirty room"` and `"aab"` against `"abb"`.

- [ ] **Q139 · Fix**   
  Check whether the second word can be built from the letters of the first, using each letter at most once. Show a case where unequal lengths are valid and one where membership alone fails.

  ```python
  source, target = "team", "meet"
  print(all(ch in source for ch in target))
  ```

- [ ] **Q140 · Write**   
  Return every character needed to turn the first inventory into the second by additions only. Preserve the order of unmet occurrences in the second string. For `"ab"` and `"baaac"` return `"aac"`. Ignore surplus characters in the first.

## 15 · Words, palindromes and runs

- [ ] **Q141 · Write**   
  Check whether a phrase reads the same backwards after case folding and retaining only alphanumeric characters. Treat an empty cleaned phrase as false. Test `"Never odd or even"` and `"!!!"`.

- [ ] **Q142 · Write**   
  Check a case-sensitive palindrome by comparing the two ends and moving inward. Use no reversed copy. Treat empty input as a palindrome. Report the first mismatched pair of indices or `None`.

- [ ] **Q143 · Write**   
  Decide whether deleting at most one character could make the text a palindrome. Test `"abca"`, `"abc"` and `""`. At the first mismatch explain why checking only one deletion direction may fail.

- [ ] **Q144 · Write**   
  Reverse word order and use one ordinary space between words. For `"  AI\tneeds data  "` return `"data needs AI"`. Return empty text for blank input.

- [ ] **Q145 · Write**   
  Reverse characters inside each non-whitespace run while retaining every whitespace character in its original position. For `"ab  cd\te"` return `"ba  dc\te"`.

- [ ] **Q146 · Write**   
  Find the longest whitespace-separated word. On a tie return the first one. Keep punctuation as part of the word. For blank input return `None`.

- [ ] **Q147 · Write**   
  Return the longest run of one repeated character as `(character, length, start)`. Prefer the earliest tie. For `"abbcccddd"` return `("c", 3, 3)`. For empty input return `None`.

- [ ] **Q148 · Write**   
  Encode runs of ASCII letters as a letter followed by its decimal count, including runs of one. For `"aaabbc"` return `"a3b2c1"`. Support runs longer than nine and empty input.

- [ ] **Q149 · Write**   
  Decode a sequence of ASCII letters followed by positive ASCII counts without leading zeros. Reject missing counts and invalid symbols. Assume decoded length at most 10,000. Test `"A12b2"`, `"a0"`, `"a02"` and `"1b"`.

- [ ] **Q150 · Test**   
  A duplicate-word cleaner should remove only adjacent equal words after case folding, keeping the first spelling. Show why a global set fails for `"Go go home GO"`. Implement the rule using one space between output words.

## 16 · Substrings and interview follow-ups

- [ ] **Q151 · Write**   
  Return all overlapping start positions for a pattern. For `"aaaa"` and `"aa"` return `[0, 1, 2]`. For this exercise reject an empty pattern with `ValueError`. Avoid skipping adjacent matches.

- [ ] **Q152 · Write**   
  Find the longest common prefix of a list of strings. For `["interview", "internet", "internal"]` return `"inter"`. For no strings or no shared prefix return empty text.

- [ ] **Q153 · Write**   
  Check whether one string is a rotation of another. Test `"abc"` against `"cab"`, `"ab"` and `"acb"`. Treat two empty strings as rotations. Avoid building every possible rotation.

- [ ] **Q154 · Write**   
  Determine whether `target` is a subsequence of `source`, meaning characters occur in order with possible gaps. For `"abcde"` test `"ace"`, `"aec"` and `""`. Use a single scan.

- [ ] **Q155 · Write**   
  Return the longest substring without repeated characters, preferring the earliest tie. For `"abba"` return `"ab"`. First try every start, then improve to a single pass. Explain what happens at the second `b`.

- [ ] **Q156 · Write**   
  Find every distinct substring of length `k` appearing at least twice, allowing overlap. Order by first appearance. For `"banana"` with `k = 2` return `["an", "na"]`. Return an empty list for invalid lengths.

- [ ] **Q157 · Write**   
  Return the shortest substring containing both `A` and `B`, including the endpoints. Prefer the earliest tie. For `"AxxBzA"` return `"BzA"`. Return `None` if a letter is absent.

- [ ] **Q158 · Write**   
  Find the longest palindromic substring. Prefer the earliest tie. For `"babad"` return `"bab"` and for `"cbbd"` return `"bb"`. Include empty input. Explain how you handle even-length centres.

- [ ] **Q159 · Write**   
  Decide whether two strings differ by exactly one insertion, deletion or substitution. Equal strings must fail. Test `("cat", "cut")`, `("cat", "at")`, `("ab", "ba")` and `("", "x")`.

- [ ] **Q160 · Explain**   
  Compare a solution that stores every possible substring with one that tracks start and end indices only. For a length-`n` string, count nonempty intervals, including duplicates, and discuss the cost of copying each slice.

## 17 · Repair the text pipeline

- [ ] **Q161 · Fix**   
  Extract the filename stem while keeping all dots except the final extension separator. A leading dot alone does not introduce an extension. Test `"notes.v2.md"`, `".env"` and `"README"`.

  ```python
  name = "notes.v2.md"
  print(name.split(".")[0])
  ```

- [ ] **Q162 · Fix**   
  Return the message after the first colon, or `None` if no colon exists. Preserve later colons and allow an empty message.

  ```python
  s = "time:09:30"
  print(s.split(":")[1])
  ```

- [ ] **Q163 · Fix**   
  Keep the full input when the marker is absent. Remove the first marker and everything after it when present.

  ```python
  s = "normal"
  print(s[:s.find("#")])
  ```

- [ ] **Q164 · Fix**   
  Skip punctuation when numbering words. This exercise defines a word as a whitespace-separated token with at least one letter. Keep the token's spelling and number accepted tokens consecutively from one.

  ```python
  for i, token in enumerate("Hi ... AI 42 team".split(), 1):
      if token.isalpha():
          print(i, token)
  ```

- [ ] **Q165 · Fill**   
  Complete the expression to join only trimmed nonblank lines with a single space. Expect `"A B"`.

  ```python
  s = " A \n  \r\n B "
  print(" ".join(____ for line in s.splitlines() if ____))
  ```

- [ ] **Q166 · Fix**   
  A whole-word filter must accept only the whitespace-separated word `"AI"` regardless of case. It must reject `"chair"` and `"AI,"` under this rule.

  ```python
  s = "chair"
  print("ai" in s.lower())
  ```

- [ ] **Q167 · Fix**   
  Remove exactly one final line ending, whether CRLF, LF or CR. Preserve all earlier line endings and trailing spaces. Test `"x\n\n"`.

  ```python
  s = "x \r\n"
  print(repr(s.rstrip()))
  ```

- [ ] **Q168 · Fix**   
  A label must appear exactly once in a template even when its value includes braces. Keep braces in the value literal and avoid a second formatting pass.

  ```python
  template = "Label: {label}"
  label = "{draft}"
  print(template.format(label=label).format())
  ```

- [ ] **Q169 · Trace**   
  What is printed before the error? Repair the final line to count the original words again without saving a second copy of the text.

  ```python
  s = "one two"
  words = s.split()
  s = words.sort()
  print(words)
  print(len(s.split()))
  ```

- [ ] **Q170 · Test**   
  A program repeatedly replaces `"a"` with `"aa"` until no `"a"` remains. Give the smallest input that prevents termination. Without running that loop, explain why it grows and implement a single safe expansion.

## 18 · AI text preparation and retrieval

- [ ] **Q171 · Write**   
  Create a comparison key for duplicate questions by applying NFC normalisation, case folding and whitespace collapse in that order. Keep punctuation. Show that `"  CAFÉ\tAI "` and `"cafe\u0301 ai"` match while the originals remain unchanged.

- [ ] **Q172 · Write**   
  Split a document into paragraphs at one or more blank lines. A line containing only spaces or tabs counts as blank. Preserve nonblank line content, normalise line endings to LF and omit empty paragraphs. Test `"A\r\nB\r\n \r\nC\n\n"`.

- [ ] **Q173 · Write**   
  Chunk text into fixed lengths with overlap. For `"abcdefghij"`, size 4 and overlap 1 return `["abcd", "defg", "ghij"]`. Stop as soon as the end is covered. Reject sizes below 1 and overlaps outside `0 <= overlap < size`. Empty text gives no chunks.

- [ ] **Q174 · Test**   
  For the previous chunker, give cases that detect a redundant final chunk, a skipped character, an infinite loop and a lost short tail. State the expected list or exception for each.

- [ ] **Q175 · Write**   
  Given an original document and valid half-open offsets `(start, stop)`, return the selected quote and up to five characters of context on each side as three separate strings. Test a quote beginning at zero and one ending at the last position.

- [ ] **Q176 · Write**   
  Extract unique citation IDs in first-seen order. Only accept `[S` followed by one or more ASCII digits and `]`. Preserve leading zeros. For `"[S02] [S2] [S02] [Sx]"` return `["S02", "S2"]`. Assume no nested brackets.

- [ ] **Q177 · Write**   
  A template contains literal `{{question}}` and `{{context}}` markers exactly once each. Replace each marker with its supplied text without interpreting markers inside the inserted values. Test a question containing `{{context}}`.

- [ ] **Q178 · Write**   
  Parse model response lines of the form `role: text`. Allow only `user`, `assistant` and `system` as exact roles. Trim fields, preserve embedded colons and reject blank bodies. Return valid pairs and one-based line numbers of rejected lines. Count blank lines as rejected.

- [ ] **Q179 · Write**   
  Generate a preview of at most `k` characters for positive `k`. Collapse whitespace first. If truncated, reserve one position for `…` and fit as many complete words as possible, with no space before the ellipsis. For `"red blue green"` and `k = 9` expect `"red blue…"`. If no word fits, show only `…`.

- [ ] **Q180 · Explain**   
  A summary service caps requests at 512 model tokens. Show why checking 512 characters or 512 whitespace-separated words cannot guarantee this limit. Use an English sentence and a Tamil sentence. State what information you would need for an exact check.

## 19 · Mixed live-coding rounds

- [ ] **Q181 · Write**   
  **Examcel answer key.** Parse `"1:A, 2:c, 3:B"` into integer question numbers and uppercase answer letters. Allow spaces around fields. Require positive ASCII numbers and one letter A–D in either case. Reject duplicate numbers including `1` and `01`, empty entries and extra colons. Report the first invalid entry's one-based position.

- [ ] **Q182 · Write**   
  **Highlight matches.** Insert square brackets around non-overlapping case-insensitive matches of an ASCII word fragment. Preserve original case. For `"AI said ai"` with `"ai"` produce `"[AI] s[ai]d [ai]"`. Reject an empty fragment. Assume ASCII text.

- [ ] **Q183 · Write**   
  **Log parser.** Each valid line has exactly three logical fields separated by the first two `|` characters. Trim the fields. Require a nonempty ID, level `INFO` or `ERROR` and nonblank message. For `" 007 | ERROR | x|y "` return `("007", "ERROR", "x|y")`. Return `None` for malformed input.

- [ ] **Q184 · Write**   
  **Search suggestions.** Given a query and a list of titles, trim and casefold both for prefix matching. Ignore blank titles. Keep the first original spelling of each matching normalised title. Stop after three distinct matches. A blank query returns no matches. Include repeated titles in your test.

- [ ] **Q185 · Write**   
  **Format a receipt.** For an ASCII item name and a nonnegative integer price in paise, build exactly 24 characters. Put a left-aligned name in 15 positions and a right-aligned rupee amount with two decimals in nine. Shorten long names to 14 characters plus one dot. Reject an amount that cannot fit. Do not use floats.

- [ ] **Q186 · Write**   
  **Compare revisions.** Return the first differing line and column, both one-based. Normalise CRLF and CR to LF first. Count a missing character at the end as a difference, including a missing trailing newline. For `"A\ncat"` and `"A\ncar"` return `(2, 3)`. Return `None` for identical text.

- [ ] **Q187 · Write**   
  **Balanced delimiters.** Check `()`, `[]` and `{}` in arbitrary text. Ignore other characters. Return the first incorrectly placed closing index, or the earliest unmatched opening index if no closing error occurs. Return `-1` for balanced text. Test `"([)]"` and `"a(b[c]"`.

- [ ] **Q188 · Write**   
  **Wrap a paragraph.** Pack whole words greedily into lines of width `w > 0` using one space between words. Collapse existing whitespace. Reject an overlong word. For `"one two three four"` and width 7 return `["one two", "three", "four"]`. Blank text gives an empty list.

- [ ] **Q189 · Write**   
  **Redact a reference.** Given a string containing ASCII digits, spaces and hyphens only, mask all digits except the last four. Preserve separators. Reject fewer than four digits or any other character. For `"12-345 678"` produce `"**-**5 678"`. Do not convert the reference to an integer.

- [ ] **Q190 · Write**   
  **Examcel import.** Each nonblank line contains an ID, a tab and question text. Split only at the first tab. Require a trimmed nonempty ID and nonblank text. Compare questions using case folding and collapsed whitespace. Keep the first accepted version and its original text. Reject malformed lines before checking duplicates. Report accepted, repeated and rejected counts. For `"1\tWhat is AI?\n2\twhat  is ai?\n3\t  \n4\tWhy?"` expect `(2, 1, 1)`.
