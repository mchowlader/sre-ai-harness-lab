# Day 01 — Python Basics, Live API Calls (`httpx`) & Data Validation (`Pydantic`)

- **Status:** Completed (2026-12-29)
- **Goal:** Run Python 3.12 in a free cloud workspace (`uv`), understand core syntax (`list`, `dict`, type hints, indentation), call a live API with `httpx`, and validate JSON data strictly with `Pydantic v2`.

---

## 0. Cloud Setup — How Codespaces Installs Python & Packages

You do **not** need to install Python or libraries on your local PC. Everything runs inside **GitHub Codespaces** (free tier: 120 core-hours/month).

### How to Launch Codespaces
1. Open the repository on GitHub and switch to the **`dev`** branch.
2. Click the green **`<> Code`** button -> **`Codespaces`** tab -> **`Create codespace on dev`** (or click an existing stopped Codespace to resume it).
3. Wait ~30–60 seconds for VS Code to open in your browser.

### How Python, `uv`, `httpx` & `pydantic` Get Installed Automatically
Two files in this repository handle the entire setup for you:
1. **[`.devcontainer/devcontainer.json`](../../../.devcontainer/devcontainer.json)** tells GitHub Codespaces to:
   - Start a Linux container with **Python 3.12** pre-installed.
   - Install **`uv`** (the Python package manager).
   - Automatically run **`uv sync`** when the container is created.
2. **[`pyproject.toml`](../../../pyproject.toml)** lists the project's required libraries (`httpx`, `pydantic`, `pytest`, `ruff`). When `uv sync` runs, it reads `pyproject.toml` and installs all of them into an isolated **`.venv/`** folder inside the cloud container.

```text
Open Codespace ──► .devcontainer/devcontainer.json (Python 3.12 + uv)
                            │
                            ▼ runs `uv sync`
                     pyproject.toml (httpx, pydantic) ──► installs into .venv/
```

*(If you ever want to install a new package manually later, run `uv add <package-name>` in the Codespaces terminal—never install globally on your local PC.)*

---

## 1. Core Concepts

### Essential Tools & Primitives
- **`uv` + `pyproject.toml`:** Fast Python package and environment manager. `uv sync` installs dependencies into `.venv/`, and `uv run python <file>.py` runs code using those isolated packages.
- **`list[str]` & `dict[str, Any]`:** Lists store ordered items (like log lines); dictionaries store `key: value` pairs (the exact structure of JSON).
- **Indentation Matters:** Python does not use `{ }` curly braces to open or close blocks. A 4-space indent enters a `def` or `class` block; removing the indent closes it.
- **Type Hints vs. Runtime Validation:** Writing `id: int` in Python is only a hint for editors/linters—Python does **not** enforce it at runtime. In AI systems, we pair type hints with **`Pydantic v2`** (`BaseModel`) to strictly validate untrusted JSON at runtime.

### `httpx` + `Pydantic v2` Flow
```text
[External API / LLM] ──(httpx.get / post)──► Raw JSON dict ──(Model.model_validate)──► Safe Typed Object
                                                                       │
                                                                 (If invalid)
                                                                       ▼
                                                            ValidationError (exact field + reason)
```

---

## 2. Hands-On Practice (GitHub Codespaces)

### Exercise 1: Verify Cloud Environment
```bash
uv --version && uv run python --version
uv run python -c "import httpx, pydantic; print('httpx:', httpx.__version__, '| pydantic:', pydantic.__version__)"
```
Observed output: `uv 0.13.12`, `Python 3.12.11`, `httpx: 0.29.0`, `pydantic: 2.14.4`.

### Exercise 2: Typed Function & List Comprehension
```python
from typing import Any

def filter_errors(logs: list[str]) -> dict[str, Any]:
    errors = [line for line in logs if "ERROR" in line]
    return {"total": len(logs), "error_count": len(errors), "errors": errors}

print(filter_errors(["INFO ok", "ERROR db timeout", "ERROR 503"]))
```
Output: `{'total': 3, 'error_count': 2, 'errors': ['ERROR db timeout', 'ERROR 503']}`

### Exercise 3: Live API Call (`httpx`) + Strict Validation (`Pydantic v2`)
```python
import httpx
from pydantic import BaseModel

class Todo(BaseModel):
    id: int
    title: str
    completed: bool

response = httpx.get("https://jsonplaceholder.typicode.com/todos/1")
raw_json = response.json()

todo = Todo.model_validate(raw_json)
print("HTTP Status:", response.status_code)
print("Typed Object:", todo.id, "|", todo.title, "|", todo.completed)
```
Output: `HTTP Status: 200` and `Typed Object: 1 | delectus aut autem | False`.

### Exercise 4: Catching Invalid Data (`ValidationError`)
Setting `raw_json["id"] = "not-a-number"` before `Todo.model_validate(raw_json)` immediately raises:
```text
ValidationError: 1 validation error for Todo
id
  Input should be a valid integer, unable to parse string as an integer [type=int_parsing, input_value='not-a-number', input_type=str]
```

---

## 3. Key Takeaways
- Always define data contracts by inheriting `BaseModel` and validate incoming data with `Model.model_validate(dict_data)` (or `Model.model_validate_json(json_str)`).
- Keep code outside a `class` block unindented (0 spaces), otherwise Python treats it as still inside the class definition.
- Stop your GitHub Codespace when finished (`Codespaces -> Stop Current Codespace`) to save free monthly hours while preserving your files.
