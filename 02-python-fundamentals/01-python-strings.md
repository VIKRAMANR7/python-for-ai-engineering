# Python strings

- A **string** is text. Python calls this type of value `str`.
- A **character** can be a letter, a digit, a space or a symbol.
- Quotes tell Python to treat what’s inside them as text. See how that changes the meaning of `+`.

```python
print(5 + 5)      # 10
print("5" + "5")  # 55
```

- With numbers, `+` adds. With strings, `+` puts the two pieces of text together.
- In the examples, `print()` displays a result. The text after `#` is a **comment**. Python ignores it. We’ll use it to show what you should see.

## Writing and displaying text

### Which quotes should I use?

- Single quotes and double quotes work the same way. Choose whichever makes the text easier to read.
- Triple quotes let you write text across several lines. They keep line breaks and spaces at the start of a line.
- In `name = 'Vikraman'`, `name` is a **variable**. It gives the text a name you can use again.

```python
name = 'Vikraman'
message = "I'm learning Python."
notes = """First line
Second line"""

print(name)
print(message)
print(notes)
```

**Output**

```text
Vikraman
I'm learning Python.
First line
Second line
```

- **Is a triple-quoted string a comment?** It’s still a string. Use `#` for comments. A **docstring** is a string at the start of a function, class or file that explains its purpose.

### How do I put a newline, tab or quote inside text?

- An **escape sequence** uses a backslash (`\`) to give the next character a special meaning.
- `\n` starts a new line.
- `\t` inserts a tab, moving the next word to the next tab position.

```python
print("Hello\nVikraman")
print("Name\tScore")
print("Ana\t95")
```

**Output**

```text
Hello
Vikraman
Name	Score
Ana	95
```

- The gap made by a tab depends on where it starts and how your editor displays tabs.
- `\\` puts one backslash in the text. `\"` lets you include a double quote inside double quotes.

```python
print("C:\\notes")            # C:\notes
print("She said \"Hello\".")  # She said "Hello".
print('She said "Hello".')    # She said "Hello".
```

- To display `\n` exactly as typed, put `r` before the opening quote. This creates a **raw string**.
- Raw strings are handy for paths such as `C:\notes`.

```python
print(r"Hello\nVikraman")  # Hello\nVikraman
print(r"C:\notes")         # C:\notes
```

### How do I see hidden characters?

- `print(message)` shows the text as you’d normally read it.
- `repr(message)` gives you a version with quotes and visible marks for characters such as newlines. Print that version when you’re trying to spot an unexpected gap.

```python
message = "Hello\nAna"
print(message)
print(repr(message))
```

**Output**

```text
Hello
Ana
'Hello\nAna'
```

- `print(message)` starts a new line after `Hello`. `print(repr(message))` shows the newline as `\n` so you can see where it occurs.
- **Why did the quotes change?** The double quotes in your code mark where the text starts and ends. Python stores the text without those outer quotes.
- `repr()` chooses its own quotes when displaying the text. Here it uses single quotes. The original message stays the same.

### How do I combine text and numbers?

- `+` joins strings. `*` repeats a string.
- `"Age: " + 25` raises `TypeError` because `+` can’t join a string and a number.
- Convert `25` to text with `str()`, or pass both values separately to `print()`.

```python
print("Py" + "thon")      # Python
print("ha" * 3)           # hahaha
print("Age: " + str(25))  # Age: 25
print("Age:", 25)         # Age: 25
```

- In `print()`, `sep` controls what goes between values. By default, it’s a space.
- `end` controls what comes after the last value. Normally it’s a newline. Here we add the word `years` before that newline.

```python
print("Age", 25, sep=": ", end=" years\n")  # Age: 25 years
```

### Why does input need converting?

- An **integer** is a number without a fractional part, such as `25`, `0` or `-5`.
- `input()` reads a line as text. If you type `25` and press Enter, Python gives you `"25"`.
- `type()` tells you the type of a value. `isinstance(value, str)` checks whether it’s a string.
- `int()` converts suitable text to a whole number. `float()` handles numbers with a decimal point.

```python
age = "25"
print(type(age))             # <class 'str'>
print(isinstance(age, str))  # True
print(age + "1")             # 251
print(int(age) + 1)          # 26
print(float("2.5") * 2)      # 5.0
```

- What if someone types `hello`? `int("hello")` raises `ValueError` because that text doesn’t represent a whole number.
- `try` runs the conversion. `except ValueError` tells Python what to do if the conversion fails.

```python
age = input("Age? ")
try:
    print(int(age) + 1)
except ValueError:
    print("Enter a whole number.")
```

- Enter `25` to see `26`. Enter `hello` to see `Enter a whole number.`

## Variables and strings

### What’s the difference between a function and a method?

- A **function** does a job. In `len(word)`, you give the function a string and it returns its length.
- A **method** is a function you call using a dot after a value or variable. In `word.lower()`, the dot tells Python to use the string’s `lower()` method.
- **Return** means to give a result back to your code. You can save the result, print it or use it in another operation.

```python
word = "Python"
size = len(word)
lowercase = word.lower()

print(size)       # 6
print(lowercase)  # python
print(word)       # Python
```

### If strings are immutable, why can I reassign a variable?

- **Immutable** means you can’t change the characters inside an existing string.
- **Reassignment** means using `=` again to make a variable refer to a different value. The original string stays unchanged.

```python
name = "Vikraman"
original = name
name = "Arun"

print(name)      # Arun
print(original)  # Vikraman
```

- At first, both `name` and `original` refer to `"Vikraman"`.
- `name = "Arun"` changes only what `name` refers to. You can still read `"Vikraman"` through `original`.

### Why write `name = name.strip()`?

- `strip()` removes spaces, tabs and line breaks from both ends of text. These characters are called **whitespace**.
- The brackets in this example mark the edges so you can see the spaces.

```python
name = "  Ana  "
name.strip()
print("[" + name + "]")  # [  Ana  ]

name = name.strip()
print("[" + name + "]")  # [Ana]
```

- The first call returns `"Ana"`, but the code doesn’t save it.
- In `name = name.strip()`, Python first runs the right side using the current name. Then `=` saves the result back into `name`.

## Reading characters and taking slices

### How do I pick one letter?

- An **index** is a position. The first character is at index `0`. Counting from the other end, the last character is at index `-1`.
- Put the position inside square brackets to read the character.

```text
Character     P   y   t   h   o   n
From left     0   1   2   3   4   5
From right   -6  -5  -4  -3  -2  -1
```

```python
word = "Python"
print(word[0])   # P
print(word[2])   # t
print(word[-1])  # n
print(word[-2])  # o
```

- Even a single letter is a string in Python. `len(word[0])` is `1`.

### How do I select part of a string?

- A **slice** gives you a section of text. Write it as `text[start:stop:step]`.
- **The slice includes `start` and excludes `stop`.** For example, `[1:4]` takes positions `1`, `2` and `3`.
- `step` tells Python how far to move each time. The default is `1`. A negative step moves backwards.

```python
word = "Python"
print(word[1:4])     # yth
print(word[:2])      # Py
print(word[2:])      # thon
print(word[:])       # Python
print(word[-3:])     # hon
print(word[::2])     # Pto
print(word[4:1:-1])  # oht
print(word[::-1])    # nohtyP
```

- `[:2]` takes the first two characters. `[2:]` starts at index 2 and takes the rest. Leave both positions blank with `[:]` to get the whole string.
- `[-3:]` takes the last three characters.
- `[::2]` takes every other character. `[4:1:-1]` visits positions `4`, `3` and `2`.
- `[::-1]` starts at the last character and walks backwards through the entire string.

### What if the position doesn’t exist?

- `"cat"[10]` raises `IndexError` because there’s no character at that position.
- A slice stops at the end of the available text. A slice with no characters gives you the empty string `""`.
- `"cat"[::0]` raises `ValueError` because a step of zero can’t move through the text.

```python
print("cat"[:10])        # cat
print(repr("cat"[10:]))  # ''
```

### How can I change `"cat"` to `"bat"`?

- You can read `word[0]`, but `word[0] = "b"` would try to overwrite a character. Python raises `TypeError` because strings are immutable.
- Keep the letters you need and build a new string.

```python
word = "cat"
ending = word[1:]
new_word = "b" + ending

print(ending)    # at
print(new_word)  # bat
print(word)      # cat
```

- `word[1:]` skips `c` and keeps `at`. Adding `"b"` to the front gives you `"bat"`.
- To reuse the original variable, write `word = "b" + word[1:]`. That’s reassignment.

## Looping through text

### Do I need the letter or its position too?

- A **loop** repeats an action. A plain `for` loop gives you each character in turn.

```python
for letter in "AI":
    print(letter)
```

**Output**

```text
A
I
```

- `letter` holds `"A"` on the first pass and `"I"` on the next. The string `"AI"` stays unchanged.
- Use `enumerate()` when you also need the position. It gives you a pair each time. `print()` displays the pair.

```python
for index, letter in enumerate("AI"):
    print(index, letter)
```

**Output**

```text
0 A
1 I
```

- The first pair is `(0, "A")`. The next is `(1, "I")`.
- In `for _, letter in enumerate("AI"):`, the underscore signals that you plan to ignore the index. A plain loop is simpler when you only need letters.

### Where does every `a` appear?

- `==` checks whether two values are equal. The `if` line lets the loop print only the positions where the letter is `"a"`.

```python
for index, letter in enumerate("banana"):
    if letter == "a":
        print(index)
```

**Output**

```text
1
3
5
```

### How do I start numbering at one with `enumerate()`?

- `split()` breaks the sentence into words. `start=1` changes the counter, so the first word gets the number one. No word is skipped.

```python
for number, word in enumerate("Python is fun".split(), start=1):
    print(number, word)
```

**Output**

```text
1 Python
2 is
3 fun
```

## Comparing strings

### What’s the difference between `==` and `is`?

- `==` checks for equal values. `!=` checks for different values. The order of the letters and their case both matter.
- `is` asks whether two names refer to the very same object in memory. Imagine two copies of a book. They can have identical words, even though they’re separate copies.

```python
first = "Python"
same = first
built = "".join(["Py", "thon"])

print(first == same)      # True
print(first is same)      # True
print(first == built)     # True
print(first is built)     # False
print(first != "python")  # True
```

- `same = first` gives one string two names. `join()` builds the word from two pieces. In this example, Python made a separate string for `built`.
- **Use `==` to compare text.** Python sometimes reuses strings, so `is` can appear to work even when it’s answering a different question.

### Why is `"Z" < "a"` true?

- Python compares characters using the number assigned to each one.
- `ord()` looks up the number. `chr()` goes the other way, from a number to a character.

```python
print(ord("Z"))   # 90
print(ord("a"))   # 97
print(ord("அ"))   # 2949
print(chr(97))    # a
print("Z" < "a")  # True
```

- Python compares `"Z"` [90] with `"a"` [97]. Since `90 < 97`, the result is `True`.
- This order also explains why sorting a mix of uppercase and lowercase letters can surprise you.

### Why is `"10" < "2"` true?

- Python compares strings from left to right. The first difference decides the result.
- `"10"` starts with `"1"` [49]. `"2"` starts with `"2"` [50]. Since `49 < 50`, Python already has its answer before reaching `"0"` [48].
- For ages or scores, convert the text to numbers first.

```python
print("10" < "2")            # True
print(10 < 2)                # False
print(int("10") < int("2"))  # False
```

### Does a space count as empty?

- `bool()` shows whether a value would make an `if` condition run. The possible results are `True` and `False`.
- An empty string contains no characters. A space is invisible, but it still counts as one character.

```python
print(bool(""))   # False
print(bool(" "))  # True
print(bool("0"))  # True
print(bool(0))    # False
```

- `"0"` is text containing one digit. `0` is the number zero.
- To check a name, remove surrounding whitespace before testing it.

```python
name = "   "
if name.strip():
    print("Name accepted")
else:
    print("Please enter a name")
```

**Output**

```text
Please enter a name
```

- With three spaces, `name.strip()` gives `""`, so the `else` block runs. With `"  Ana  "`, the check sees `"Ana"` and accepts the name.

## Counting and finding text

### How do `len()` and `count()` differ?

- `len(text)` measures the whole string. Spaces count too.
- `text.count(part)` counts how many times one piece of text appears. A piece of text inside a string is called a **substring**.

```python
word = "banana"
print(len(word))           # 6
print(word.count("a"))     # 3
print(word.count("na"))    # 2
print(word.count("z"))     # 0
print("aaaa".count("aa"))  # 2
```

- Matches don’t overlap. In `"aaaa"`, Python counts the first pair of letters and then the next pair. It never counts the same letter twice.

### Why does `"abc".count("")` give four?

- Picture a typing cursor. It can sit before `a`, between `a` and `b`, between `b` and `c`, or after `c`.
- The empty string fits at every cursor position because it takes up no characters.

```text
Letters        a   b   c
Cursor spots ^   ^   ^   ^
```

```python
print(len("abc"))              # 3
print("abc".count(""))         # 4
print("abc".count(" "))        # 0
print("" in "abc")             # True
print("abc".replace("", "-"))  # -a-b-c-
print("".count(""))            # 1
```

- The hyphens show all the places where empty text can match. There’s no actual space in `"abc"`.
- Even a blank page has a place for the cursor. For a whole string, `text.count("")` always equals `len(text) + 1`.

### How do I check whether text is present?

- Use `in` to check whether a substring appears anywhere. Use `not in` to check whether it’s absent.
- `startswith()` checks only the beginning. `endswith()` checks only the end. You can give either one several options inside parentheses.

```python
filename = "report.pdf"
print("port" in filename)                   # True
print("PDF" not in filename)                # True
print(filename.startswith("rep"))           # True
print(filename.endswith((".pdf", ".txt")))  # True
```

- `"PDF"` and `"pdf"` differ in case. The final check accepts either of the two endings.

### What’s the difference between `find()` and `index()`?

- Both return the starting index of the **first match**. They differ when the text is missing.

```text
Letter   b  a  n  a  n  a
Index    0  1  2  3  4  5
               ^     ^
```

```python
text = "banana"
print(text.find("na"))   # 2
print(text.index("na"))  # 2
print(text.find("z"))    # -1
```

- Use `find()` when there might be no match. Check for `-1` before using its result as an index. Otherwise, `text[-1]` will quietly give you the last character.
- Use `index()` when you expect to find the text. Here `text.index("z")` raises `ValueError`. Without error handling, execution stops at that line.
- Avoid `if text.find("b"):`. A match at position `0` acts like false. A missing match at `-1` acts like true. Write `if "b" in text:` instead.

### What do `rfind()` and `rindex()` do?

- Think of `r` as **rightmost**. Both methods find the last match. Indexes still start at the left.
- The last `"na"` in `"banana"` occupies positions `4` and `5`. The answer is `4` because that’s where the match begins.

```python
text = "banana"
print(text.rfind("na"))    # 4
print(text.rindex("na"))   # 4
print(text.rfind("z"))     # -1
print(text.find("na", 3))  # 4
```

- `rindex("z")` raises `ValueError`, just like `index("z")`.
- The last line starts searching at index `3` and skips the earlier match. The answer is still an index in the original string.
- You can also set a stopping point. For example, `"banana".find("na", 0, 2)` searches only `"ba"`, so it returns `-1`.

## Cleaning and changing text

### When should I use `strip()`, `removeprefix()` or `removesuffix()`?

- `strip()` trims both ends. `lstrip()` trims the left end. `rstrip()` trims the right end.
- Without an argument, they trim whitespace. An **argument** is a value you pass inside the parentheses. The brackets below make the remaining spaces visible.

```python
text = "  red apple  "
print("[" + text.strip() + "]")   # [red apple]
print("[" + text.lstrip() + "]")  # [red apple  ]
print("[" + text.rstrip() + "]")  # [  red apple]
```

- Give a strip method a group of characters and it keeps removing any of them from its end. It stops at the first character outside that group.
- A **prefix** is text at the start. A **suffix** is text at the end.
- **For an exact match**, use `removeprefix()` or `removesuffix()`.

```python
site = "www.west.com"
print(site.lstrip("www."))        # est.com
print(site.removeprefix("www."))  # west.com
```

- `lstrip("www.")` removes every leading `w` or `.`, including the `w` in `west`. It stops at `e`.
- `removeprefix("www.")` takes off exactly one `"www."`. If that prefix is absent, the text stays unchanged.

```python
file = "report.txt"
print(file.rstrip(".txt"))        # repor
print(file.removesuffix(".txt"))  # report
```

- `rstrip(".txt")` also removes the final `t` in `report`. `removesuffix(".txt")` keeps the filename intact.
- The same difference matters when a prefix repeats.

```python
text = "abcabcHello"
print(text.lstrip("abc"))        # Hello
print(text.removeprefix("abc"))  # abcHello
```

### How can I replace text?

- `replace(old, new)` replaces every match. An optional third argument limits how many matches change, starting from the left.

```python
text = "tea, tea, tea"
print(text.replace("tea", "coffee"))     # coffee, coffee, coffee
print(text.replace("tea", "coffee", 1))  # coffee, tea, tea
print(text)                              # tea, tea, tea
```

## Uppercase, lowercase and matching words

### How do `lower()`, `upper()` and `swapcase()` work?

- **Case** means whether a letter is uppercase (`A`) or lowercase (`a`).
- `lower()` and `upper()` change all letters that have case. `swapcase()` switches each one the other way.

```python
print("Py3".lower())        # py3
print("Py3".upper())        # PY3
print("PyThOn".swapcase())  # pYtHoN
```

### How do `capitalize()` and `title()` differ?

```python
print("hELLO WORLD This Is a Definitely wonderful".capitalize())
print("hELLO WORLD This Is a Definitely wonderful".title())
```

**Output**

```text
Hello world this is a definitely wonderful
Hello World This Is A Definitely Wonderful
```

- `capitalize()` capitalises the first character and lowercases the rest. That’s why `WORLD` becomes `world` and `This` becomes `this`.
- `title()` capitalises the start of each word here. Even the single-letter word `a` becomes `A`.

### Why can `title()` get names and shortened words wrong?

- A surname such as `McDonald` has a capital in the middle. Python treats it as one word and lowercases its `D`.
- A **contraction** is a shortened form of words. `they're` means `they are`, and `I'm` means `I am`. The apostrophe marks the letters left out.

```python
print("McDonald".title())      # Mcdonald
print("they're here".title())  # They'Re Here
print("I'm ready".title())     # I'M Ready
```

- `title()` treats the apostrophe as a break, so it capitalises the next letter. When people enter their names, keep the spelling they provide.

### How does `casefold()` help me compare words?

- **Case-insensitive matching** means ignoring differences between uppercase and lowercase letters when you compare text.
- Use `casefold()` on **both** strings so that a search for `PYTHON` can match `Python`.

```python
topic = "Python"
search = "PYTHON"
print(topic == search)                        # False
print(topic.casefold())                       # python
print(topic.casefold() == search.casefold())  # True
```

- `lower()` works for this example too. The German letter `ß` shows why `casefold()` is useful for text in other languages.

```python
print("Straße".lower())                             # straße
print("Straße".casefold())                          # strasse
print("Straße".casefold() == "STRASSE".casefold())  # True
```

- `lower()` keeps `ß`. `casefold()` converts it to `ss`, so the spellings match.

## Splitting and joining strings

### How do I turn a sentence into words?

- `split()` breaks text into pieces and returns a **list**. A list keeps items in order and displays them inside square brackets.
- The commas between items separate them. The quotes show that each item is a string.

```python
sentence = "Python is fun"
words = sentence.split()
print(words)     # ['Python', 'is', 'fun']
print(words[0])  # Python
```

- With no argument, `split()` treats consecutive spaces, tabs and line breaks as a single break. It ignores whitespace at the beginning and end.
- If you give a **separator**, Python cuts wherever that exact text occurs. Two separators in a row leave an empty item between them.

```python
print(" a  b ".split())     # ['a', 'b']
print(" a  b ".split(" "))  # ['', 'a', '', 'b', '']
print("a,,b".split(","))    # ['a', '', 'b']
print(list("abc"))          # ['a', 'b', 'c']
```

- To get individual characters, use `list("abc")`. An empty separator in `"abc".split("")` raises `ValueError`.

### How do I count words or find a whole word?

- `len(sentence)` counts characters, including spaces. `len(sentence.split())` counts the pieces separated by whitespace.

```python
sentence = "A fox runs"
words = sentence.split()

print(len(sentence))        # 10
print(words)                # ['A', 'fox', 'runs']
print(len(words))           # 3
print("fox" in sentence)    # True
print("fox" in words)       # True
```

- What if the sentence contains `"foxes"`? A string search finds the letters `fox` inside `foxes`. A list search checks for an entire item equal to `"fox"`.

```python
sentence = "Two foxes run"
print("fox" in sentence)          # True
print("fox" in sentence.split())  # False
```

- `split()` leaves punctuation attached. For example, `"A fox!".split()` gives `['A', 'fox!']`. The second item includes the exclamation mark.

### What does the `1` mean in `split(",", 1)`?

- The comma tells Python **where** it can cut. The second argument, called `maxsplit`, tells Python **how many cuts** it may make.
- **One cut gives you two pieces.** If the separator is missing, the entire string stays together as one list item.

```python
text = "a,b,c"
print(text.split(","))      # ['a', 'b', 'c']
print(text.split(",", 1))   # ['a', 'b,c']
print(text.rsplit(",", 1))  # ['a,b', 'c']
```

```text
Original       a,b,c
split          a | b,c    first comma from the left
rsplit       a,b | c      first comma from the right
```

- The vertical line marks the cut. The comma at the cut disappears. The other comma stays.
- `rsplit()` chooses the cut from the right and keeps the pieces in their original order.

- After splitting, use an index to select a piece. In this example, the part after `@` is the email domain. `[1]` selects the second piece.

```python
email = "ana@EXAMPLE.COM"
parts = email.split("@", 1)
print(parts)             # ['ana', 'EXAMPLE.COM']
print(parts[1].lower())  # example.com
```

### How can I separate a first name or a surname?

- For this example, the first name is `Asha` and the surname is `Rao`. The separator is a space.

```python
name = "Asha Priya Rao"
print(name.split(" ", 1))   # ['Asha', 'Priya Rao']
print(name.rsplit(" ", 1))  # ['Asha Priya', 'Rao']
```

- A cut after `Asha` keeps `Priya Rao` together. A cut before `Rao` keeps `Asha Priya` together.

### How do `split()` and `splitlines()` differ?

- `split()` gives you words. `splitlines()` gives you lines and preserves spaces within each line.

```python
text = "Hello World\nWelcome Python"
print(text.split())       # ['Hello', 'World', 'Welcome', 'Python']
print(text.splitlines())  # ['Hello World', 'Welcome Python']
```

- A final newline makes a difference. `split("\n")` includes the empty piece after the last cut. `splitlines()` treats the final newline as the end of the last line.

```python
text = "a\nb\n"
print(text.split("\n"))                # ['a', 'b', '']
print(text.splitlines())               # ['a', 'b']
print(text.splitlines(keepends=True))  # ['a\n', 'b\n']
print("a\n\nb".splitlines())           # ['a', '', 'b']
```

- `keepends=True` keeps each line break attached to its line.
- `splitlines()` recognises `\n`, `\r` and `\r\n`, among other line endings. A blank line between two lines stays in the list.

### How do `partition()` and `rpartition()` keep the separator?

- Suppose you want the extension of `report.final.pdf`. There are two dots. `partition(".")` picks the first one. `rpartition(".")` picks the last.
- Both return a **tuple**, an ordered group of values you can’t change in place. Here the tuple always contains three strings.

```text
(text before the dot, the dot itself, text after the dot)
```

```python
filename = "report.final.pdf"
print(filename.partition("."))   # ('report', '.', 'final.pdf')
print(filename.rpartition("."))  # ('report.final', '.', 'pdf')
print(filename.rsplit(".", 1))   # ['report.final', 'pdf']
```

- `rsplit(".", 1)` drops the dot at the cut. `rpartition(".")` keeps it in the middle.
- To use each part separately, put three variable names on the left of `=`. Python assigns the values in order.

```python
filename = "report.final.pdf"
name, dot, extension = filename.rpartition(".")

print(name)       # report.final
print(dot)        # .
print(extension)  # pdf
```

- If there’s no dot, the middle value is empty. Check that value before treating the last piece as an extension.

```python
print("report".partition("."))   # ('report', '', '')
print("report".rpartition("."))  # ('', '', 'report')
```

### How do I join pieces back into a string?

- Write `separator.join(pieces)`. The text before the dot goes **between** the items.
- A space after the comma in `["a", "b"]` makes the code easier to read. Only spaces inside the quotes become part of the text.

```python
print("-".join(["a", "b"]))   # a-b
print("-".join(["a","b"]))    # a-b
print("-".join(["a", " b"]))  # a- b
```

- In the last example, `" b"` already contains a space. To control the gap for every pair of letters, change the separator instead.

```python
letters = ["a", "b"]
print("".join(letters))     # ab
print(" ".join(letters))    # a b
print(" - ".join(letters))  # a - b
```

**How can I build a prompt from a list of topics?**

- A prompt is a request you give an AI model. The spaces around `and` keep the two topics separate.

```python
topics = ["Python", "machine learning"]
prompt = "Explain " + " and ".join(topics)
print(prompt)  # Explain Python and machine learning
```

- This builds the text locally. It doesn’t send anything to a model.

**How do I join numbers?**

- `join()` needs strings. Passing the numbers directly to `"-".join([1, 2, 3])` raises `TypeError`.
- Start with an empty list, `[]`. The `for` loop takes one number at a time. On each pass, `str()` turns the number into text and `append()` adds that text to the end of the list.

```python
numbers = [1, 2, 3]
pieces = []

for number in numbers:
    text = str(number)
    pieces.append(text)

print(pieces)            # ['1', '2', '3']
print("-".join(pieces))  # 1-2-3
```

- The quotes in the printed list show that each item is now a string. After the loop, `join()` puts a hyphen between the items.
- For a long string, collecting the pieces and joining once avoids repeatedly copying the text you’ve already built.

### Why did Python join my words without `join()`?

- Two quoted strings written side by side become a single string. A missing comma can silently change your list.

```python
print(["red" "blue"])   # ['redblue']
print(["red", "blue"])  # ['red', 'blue']
```

### Which operations return a list?

- A **list** holds separate items inside square brackets `[]`. **Return** means the result Python gives you to use in the next step.
- These three **string methods** use a dot after the text. They split it into pieces.

```python
print("Python for AI".split())         # ['Python', 'for', 'AI']
print("Python for AI".rsplit(" ", 1))  # ['Python for', 'AI']
print("Python\nAI".splitlines())       # ['Python', 'AI']
```

- `split()` separates words at spaces, tabs or line breaks. Here, `rsplit(" ", 1)` splits only at the last space. `splitlines()` separates lines.
- These two **built-ins** take the text inside parentheses. Both give you a list of characters.

```python
print(list("cat"))    # ['c', 'a', 't']
print(sorted("cat"))  # ['a', 'c', 't']
```

- `list()` keeps the original order. `sorted()` puts the characters in sorted order.

### Why does the order of methods matter?

- **Method chaining** means using the result of one method to call the next. Ask yourself what you have at each step.

```python
text = "  Python   FOR AI  "
lowercase = text.lower()
words = lowercase.split()
sentence = " ".join(words)

print(words)     # ['python', 'for', 'ai']
print(sentence)  # python for ai
```

- `lower()` gives you a **string**, so you can call `split()` on it.
- `split()` gives you a **list** of words. Each word is a string, but the list itself has no `lower()` method. That’s why `text.split().lower()` raises `AttributeError`.
- `" ".join(words)` puts one space between the words and returns a **string**. You can call `lower()` on that string too.

**Both orders work if you call `lower()` on a string.**

```python
text = "  Python   FOR AI  "

print(" ".join(text.lower().split()))  # python for ai
print(" ".join(text.split()).lower())  # python for ai
```

- The first line converts the text to lowercase before splitting. The second joins the words back together before converting them to lowercase.

### How do I shorten a message without cutting a word in half?

- Split the message into words first. Now `[:3]` selects the first three **words**. On the original string it would select just three **characters**.

```python
message = "Python makes text processing easy"
words = message.split()
print(message[:3])           # Pyt
print(words[:3])             # ['Python', 'makes', 'text']
print(" ".join(words[:3]))   # Python makes text
```

### How can I check the result type?

- Use `type()` to see what Python returned. Here, `str` means string.

```python
words = "Python for AI".split()

print(type(words))            # <class 'list'>
print(type(words[0]))         # <class 'str'>
print(type(" ".join(words)))  # <class 'str'>
```

- `words` is the whole list. `words[0]` is just the first word, so `words[0].lower()` gives you `"python"`.

**Other results you’ll see**

| Operation | What it returns |
| --- | --- |
| `partition()`, `rpartition()` | A tuple containing three pieces of text |
| `reversed()` | An iterator that gives you one item at a time in reverse order |
| `enumerate()` | An iterator that gives you a number and an item together |
| `join()`, `lower()`, `strip()`, `replace()` | A string |
| `find()`, `count()` | An integer (a whole number) |
| `startswith()`, `endswith()` | A Boolean (`True` or `False`) |

## Sorting and reversing

### Does `sorted()` split a string first?

- Python can already read a string one character at a time. `sorted()` takes those characters and returns a new **list** in sorted order.
- By default, `split()` looks for whitespace. In `"banana"` it finds one word. `sorted()` sees six letters, including the repeats.

```python
text = "banana"
print(text.split())           # ['banana']
print(sorted(text))           # ['a', 'a', 'a', 'b', 'n', 'n']
print("".join(sorted(text)))  # aaabnn
print(text)                   # banana
```

- When you only want the first or last character in sorted order, use `min()` or `max()`. Both use the same character order as `sorted()`.

```python
print(min("cat"))  # a
print(max("cat"))  # t
```

### What does `reversed()` give me?

- `reversed()` gives you an **iterator**. An iterator provides one item each time you ask for the next one.
- Use `next()` to see the letters come out one at a time, starting from the end.

```python
letters = reversed("cat")
print(next(letters))  # t
print(next(letters))  # a
print(next(letters))  # c
print(list(letters))  # []
```

- You’ve already used all three letters, so the final list is empty. Call `reversed()` again to start over.

### Why use `join()` with `reversed()`?

- `list()` collects the letters as separate items. `join()` combines them into a single string.
- Read `"".join(reversed(text))` from the inside out. First, `reversed(text)` supplies the letters backwards. Then `"".join(...)` puts them together with nothing between them.

```python
text = "Python"
print(list(reversed(text)))      # ['n', 'o', 'h', 't', 'y', 'P']
print("".join(reversed(text)))   # nohtyP
print("-".join(reversed(text)))  # n-o-h-t-y-P
print(text[::-1])                # nohtyP
```

- If you just want the reversed string, `text[::-1]` gives it to you directly.
- Reversing follows the existing positions backwards. Sorting in descending order puts the highest character first. Compare the results for `cat`.

```python
print("cat"[::-1])                           # tac
print("".join(sorted("cat", reverse=True)))  # tca
```

## Checking what a string contains

### Does the text contain letters, numbers or spaces?

- These methods answer a yes-or-no question about the **whole string**.
- `isalpha()` checks for letters. `isalnum()` allows letters and numbers. A space makes both checks fail.
- `isspace()` checks whether every character is whitespace.

```python
print("Python".isalpha())    # True
print("Python3".isalpha())   # False
print("Python3".isalnum())   # True
print("Python 3".isalnum())  # False
print(" \t\n".isspace())     # True
print("".isspace())          # False
```

### Are the letters uppercase or lowercase?

- `islower()` and `isupper()` check the letters that have uppercase and lowercase forms. Digits and spaces don’t affect their case.
- At least one letter with case must be present. `istitle()` checks the same pattern of capitals that `title()` produces.

```python
print("hi 123".islower())       # True
print("HI 123".isupper())       # True
print("123".isupper())          # False
print("Hello World".istitle())  # True
print("Hello world".istitle())  # False
```

### How do `isdecimal()`, `isdigit()` and `isnumeric()` differ?

- All three check **one character at a time**. The string must contain at least one character, and **every character** must pass the check.
- Start with an ordinary two (`2`), a raised two (`²`) and the symbol for one half (`½`). Read down each column to see which characters Python accepts.

| Text | `isdecimal()` | `isdigit()` | `isnumeric()` |
| --- | --- | --- | --- |
| `"2"` | `True` | `True` | `True` |
| `"²"` | `False` | `True` | `True` |
| `"½"` | `False` | `False` | `True` |

- **`isdecimal()`** accepts the digits you use to write a number like `125`. This includes `0` to `9` and digits from other writing systems, such as Tamil `௧௨` (12).
- **`isdigit()`** accepts all of those digits plus special forms such as `²`. It’s still a digit, just written above the line.
- **`isnumeric()`** accepts everything above plus symbols such as `½`. One half has a number value, even though it isn’t a single digit.

**Why does `"3.5".isdecimal()` return `False`?**

- The word *decimal* here means **decimal digits**. In `"3.5"`, the `3` and `5` pass, but the dot fails. All three checks return `False` for the whole string.

```python
print("35".isdecimal())    # True
print("3.5".isdecimal())   # False
print("3.5".isdigit())     # False
print("3.5".isnumeric())   # False
```

- The same rule explains why writing one half in two different ways changes the result.

```python
print("½".isnumeric())    # True
print("1/2".isnumeric())  # False
```

- `"½"` is one character. `"1/2"` contains three characters, and the slash fails the check.

**Which one should I use?**

- For an input like `"125"` where you want digits only, start with `isdecimal()`.
- To convert text to a whole number, use `int()` and handle `ValueError`. For example, the minus sign makes `"-5".isnumeric()` return `False`, but `int("-5")` gives you `-5`.

### How can I allow only the digits `0` to `9`?

- **ASCII** is a small set of characters that includes English letters, digits `0` to `9`, punctuation and some control characters. Their numbers run from `0` to `127`.
- `isascii()` checks that every character belongs to that set. `isprintable()` returns `False` for text containing a tab, a newline or another non-printable character.

```python
print("ABC123".isascii())        # True
print("café".isascii())          # False
print("Hi\n".isprintable())      # False
print("Hi there".isprintable())  # True
```

- Among these string checks, only `isascii()` and `isprintable()` return `True` for `""`. The empty string contains no characters that violate either rule.
- Suppose a PIN must contain exactly four digits from `0` to `9`. Use `and` to require all three conditions. Keep the PIN as text so it keeps its leading zeros.

```python
pin = "0042"
valid = len(pin) == 4 and pin.isascii() and pin.isdecimal()
print(valid)  # True
print(pin)    # 0042
```

- `"42"` fails the length check. `"12A3"` fails the decimal check. `"௧௨௩௪"` has four decimal digits but falls outside ASCII.

### What does `"user_1".isidentifier()` check?

- An **identifier** is a name you give to a variable, function or class.
- In `user_1 = "Vikraman"`, `user_1` is the variable’s name. `"Vikraman"` is its value.
- In `"user_1".isidentifier()`, the quotes let you test the spelling of the name before you use it.

```python
user_1 = "Vikraman"
print(user_1)                   # Vikraman
print("user_1".isidentifier())  # True
```

- For names written with English letters, start with a letter or an underscore (`_`). After that you can use letters, digits and underscores.
- Python also accepts many letters from other languages.
- Spaces, hyphens and symbols such as `@` or `$` are invalid in a name.

```python
print("_name".isidentifier())      # True
print("firstName".isidentifier())  # True
print("1user".isidentifier())      # False
print("user name".isidentifier())  # False
print("user-name".isidentifier())  # False
print("user@123".isidentifier())   # False
print("123".isidentifier())        # False
```

### Why does `"class".isidentifier()` return `True`?

- A **keyword** is a word Python reserves for its own instructions. For example, `if` starts a condition and `class` starts a class definition.
- Both words pass the spelling check. Using either as a variable name raises `SyntaxError`, which means the code breaks a rule of Python’s grammar.
- `import keyword` makes Python’s keyword checker available. `keyword.iskeyword(name)` asks whether Python reserves that word.
- Use `not` to reverse the answer. We want a correctly formed name that Python hasn’t reserved as a keyword.

```python
import keyword

print("class".isidentifier())      # True
print(keyword.iskeyword("class"))  # True
print(keyword.iskeyword("if"))     # True
```

```python
import keyword

for name in ["user_1", "1user", "class"]:
    valid = name.isidentifier() and not keyword.iskeyword(name)
    print(name, valid)
```

**Output**

```text
user_1 True
1user False
class False
```

- `user_1` passes both checks. `1user` starts with a digit. `class` is a keyword.

## Formatting text and numbers

### How can I put a value inside a sentence?

- Put `f` before the opening quote to make an **f-string**. Inside the string, wrap a variable or calculation in braces (`{}`). Python puts the result there.

```python
name = "Vikraman"
lessons = 3
print(f"Hello, {name}!")              # Hello, Vikraman!
print(f"Next lesson: {lessons + 1}")  # Next lesson: 4
print(f"{{total}}")                   # {total}
```

- Double braces print actual braces. With single braces, Python would look up the value of `total`.

### Why does only one colon appear in the price?

```python
item = "Book"
price = 1250
print(f"{item}: ₹{price:,.2f}")  # Book: ₹1,250.00
```

- **Outside the braces**, Python prints the text exactly as you typed it. After `{item}`, the colon, space and rupee symbol give you `Book: ₹`.
- **Inside the braces**, the colon in `{price:,.2f}` separates the value (`price`) from the instructions for displaying it (`,.2f`). That colon never appears in the output.

**Where do the comma and zeros come from?**

```python
price = 1250

print(f"{price}")       # 1250
print(f"{price:,}")     # 1,250
print(f"{price:.2f}")   # 1250.00
print(f"{price:,.2f}")  # 1,250.00
print(price)            # 1250
```

- `,` groups digits in threes, starting from the right of the whole number.
- In `.2f`, the `f` displays a number in decimal form and `.2` asks for exactly two digits after the decimal point.
- Python adds zeros if there are too few digits and rounds if there are too many. The value stored in `price` stays the same.

```python
print(f"{1250:.2f}")      # 1250.00
print(f"{1250.5:.2f}")    # 1250.50
print(f"{1250.567:.2f}")  # 1250.57
```

### How does `0.875` become `87.5%`?

```python
print(f"{0.875:.1%}")  # 87.5%
```

- `0.875` is the value. The colon starts the formatting instructions.
- `%` tells Python to multiply the value by 100 for display and add a percent sign. Here, `0.875 × 100 = 87.5`.
- `.1` keeps one digit after the decimal point, so the result is `87.5%`.

**What happens if you change the number of decimal places?**

```python
print(f"{0.875:.0%}")  # 88%
print(f"{0.875:.1%}")  # 87.5%
print(f"{0.875:.2%}")  # 87.50%
print(f"{0.875:.3%}")  # 87.500%
```

- With `.0%`, Python rounds `87.5` to the whole number `88`. With `.2%`, it adds a zero to show two decimal places.
- **Use `.2f` for a decimal and `.2%` for a percentage.** Compare the same value below.

```python
print(f"{0.5:.2f}")  # 0.50
print(f"{0.5:.2%}")  # 50.00%
```

### How do I add zeros before a whole number?

- In `03d`, `d` means a whole number, `3` sets a minimum width of three characters and `0` fills empty positions on the left with zeros.

```python
print(f"{7:03d}")  # 007
```

### How do I align text in columns?

- **Width** is the minimum total number of characters. **Padding** means adding characters to fill the extra space. A smaller width leaves longer text intact.
- `ljust()` keeps the text on the left. `rjust()` keeps it on the right. `center()` places it in the middle. Here dots make the padding easy to see.

```python
print("AI".ljust(6, "."))   # AI....
print("AI".rjust(6, "."))   # ....AI
print("AI".center(6, "."))  # ..AI..
```

- In an f-string, use `<` for left, `>` for right and `^` for centre. The character before the alignment symbol fills the gaps.

```python
label = "AI"
print(f"{label:.<6}")  # AI....
print(f"{label:.>6}")  # ....AI
print(f"{label:.^6}")  # ..AI..
```

- You may also see `:6` or `:6s` in a report. Both reserve at least six character positions for the text. The optional `s` means string. The bars below show where the spaces end.

```python
label = "AI"
print(f"|{label:6}|")   # |AI    |
print(f"|{label:6s}|")  # |AI    |
```

### How does `zfill()` handle a sign?

- `zfill(5)` adds zeros on the left until the text is at least five characters long.
- A leading `+` or `-` stays at the front and takes up one position. The zeros go between the sign and the digits.

```python
print("42".zfill(5))     # 00042
print("-42".zfill(5))    # -0042
print("+42".zfill(5))    # +0042
print("12345".zfill(5))  # 12345
```

- `"42"` needs three zeros. `"-42"` already has three characters, so it needs only two.

### Does a tab always mean four spaces?

- `expandtabs(4)` replaces tabs with spaces. It places a stopping point every four positions and adds enough spaces to reach the next one.

```python
print("a\tb".expandtabs(4))    # a   b
print("abc\tb".expandtabs(4))  # abc b
```

- `a` takes one position, so the first tab adds three spaces. `abc` takes three, so the second tab adds just one.

### How does `format()` work?

- `format(value, rule)` returns a string using the rule you give it. For example, `.2f` gives you two decimal places.
- In `"Hi, {}!".format("Ana")`, the braces mark where Python inserts `"Ana"`.

```python
print(format(3.14159, ".2f"))   # 3.14
print("Hi, {}!".format("Ana"))  # Hi, Ana!
```

- Older code sometimes uses `%s` as the place where text goes. These two lines display the same message.

```python
name = "Ana"
print("Hi, %s" % name)  # Hi, Ana
print(f"Hi, {name}")    # Hi, Ana
```

### How can I spot unexpected spaces or newlines?

- In an f-string, `=` shows a variable’s name and its value. `!r` displays the value as `repr()` would, so you can see quotes and hidden characters.

```python
city = "Chennai\n"
print(f"{city=}")          # city='Chennai\n'
print(f"Input: {city!r}")  # Input: 'Chennai\n'
```
