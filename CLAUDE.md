# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and similar tools) working in this repository.

## Project Overview

This is a **sanity test project** for verifying Claude Code and GitHub integration end-to-end. It is an intentionally minimal Python codebase — a simple four-operation calculator — that validates the full workflow: code generation, unit testing, committing, and pushing via GitHub.

## Repository Structure

```
claude-sb/
├── calculator.py       # Core business logic — four pure calculator functions
├── main.py             # Entry point / demo script
├── test_calculator.py  # pytest unit tests, co-located with source
├── .gitignore          # Ignores Python bytecode and pytest cache
└── README.md           # User-facing documentation
```

No `src/` layout, no subdirectories, no build system. Everything lives flat at the root.

## Development Commands

```bash
# Run the full test suite
python -m pytest test_calculator.py -v

# Run the demo
python main.py
```

There is no `requirements.txt` or `pyproject.toml`. The only external dependency is `pytest`, which is assumed to be installed in the environment.

## Code Conventions

### Language and Style
- **Python 3** only
- `snake_case` for all function and variable names
- lowercase with underscores for file names (`calculator.py`, `test_calculator.py`)
- No classes or OOP — the codebase uses **pure functions** only
- No type annotations on existing functions; do not add them unless asked

### Imports
- Use **selective imports**, never wildcard imports:
  ```python
  # correct
  from calculator import add, subtract, multiply, divide

  # incorrect
  from calculator import *
  ```
- Standard library and third-party imports go before local imports

### Functions
- Keep functions small and single-purpose
- Validate inputs **before** performing the operation (not inside try/except):
  ```python
  def divide(a, b):
      if b == 0:
          raise ValueError("Cannot divide by zero")
      return a / b
  ```
- Raise `ValueError` with a descriptive message for invalid inputs
- Do not add try/except at the function level; let errors propagate to callers

### Files
- Tests live in the **same directory** as the source file they test (`test_calculator.py` next to `calculator.py`)
- `main.py` is the only entry point; guard demo code with `if __name__ == "__main__":`

## Testing Patterns

- Framework: **pytest**
- Test file naming: `test_<module>.py`
- Test function naming: `test_<function_name>()` or `test_<function_name>_<scenario>()`
- Multiple assertions per test function are fine for related cases:
  ```python
  def test_add():
      assert add(2, 3) == 5
      assert add(-1, 1) == 0
      assert add(0, 0) == 0
  ```
- Test exceptions with `pytest.raises()`, always include `match=` to pin the message:
  ```python
  def test_divide_by_zero():
      with pytest.raises(ValueError, match="Cannot divide by zero"):
          divide(5, 0)
  ```
- Run tests with verbose flag to see individual test names: `python -m pytest test_calculator.py -v`

## Git Conventions

### Commit Messages
- Subject line uses **imperative mood** ("Add", "Fix", "Update", not "Added" or "Adds")
- Subject is concise (under 72 characters)
- Optional body provides extended context after a blank line
- Each commit body ends with the Claude AI session URL for traceability:
  ```
  Add .gitignore to exclude Python bytecode and cache files

  https://claude.ai/code/session_<id>
  ```

### Branch Naming
- AI-driven feature branches follow: `claude/<description>-<session-id>`
- Example: `claude/add-claude-documentation-9KrNr`

### .gitignore
The following are excluded from version control:
- `__pycache__/` — Python bytecode cache directories
- `*.pyc`, `*.pyo` — compiled Python files
- `.pytest_cache/` — pytest run cache

## Public API Reference

`calculator.py` exports four functions:

| Function | Signature | Returns | Raises |
|---|---|---|---|
| `add` | `add(a, b)` | `a + b` | — |
| `subtract` | `subtract(a, b)` | `a - b` | — |
| `multiply` | `multiply(a, b)` | `a * b` | — |
| `divide` | `divide(a, b)` | `a / b` (float) | `ValueError` if `b == 0` |

## Key Constraints for AI Assistants

- **Do not add abstractions for single-use operations.** The calculator functions are intentionally minimal.
- **Do not introduce classes** unless the task clearly requires stateful objects.
- **Do not add a `requirements.txt` or `pyproject.toml`** unless the task requires a new dependency.
- **Do not move test files** into a separate `tests/` directory — keep them co-located.
- **Always append the Claude session URL** to commit message bodies for audit traceability.
- **Only push to the branch specified in the task** — never push to `master` without explicit instruction.
