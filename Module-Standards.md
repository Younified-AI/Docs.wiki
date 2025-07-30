## Module Standards
Establishing clear standards, conventions, and workflows ensures consistency, maintainability, collaboration, and scalability across your Python projects on GitHub. Below is a comprehensive guide covering coding standards, repository structure, Git practices, and development workflow that your team can follow.

### 1. Python Coding Standards & Conventions
**PEP 8 – Style Guide for Python Code** 

Adhere to PEP 8  as the baseline. Use tools to enforce it. 

*    Use **4 spaces** per indentation level.
*    Limit lines to **79 characters** (or 88 if using [black](black)).
*    Use **snake_case** for functions, variables, and file names.
*    Use **PascalCase** for classes.
*    Use **UPPER_CASE** for constants.
*    Avoid wildcard imports  [from module import *](from)  .
*    Write docstrings for modules, classes, methods, and functions (use [Google Style](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings)  or [Sphinx](https://www.sphinx-doc.org/en/master/usage/extensions/napoleon.html) ).

**Use Code Formatting Tools**

Automate formatting to reduce debates. 

*    [Black ](https://github.com/psf/black) – Opinionated code formatter (no configuration needed).
*    [isort ](https://pycqa.github.io/isort/) – Sorts imports.
*    [flake8 ](https://flake8.pycqa.org/?spm=a2ty_o01.29997173.0.0.737bc921h93PlP) or [ruff ](https://github.com/astral-sh/ruff) – Linting (faster than flake8).
     

Example pre-commit config ([.pre-commit-config.yaml](pre)):
```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.12.1
    hooks:
      - id: black
  - repo: https://github.com/pycqa/isort
    rev: 5.12.0
    hooks:
      - id: isort
  - repo: https://github.com/astral-sh/ruff
    rev: v0.4.3
    hooks:
      - id: ruff
```
Install with:
```bash
pip install pre-commit black isort ruff
pre-commit install
```
### 2. Project & Module Structure**

Standardized layout improves discoverability. 
```bash
project-name/
├── src/
│   └── mypackage/
│       ├── __init__.py
│       ├── module_a.py
│       ├── module_b.py
│       └── utils/
│           ├── __init__.py
│           └── helpers.py
├── tests/
│   ├── __init__.py
│   ├── test_module_a.py
│   └── test_module_b.py
├── docs/
├── .github/
│   └── workflows/
│       └── ci.yml
├── .pre-commit-config.yaml
├── pyproject.toml  # or setup.py / setup.cfg
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```
**Notes:**

*    Place source code under `src/` to avoid import issues.
*    Use `__init__.py `to expose public API (e.g., [from .module_a import MyClass](from) ).
*    Keep tests in `tests/` mirroring package structure.
     
### 3. Python Best Practices in Code 
 **Type Hints (PEP 484)**

Use type hints for better readability and tooling support. 
```python
from typing import List, Dict

def process_items(items: List[str]) -> Dict[str, int]:
    return {item: len(item) for item in items} 
```
Enable `mypy` in CI for static analysis. 
**Use Context Managers** 
```python
with open("file.txt") as f:
    data = f.read()
```
**Write Pure Functions When Possible**

   Avoid side effects; make functions predictable. 

**Avoid Global State**:

   Prefer dependency injection or configuration objects. 
### 4. Testing Standards 
✅ **Use** `pytest` 

*   Write tests in `tests/`.
*   Name test files `test_*.py`.
*   Use descriptive function names: `test_calculate_total_with_discount()`.
     

Example: 
```python
def test_add_numbers():
    assert add(2, 3) == 5
```# 
 
✅ **Test Coverage** 

Use `pytest-cov` and aim for ≥80% coverage. 
```bash
pytest --cov=mypackage tests/
``` 
 
✅ **Mock External Dependencies** 

Use `unittest.mock` or `pytest-mock` for I/O, APIs, DBs. 
 
### 5. Git & GitHub Workflow 
✅ **Branching Strategy (GitHub Flow)** 

*  Main branch: Always deployable (`main` or `mainline`).
*  Feature branches: `feature/login-flow`, `bugfix/user-auth`, etc.
*  Pull Requests (PRs): Required for merging into `main`.
     

✅ **Commit Messages** 

Follow [Conventional Commits ](https://www.conventionalcommits.org/): 
```bash
feat: add user authentication module
fix: resolve login timeout issue
docs: update README with setup instructions
refactor: simplify data processing pipeline
test: add unit tests for payment gateway
chore: update dependencies
``` 
 
Use tools like `commitizen` for enforcement.

✅ **Pull Request (PR) Guidelines** 

* One PR per feature/fix.
* Reference issue: `Closes #123`.
* Include:
   * Description of changes.
   * Screenshots (if UI).
   * Testing steps.
* Require **at least one review** before merge.
* Enforce **passing CI checks**.

### 6. CI/CD with GitHub Actions 

Automate linting, testing, and type checking. 
```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: |
          pip install -e .
          pip install -r requirements-dev.txt

      - name: Run linters
        run: |
          black --check .
          isort --check-only .
          ruff check .

      - name: Run tests
        run: |
          pytest --cov=mypackage --cov-report=xml

      - name: Upload coverage
        uses: codecov/codecov-action@v3
```
### 7. Dependency & Package Management 
✅ Use `pyproject.toml` (Modern Standard)

```toml
[build-system]
requires = ["setuptools>=45", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "mypackage"
version = "0.1.0"
dependencies = [
    "requests>=2.25.0",
    "click",
]

[project.optional-dependencies]
dev = [
    "pytest",
    "black",
    "ruff",
    "mypy"
]
```
Avoid `requirements.txt` unless deploying apps. 

Use virtual environments: 
```bash
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# or
.venv\Scripts\activate     # Windows
```
### 8. Documentation 
✅ **README.md** 

Must include: 

* Project name & description
* Installation
* Usage examples
* License
* Contributing guide
* Contact

✅ **Use Sphinx or MkDocs** 

Generate API docs from docstrings. 
```python
def calculate_tax(amount: float, rate: float) -> float:
    """
    Calculate tax based on amount and rate.

    Args:
        amount (float): The pre-tax amount.
        rate (float): Tax rate (e.g., 0.1 for 10%).

    Returns:
        float: Tax amount.

    Example:
        >>> calculate_tax(100, 0.1)
        10.0
    """
    return amount * rate
``` 
 
Host docs on [Read the Docs ](https://readthedocs.org/) or GitHub Pages.

### 9. Security & Code Quality 

* Use `safety` or `pip-audit` to check for vulnerable packages.
* Use `bandit` for security linting.
* Never commit secrets (use `.env` + `python-decouple` or `dotenv`).
* Use GitHub Secret scanning and Dependabot.
     