---
description: >-
    Use when the user let you implement a Python project requirement
    or you generate temporary Python script for CLI Data Processing.
---

# Python Project Guidelines

## 🛠️ Environment
Use `uv` to manage the environment and dependencies for every Python project.
### Sync
Sync the project environment through following command
before adding some new dependencies, running the project scripts or adding new project scripts.
```sh
uv sync
```
#### Adding New Dependencies
```toml
dependencies = [
  "httpx",
]
```
#### Adding New Project Scripts
```toml
[project.scripts]
testcmd  = "test_project.cli:main"
```
### Run
Run project commands through `uv run` (e.g. `uv run python ...`)
Do NOT use a system Python interpreter or manually activated environment.
### Tests
Run tests through following command.
```sh
uv run python -m unittest
```

## 🎨 Format Styles
### Import Name Space
MUST using full name space when import builtin module or third-part module functions or members.
#### ✔️ Correct
```py
import time

time.sleep()
```
#### ❌ Incorrect
```py
from time import sleep

sleep()
```
#### Exceptions
* `typing` lib
```py
from typing import Dict
from typing import List
```
* `dataclasses` lib
```py
from dataclasses import dataclass
```
* `pathlib` lib
```py
from pathlib import Path
```
* `datetime` lib `datetime`, `timedelta` object fix
```py
from datetime import datetime as Datetime
from datetime import timedelta as Timedelta


Datetime(2026, 1, 1)
Timedelta(seconds=30)
```
### Import Module Order
1. Builtin Module
2. Third-part Module
3. Project Module

#### ✔️ Correct
```py
import functools
import itertools
import threading
import time
from pathlib import Path

import sqlalchemy
from sqlmodel import create_engine
from sqlmodel import Session

from jacko_py_template.datas import Job
from jacko_py_template.exceptions import DatabaseReadOnlyError
from jacko_py_template.types import UNSET
from jacko_py_template.other import get_fields_setted
```

## ✍️ Writing Styles
### Use Linux path style instead of Windows path style when using Pathlib
#### ✔️ Correct
```py
file = Path("DIR_1/file.txt")
```
#### ❌ Incorrect
```py
file = Path("DIR_1\\file.txt")
```

## 📝 Documentation
If you're unsure about an API or a requested feature, check the official documentation online.
* Python Official Document: `https://docs.python.org/3.14/library/index`

## 🔍 Checking
MUST use `pylance mcp server` first to check the symbol references
instead of CLI and search tools before generating code avoiding omission.
