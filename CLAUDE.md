# CLAUDE.md

This file provides context and conventions for AI assistants (e.g., Claude Code) working in this repository.

## Project Overview

A minimal Python project used to verify end-to-end Claude Code + GitHub integration. It implements a simple four-operation calculator module with unit tests and a demo entry point.

## Repository Structure

```
claude-sb/
├── calculator.py       # Core module: add, subtract, multiply, divide
├── main.py             # Demo entry point — imports and exercises calculator.py
├── test_calculator.py  # pytest test suite for calculator.py
├── README.md           # Human-facing project overview
├── .gitignore          # Excludes __pycache__/, *.pyc, *.pyo, .pytest_cache/
└── CLAUDE.md           # This file
```

## Key Conventions

- **Language**: Python 3 (no third-party runtime dependencies; `pytest` is the only dev dependency).
- **Module layout**: Business logic lives in `calculator.py`. `main.py` is a thin demo script — do not put reusable logic there.
- **Error handling**: `divide()` raises `ValueError` on division by zero. Follow the same pattern for any new operations that have invalid inputs.
- **No type annotations or docstrings** are present in the existing code — do not add them unless explicitly requested.

## Development Workflows

### Run the demo
```bash
python main.py
```

### Run tests
```bash
python -m pytest test_calculator.py -v
```

### Run tests (short output)
```bash
python -m pytest test_calculator.py
```

All tests must pass before committing.

## Testing Conventions

- Tests are written with `pytest` (no `unittest.TestCase` classes).
- Each public function in `calculator.py` has a corresponding `test_<function>()` function in `test_calculator.py`.
- Edge cases (zero, negatives) and expected exceptions (`pytest.raises`) are covered per function.
- When adding a new function to `calculator.py`, add a matching test function that covers at minimum: a normal case, a negative-input case (where applicable), and any error path.

## Git Conventions

- Commit messages are short imperative sentences (e.g., `Add .gitignore to exclude Python bytecode and cache files`).
- Feature/fix work is done on `claude/` prefixed branches.
- Do not push directly to `master`.

## What to Avoid

- Do not add external dependencies without discussion.
- Do not create extra files (config, packaging, CI) unless explicitly requested.
- Do not refactor working code unless the task specifically asks for it.
