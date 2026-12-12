---
description: >-
    Use when you need to look up environment and project information or choose tools
    for local CLI data processing.
---

# CLI Data Processing

## 📋 Description
### 1. Tool preference
For local CLI data processing, prefer tools in this order:
Python via `uv run python` > Node.js via `pnpm` > shell scripting (`pwsh`, `bash`, or `zsh`).
### 2. Command Calling Format
Command MUST start with `uv run python`.
DONOT only start with `python`
#### ✔️ Correct
```sh
uv run python -c "xxx"
```
#### ❌ Incorrect
```sh
python -c "xxx"
```
### 3. Applicable tasks
Apply this preference to tasks such as filtering, transforming, aggregating, or parsing
text, JSON, CSV, logs, and batches of files.
### 4. Python Script writing guidelines
Refer to instructions `Python Project Guidelines.instructions`
### 5. Libraries
The standard library is sufficient for most tasks.
For specialized tasks, use a well-established library when it is a better fit,
such as `Pillow` for image processing or `httpx` for HTTP requests.
### 6. Multi-line Script Format
Use the syntax for your shell to pipe a multi-line script to `uv run python -`.
#### Windows PowerShell
```pwsh
@'
import json

data = {"status": "ok"}
print(json.dumps(data))
'@ | uv run python -
```
#### Linux Shell
```sh
uv run python - <<'PY'
import json

data = {"status": "ok"}
print(json.dumps(data))
PY
```

## 🛠️ Environment
### Python
Prefer Python `3.14` by default.
Use `3.13` or `3.12` only when a required third-party library is not supported with `3.14`.
* Interpreters: `3.12`, `3.13`, `3.14`
* Package Manager: `uv`

### Front-end
* Runtime: `node`
* Package Manager: `pnpm`

## 💡 Few-Shot
Filter `orders.csv` (with a `status` column) to keep only paid orders.
### Windows Powershell
```pwsh
@'
import csv

table = [
    row
    for row in csv.DictReader(open('orders.csv'))
    if row['status'] == 'paid'
] 
print(table)
'@ | uv run --python 3.14 python -
```
### Linux Shell
```sh
uv run --python 3.14 python - <<'PY'
import csv

table = [
    row
    for row in csv.DictReader(open('orders.csv'))
    if row['status'] == 'paid'
]
print(table)
PY
```
