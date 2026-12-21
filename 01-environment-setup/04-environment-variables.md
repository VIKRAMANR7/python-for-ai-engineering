# Environment variables and .env files in Python

An **environment variable** is a named value a program can read, such as an API key or a timeout. A **`.env` file** stores these settings in plain text so you can change them without editing your Python code.

## Keep secrets out of GitHub

Add these rules to `.gitignore` before saving any passwords or API keys.

```gitignore
.env
.env.*
!.env.example
```

Git ignores `.env` and files such as `.env.local`. The `!` makes an exception for `.env.example`, a template you can share.

You can use Toptal’s gitignore.io generator to create a starter `.gitignore` for Python and macOS.

## Install python-dotenv

In a uv project, run `uv add python-dotenv`. If you use pip in an activated virtual environment, run `python -m pip install python-dotenv` instead.

## Create the .env file

Save `.env` beside `main.py`. Write one `NAME=value` pair per line.

```dotenv
OPENAI_API_KEY=demo-key
APP_MODE=development
TIMEOUT_SECONDS=30
DEBUG=false

DISPLAY_NAME="Vikram Rajan"
APP_USERNAME=vikram.rajan
EMAIL=${APP_USERNAME}@example.com
```

## Read the values in Python

In `main.py`, call `load_dotenv()` to load the settings, then use `os.getenv()` to read each value by its exact name.

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.getenv("OPENAI_API_KEY", "")
if not api_key.strip():
    raise ValueError("OPENAI_API_KEY is missing or empty")

print("API key is configured")
print(os.getenv("EMAIL"))
```

**Output**

```text
API key is configured
vikram.rajan@example.com
```

The code checks that the key contains more than spaces without printing it. This is especially useful in Jupyter, where outputs can be saved.

## Spaces and comments

| Entry in `.env` | Value Python reads |
|---|---|
| `APP_MODE = development` | `development` |
| `DISPLAY_NAME=Vikram Rajan` | `Vikram Rajan` |
| `LABEL=demo # local test` | `demo` |
| `PASSWORD='demo # 42'` | `demo # 42` |

Spaces around `=` are allowed. Use `NAME=value` for consistency. Quote a value if it contains `#` or if spaces at the beginning or end matter.

## Single quotes and double quotes

For ordinary text, `'Vikram'` and `"Vikram"` both give you `Vikram`. If the text contains a quote, use the other kind around it.

```dotenv
TITLE="Vikram's notes"
MESSAGE='He said "Hello"'
```

The difference is easier to see with `\n`. Add these lines to `.env`.

```dotenv
SINGLE='Hello\nVikram'
DOUBLE="Hello\nVikram"
```

After loading the file, print both values.

```python
print(os.getenv("SINGLE"))
print(os.getenv("DOUBLE"))
```

**Output**

```text
Hello\nVikram
Hello
Vikram
```

- **Single quotes** keep the backslash and the letter `n` together. Use them when a password contains those two characters.
- **Double quotes** turn `\n` into a new line. That’s why the second message takes up two lines.

## Variable expansion

Use `${NAME}` to reuse a value defined earlier in the file.

```dotenv
APP_USERNAME=vikram.rajan
EMAIL=${APP_USERNAME}@example.com
```

`EMAIL` becomes `vikram.rajan@example.com`. The shorter form `$APP_USERNAME` stays as written.

In `python-dotenv`, `${NAME}` expands even inside single quotes. If a password must contain that exact text, use `load_dotenv(interpolate=False)`. This turns off expansion for the whole file, so write the full email address too.

## Missing and empty values

**Missing** means there is no entry for the name. **Empty** means the entry exists, but nothing follows the `=` sign.

Suppose you want to greet someone as `Guest` when their name is missing.

```python
name = os.getenv("GUEST_NAME", "Guest")
print(f"Hello, {name}!")
```

Assume `GUEST_NAME` is unset in your terminal. Run the script again after each change to `.env`.

| Entry in `.env` | Value of `name` | Output |
|---|---|---|
| No `GUEST_NAME` line | `"Guest"` | `Hello, Guest!` |
| `GUEST_NAME=` | `""` | `Hello, !` |
| `GUEST_NAME=Vikram` | `"Vikram"` | `Hello, Vikram!` |

Python uses the default `"Guest"` only when it cannot find `GUEST_NAME`. In the second row, it finds an empty string (`""`), so the greeting has a blank space where the name should be.

To use `Guest` for **both missing and empty names**, write this instead.

```python
name = os.getenv("GUEST_NAME") or "Guest"
```

Without a default, `os.getenv()` returns `None` for a missing name and `""` for an empty one. In both cases, `or` chooses `"Guest"`.

## Numbers and Booleans

Environment variables are strings. Convert them before using them in calculations or conditions.

```python
timeout = int(os.getenv("TIMEOUT_SECONDS", "30"))
debug = os.getenv("DEBUG", "false").strip().lower() == "true"
```

`bool("false")` returns `True` because the string contains characters. Comparing the text with `"true"` gives the intended result.

## When to use override=True

Suppose your terminal sets `APP_MODE=production` and your `.env` file contains `APP_MODE=development`.

| Python call | Result | Why |
|---|---|---|
| `load_dotenv()` | `production` | The existing value takes priority. |
| `load_dotenv(override=True)` | `development` | The file takes priority. |

In Jupyter, use `load_dotenv(override=True)` to reload changed values from `.env`. Then rerun the cells that read those values.

## Share your project safely

Commit `main.py`, `.gitignore` and a `.env.example` template with blank secrets.

```dotenv
OPENAI_API_KEY=
APP_MODE=development
TIMEOUT_SECONDS=30
DEBUG=false
DISPLAY_NAME="Your Name"
APP_USERNAME=demo
EMAIL=${APP_USERNAME}@example.com
```

Anyone cloning the project can copy `.env.example` to `.env` and fill in their own values.

If Git already tracks `.env`, run `git rm --cached .env` and commit the change. This keeps your local file. Earlier commits still contain it.

**If a key or password was exposed, revoke or change it immediately.**
