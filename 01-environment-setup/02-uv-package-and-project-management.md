# uv for Python projects

**uv** is a Python package and project manager from Astral. It manages Python versions, virtual environments and the packages a project needs.

## Why use uv instead of pip?

pip installs packages. With uv, a single command such as `uv add requests` also records the dependency and updates the project’s lockfile. This lets anyone who clones the project install the same package versions.

For a new uv project, you can manage everything below without running pip or maintaining a separate `requirements.txt`.

## Create and run a project

Check the installed uv version with `uv --version`.

```bash
uv init --no-package --python 3.13 ai-text-summarizer
cd ai-text-summarizer
uv add requests
uv add --dev pytest
uv run main.py
```

The `--no-package` option gives you a starter script named `main.py`. The `--python 3.13` option selects Python 3.13.

- `uv add requests` adds a package the application uses to make HTTP requests.
- `uv add --dev pytest` adds a testing tool to the development dependencies.
- `uv run main.py` runs the script in the project’s virtual environment. uv creates the environment when needed, so you can skip manual activation.

## Understand the project files

| File or folder | Purpose | Commit to GitHub? |
|---|---|---|
| `pyproject.toml` | Lists the project’s dependencies and supported Python versions. | Yes |
| `uv.lock` | Records the exact versions uv selected, including packages required by other packages. | Yes |
| `.python-version` | Sets the default Python version for this project. | Yes |
| `.venv/` | Contains the local virtual environment and installed packages. | No |

For example, `requests>=2.32,<3` in `pyproject.toml` allows versions from 2.32 up to, but excluding, 3.0. The lockfile records the specific version uv chose.

## Manage dependencies

| Command | Purpose |
|---|---|
| `uv add "requests>=2.32,<3"` | Set the allowed version range for `requests`. |
| `uv remove requests` | Remove `requests` from the project’s dependencies. |
| `uv tree` | Show which packages depend on each other. |
| `uv run pytest` | Run the project’s tests. |
| `uv lock` | Update the list of selected package versions in `uv.lock`. |
| `uv sync` | Make the environment match the project’s dependencies, removing extra packages by default. |

**Locking selects versions. Syncing installs them.** uv normally handles both when you add a dependency. To upgrade one package within its allowed range, run the following commands.

```bash
uv lock --upgrade-package requests
uv sync
```

## Run the project after cloning it from GitHub

From the folder containing `pyproject.toml` and `uv.lock`, run the following commands.

```bash
uv sync --locked
uv run main.py
```

`uv sync --locked` installs the versions recorded in `uv.lock`. If the lockfile is missing or out of date, uv reports an error and leaves the lockfile unchanged.

## Manage Python versions

| Command | Purpose |
|---|---|
| `uv python list` | List installed and available Python versions. |
| `uv python install 3.13` | Install Python 3.13. |
| `uv python pin 3.13` | Set Python 3.13 as the project’s default in `.python-version`. |
