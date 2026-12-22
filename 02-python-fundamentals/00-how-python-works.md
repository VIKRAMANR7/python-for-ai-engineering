# What is Python and how does it work?

**Python** is a high-level, general-purpose programming language. You can use it to automate tasks, build websites and games, analyse data and develop AI applications.

## Why learn Python?

- **Readable code.** Python lets you express many common tasks in just a few lines.
- **Large community.** Developers share tutorials, blog posts, reusable code and projects you can study.
- **AI tools.** Python has libraries for preparing data, training models and building applications such as chatbots and image generators. Engineers also use Python to test driving software in simulators.

AI systems often use several languages. For example, you can train a model in Python with PyTorch while C++ code handles many of the calculations.

## From everyday language to Python

A **program** is a set of instructions for a computer. In English or Tamil, you can phrase the same request in many ways. A programming language has precise rules for writing instructions. These rules are called **syntax**.

Here’s how to say “Add five and five and show me the result” in Python.

```python
print(5 + 5)
```

**Output**

```text
10
```

`5 + 5` is an **expression** that produces a value. `print()` displays that value. It is a **built-in function**, which means you can use it immediately.

In a script, `5 + 5` alone produces no visible output. Jupyter usually displays the value of the last expression in a cell automatically.

## What does high-level mean?

A high-level language hides many details of how the computer’s processor (CPU) works.

| Language | How it expresses an instruction |
|---|---|
| High-level languages | In Python or JavaScript, you can write `5 + 5` without specifying where the CPU stores the numbers. |
| Assembly language (low-level) | You use short names such as `ADD` for processor instructions. An assembler translates them into machine code. |
| Machine language | The CPU directly executes instructions encoded as patterns of `0`s and `1`s. |

C is a high-level language compared with assembly, but it gives you more direct control over memory than Python does.

## How does Python run your code?

The code you write is **source code**. Save the example above as `addition.py`. This file is a **script**, a program you can run from the terminal.

```bash
python3 addition.py
```

This command starts the **Python interpreter**, the software that runs your code. **CPython**, the most widely used Python interpreter, handles three steps.

1. **Check syntax.** A missing closing parenthesis causes a `SyntaxError` before the script runs.
2. **Compile.** The compiler translates the source code into **bytecode**, instructions for Python’s virtual machine.
3. **Execute.** The **Python virtual machine** is the part of the interpreter that runs the bytecode. The CPU executes the interpreter’s machine code, and the program displays `10`.

**Is Python compiled or interpreted?** CPython does both. It compiles source code into bytecode and then interprets that bytecode.

## How do libraries and modules work?

A **library** is a collection of reusable code. A **module** is a unit of code you can bring into a program with `import`.

Python’s **standard library** includes the `math` module.

```python
import math

print(math.sqrt(100))
```

**Output**

```text
10.0
```

To calculate the square root, we import `math` and call `math.sqrt()`. It returns a floating-point number (`float`), so the result appears as `10.0`.

### What is a `.pyc` file?

When you import a Python module, CPython may save its bytecode in a `.pyc` file inside `__pycache__`. This saved copy lets Python skip recompiling the module if it is still valid.

When you run `python3 addition.py` directly, CPython creates the script’s bytecode in memory without saving a `.pyc` file for it.
