# Python virtual environments and pip

A **virtual environment** keeps a Python project’s installed packages separate from those of other projects. This lets different projects use different versions of the same package without conflicts.

## Create and activate an environment

Run these commands from the project folder.

| Command | Purpose |
|---|---|
| `python3 --version` | Check which Python version will create the environment. |
| `python3 -m venv venv` | Create the environment in a folder named `venv`. |
| `source venv/bin/activate` | Activate the environment in the current terminal (Bash or Zsh). |
| `command -v python` | Check which Python will run. The path should end in `venv/bin/python`. |
| `python -m pip --version` | Check pip’s version and installation path. |

In `python3 -m venv venv`, `-m venv` runs Python’s built-in virtual environment module. The final `venv` is the folder name. If you name it `.venv`, activate it with `source .venv/bin/activate`.

**Create the environment once.** When you return to the project in a new terminal, activate the existing environment.

## Manage packages with pip

**pip** installs Python packages from the Python Package Index (PyPI) by default. Using `python -m pip` runs pip with the Python interpreter selected in your terminal.

| Command | Purpose |
|---|---|
| `python -m pip install requests` | Install `requests` and the packages it needs. |
| `python -m pip list` | List installed packages and their versions. |
| `python -m pip show requests` | Show the version, installation location and dependencies of `requests`. |
| `python -m pip list --outdated` | Find packages with newer versions available. |
| `python -m pip install --upgrade requests` | Upgrade `requests`. |
| `python -m pip uninstall requests` | Remove `requests`. |
| `python -m pip check` | Check for missing or incompatible dependencies. |

A **dependency** is a package another program needs to work. For example, installing `requests` also installs `urllib3` if a suitable version is missing.

## Specify a package version

| Command | Versions allowed |
|---|---|
| `python -m pip install "requests==2.34.2"` | Exactly 2.34.2 |
| `python -m pip install "requests>=2.34.0"` | 2.34.0 or later |
| `python -m pip install "requests~=2.34.0"` | 2.34.0 or later within the 2.34 series |

Quote version rules in the terminal because the shell can interpret `>` as output redirection. In `requirements.txt`, write the rule without quotes.

## Save and restore dependencies

Save the installed package versions in a file you can share with the project.

```bash
python -m pip freeze > requirements.txt
```

**`>` overwrites an existing file.** Use `python -m pip freeze` to preview the list before saving it.

To install the packages listed in an existing requirements file, activate the target environment and run the following command.

```bash
python -m pip install -r requirements.txt
```

`-r` tells pip to read the package requirements from the file. Commit `requirements.txt` to GitHub and add the environment folder, such as `venv/`, to `.gitignore`.

## Deactivate the environment

```bash
deactivate
```

This ends activation in the current terminal. The environment and its installed packages remain available for reuse.
