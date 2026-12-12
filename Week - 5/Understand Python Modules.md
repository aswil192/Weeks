Modules, packages, and virtual environments organize Python code across files, bring in third-party libraries cleanly, and keep project dependencies isolated from one another.

The diagrams below illustrate package operations (`Pip List`, `Pip Install`, `Pip Freeze`), how virtual environments link to a base Python interpreter while keeping local `site-packages` separated from global packages, and how separate project environments hold distinct library versions.

![Pasted image 20261212162340.jpg](extra/Pasted%20image%2020261212162340.jpg)

---
## 1. Importing Modules

A **module** is any `.py` file containing functions, classes, or variables that you can load into another script. Python includes a rich **standard library** (such as `math`, `json`, `pathlib`, and `datetime`) ready to import without extra installation:

- `import math` imports the module name; access members using dot notation (`math.sqrt(25)`).

- `from math import sqrt, pi` brings specific names directly into the current namespace (`sqrt(25)`).

- `import datetime as dt` gives a module or symbol a shorter alias (`dt.date.today()`).

- Avoid `from module import *` in application code because wildcard imports can overwrite existing names and hide where symbols come from.

```python
import json
from pathlib import Path
import datetime as dt

today = dt.date.today().isoformat()
config_path = Path("settings.json")
```

---
## 2. Creating Modules

Any `.py` file you write is a module. Grouping related functions into a moduleâ€”and organizing related modules inside a directory (a **package**) with an `__init__.py` fileâ€”keeps large programs modular and easy to test.

Use the `if __name__ == "__main__":` guard so demo or CLI code runs only when executing the file directly as a script, not when another module imports it:

```python
# math_utils.py
def area_circle(radius):
    if radius < 0:
        raise ValueError("Radius cannot be negative")
    return 3.14159265 * radius * radius


def format_currency(amount, symbol="$"):
    return f"{symbol}{amount:,.2f}"


if __name__ == "__main__":
    # Runs only when executing `python math_utils.py` directly
    print(format_currency(area_circle(3)))
```
In another file in the same project directory, import and reuse those functions:
```python
# app.py
from math_utils import area_circle, format_currency

print(format_currency(area_circle(5)))
```

---
## 3. Package Management

Third-party libraries live on repositories such as **PyPI** (Python Package Index) and are installed and managed using `pip` (invoked via `python -m pip` so it targets the exact interpreter running your code):

|**Command**|**Purpose**|
|---|---|
|`python -m pip install requests`|Install a package (or pin a version: `requests==2.32.3`)|
|`python -m pip install --upgrade requests`|Upgrade an installed package to a newer version|
|`python -m pip list`|List installed packages and their versions|
|`python -m pip show requests`|Show metadata, version, location, and dependencies|
|`python -m pip uninstall requests`|Remove an installed package|
|`python -m pip freeze > requirements.txt`|Export exact installed versions to a requirements file|
|`python -m pip install -r requirements.txt`|Install dependencies listed in `requirements.txt`|

---
## 4. Virtual Environments

A **virtual environment** is an isolated Python environment with its own `site-packages` directory and interpreter links, separate from the global system Python installation. It prevents version conflicts when Project A needs one library version and Project B needs another.

![Pasted image 20261212162840.png](extra/Pasted%20image%2020261212162840.png)

Create one inside your project folder using Python's built-in `venv` module, activate it in your shell, install packages, and deactivate when finished:

```zsh
# 1. Create a virtual environment named .venv
python -m venv .venv

# 2. Activate it (macOS / Linux)
source .venv/bin/activate

# 2. Activate it (Windows PowerShell)
.venv\Scripts\Activate.ps1

# 3. Install dependencies inside the active environment
python -m pip install requests

# 4. Leave the environment when done
deactivate
```

