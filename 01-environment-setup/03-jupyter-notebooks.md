# Jupyter notebooks and interactive Python in VS Code

A **Jupyter notebook** (`.ipynb`) lets you write Python code, run it in small sections called **cells** and see the results below each cell. You can also add notes, headings and explanations alongside your code.

In VS Code, you can also run parts of a regular Python file (`.py`) and see the results in a separate **Interactive Window**.

Both approaches are useful for AI projects. You can load a dataset once, inspect a few rows and try different ways to clean the data without loading it again each time.

## Set up the Python kernel

A **kernel** is the running process that executes your code and remembers your variables, functions and imports. The `ipykernel` package lets Jupyter use Python as a kernel.

Install the **Python** and **Jupyter** extensions in VS Code. From your uv project folder, run the following command once.

```bash
uv add --dev ipykernel
```

The `--dev` option records `ipykernel` as a development tool. If you already use a manually activated virtual environment with pip, the equivalent installation command is `python -m pip install ipykernel`. Use one method.

Create or open a `.ipynb` file in VS Code. Choose **Select Kernel** and pick your project’s virtual environment. If it isn’t listed, look under **Select Another Kernel → Python Environments**.

To check which Python installation the notebook is using, run this in a code cell.

```python
import sys
print(sys.executable)
```

The path should point to Python inside your project’s virtual environment.

## Work with notebook cells

| Cell type | Purpose |
|---|---|
| Code | Run Python and display results, tables or charts. |
| Markdown | Write headings, explanations and observations. |

Use **+ Code** or **+ Markdown** to add a cell. Press `Shift + Enter` to run the current code cell or display a formatted Markdown cell and move on. Use `Ctrl + Enter` to run a cell and stay on it.

## Try an example in three cells

Suppose you measured how long an AI application took to respond to three requests. Each time is in milliseconds.

**Cell 1 — Store the response times**

```python
response_times = [120, 180, 150]
```

**Cell 2 — Calculate the average**

```python
average = sum(response_times) / len(response_times)
```

**Cell 3 — Display the result**

```python
print(f"Average response time: {average} ms")
```

**Output**

```text
Average response time: 150.0 ms
```

Now change `150` to `300` in Cell 1. Run Cell 1 and then Cell 3, skipping Cell 2.

The result still shows `150.0 ms`. Cell 1 updated the list, but `average` still holds the value calculated earlier. Run Cell 2 and then Cell 3 to see `200.0 ms`.

**Changing a value does not automatically rerun the cells that use it.**

## Run a Python file interactively

In a `.py` file, use `# %%` to mark the beginning of each cell. VS Code displays **Run Cell** above each section and shows the results in the Interactive Window.

```python
# %%
response_times = [120, 180, 150]

# %%
average = sum(response_times) / len(response_times)

# %%
print(f"Average response time: {average} ms")
```

When you run the entire file as a Python script, Python treats each `# %%` line as a comment.

To run just a selection, open VS Code Settings, search for `jupyter.interactiveWindow.textEditor.executeSelection` and enable it. Select the lines you want to run and press `Shift + Enter`. With this setting turned off, the selection may run in the Python terminal instead.

## Check the notebook before sharing it on GitHub

| Action | What happens |
|---|---|
| Clear All Outputs | Removes displayed results. Variables stay in memory. |
| Restart Kernel | Clears variables, functions and imports from memory. Saved code and notes remain. |
| Run All | Runs the notebook from top to bottom using the current kernel. |

A saved notebook can show old results even after the kernel has stopped. Before committing it, **restart the kernel, run all cells in order and save the notebook**. This helps catch missing imports and variables that existed only in an earlier session.
