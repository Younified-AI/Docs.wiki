## Python Team Onboarding Kit
to help our team start with consistent, high-quality Python code using GitHub, modern tooling, and best practices.
A ready-to-use template for Python projects with standards, tooling, and collaboration workflows. 

### Repository Structure
```bash
python-team-template/
├── src/
│   └── mypackage/
│       ├── __init__.py
│       ├── core.py
│       └── utils/
│           ├── __init__.py
│           └── helpers.py
├── tests/
│   ├── __init__.py
│   ├── test_core.py
│   └── test_helpers.py
├── docs/
│   └── index.md
├── .github/
│   ├── workflows/
│   │   └── ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── .pre-commit-config.yaml
├── pyproject.toml
├── requirements-dev.txt
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── .gitignore
```
## 1. `README.md` – **Project Overview**
```markdown
# My Python Package

> A clean, modern Python package template for team development.

## 🚀 Quick Start

```bash
# Clone the repo
git clone https://github.com/your-org/python-team-template.git
cd python-team-template

# Set up virtual environment
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# or
.venv\Scripts\activate     # Windows

# Install package in development mode
pip install -e .

# Install dev tools
pip install -r requirements-dev.txt
```
### Run Tests
```bash
pytest
```
### Lint & Format
```bash
# Auto-format
black .
isort .

# Check
ruff check .
black --check .
mypy src/

# Fix
ruff check . --fix
black .
isort .
```
### Documentation 

Example of `index.md`
```markdown
# My Awesome Project

## Introduction
This project is designed to help you...

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Installation
To install this project, run:

git clone https://github.com/username/repo.git
```


### Contributing 

Please read [CONTRIBUTING.md ](https://github.com/github/docs/blob/main/.github/CONTRIBUTING.md) for guidelines.


## 2. `CONTRIBUTING.md` – Team Guidelines

```markdown
# Contributing to My Python Package

We follow consistent standards to ensure high-quality, maintainable code.

## 🧱 Workflow

1. Create a feature branch: 
     `git checkout main`
     `git pull origin main`
     `git checkout -b feature/new-auth-flow`
2. Commit changes using [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat: add login endpoint`
   - `fix: resolve timeout in API call`
3. Push and open a Pull Request (PR).
4. PR must:
   - Pass CI (linting, tests, coverage)
   - Include relevant tests
   - Be reviewed by at least one team member
5. Merge to `main` after approval.

## ✍️ Code Style

- Format with **Black**, sort imports with **isort**, lint with **Ruff**
- Use type hints and docstrings
- Write clear, descriptive function and variable names

## 🧪 Testing

- All new features must include unit tests
- Aim for ≥80% test coverage
- Use `pytest` and `unittest.mock` for testing

## 📄 Documentation

- Update `docs/` when adding public APIs
- Use Google-style docstrings

## 🐞 Reporting Issues

Use the provided issue templates:
- Bug reports
- Feature requests

Thank you for contributing! 🙌
```

### 3. `pyproject.toml` – **Modern Python Build & Dependencies**
```toml
[build-system]
requires = ["setuptools>=45", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "mypackage"
version = "0.1.0"
description = "A template Python package for team development"
authors = [{name = "Your Team", email = "team@yourorg.com"}]
readme = "README.md"
license = {text = "MIT"}
classifiers = [
    "Programming Language :: Python :: 3",
    "License :: OSI Approved :: MIT License",
    "Operating System :: OS Independent",
]
requires-python = ">=3.8"
dependencies = [
    "requests>=2.25.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "pytest-cov",
    "black",
    "isort",
    "ruff",
    "mypy",
    "types-requests"
]

[tool.setuptools.packages.find]
where = ["src"]

[tool.black]
line-length = 88
target-version = ['py38']

[tool.isort]
profile = "black"
line_length = 88

[tool.ruff]
line-length = 88
select = [
    "E",   # pycodestyle
    "W",   # pycodestyle warnings
    "F",   # pyflakes
    "I",   # isort
    "B",   # bugbear
]
ignore = []

[tool.mypy]
mypy_path = ["src"]
strict = true
```
### 4. `.pre-commit-config.yaml` – **Auto-format & Lint on Commit**
```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.12.1
    hooks:
      - id: black
        language_version: python3

  - repo: https://github.com/pycqa/isort
    rev: 5.12.0
    hooks:
      - id: isort

  - repo: https://github.com/astral-sh/ruff
    rev: v0.4.3
    hooks:
      - id: ruff
        args: [--fix]
```
Install with:
```bash
pip install pre-commit
pre-commit install
```
### 5. `.gitignore`
```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# Virtual Environment
.venv/
venv/
env/

# Testing
.coverage
.htmlcov/
.tox/
.nox/
coverage.xml
pytest_debug.log

# IDE
.vscode/
.idea/
*.swp
*.swo
.DS_Store

# Logs
*.log

# Environment
.env
.env.local
```
### 6. `.github/workflows/ci.yml` – GitHub Actions CI
```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.9', '3.10', '3.11']

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v4
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install dependencies
        run: |
          pip install -e .
          pip install -r requirements-dev.txt

      - name: Lint with Ruff
        run: |
          ruff check src tests

      - name: Format with Black
        run: |
          black --check src tests

      - name: Sort imports with isort
        run: |
          isort --check-only src tests

      - name: Type check with mypy
        run: |
          mypy src

      - name: Run tests with pytest
        run: |
          pytest --cov=src --cov-report=xml

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
```
### 7. `.github/ISSUE_TEMPLATE/bug_report.md`
```markdown
---
name: Bug Report
about: Report a bug in the code
title: ''
labels: bug
assignees: ''
---

**Describe the bug**
A clear and concise description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Run `...`
2. Call `...`
3. See error

**Expected behavior**
What should have happened?

**Screenshots** (if applicable)

**Environment (please complete the following):**
- OS: [e.g. Linux, macOS]
- Python version: `python --version`
- Package version: `pip show mypackage`

**Additional context**
Add any other context about the problem here.
```
### 8. `.github/PULL_REQUEST_TEMPLATE.md`
```markdown
## Description
Brief summary of changes.

## Related Issue
Closes #XX

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update
- [ ] Refactor

## How Has This Been Tested?
- [ ] Unit tests added
- [ ] Manual testing steps: ...

## Checklist
- [ ] Code follows project style (Black, Ruff, isort)
- [ ] Type hints included
- [ ] Docstrings updated
- [ ] CI is passing
- [ ] At least one team member has reviewed
```
### 9. Example Module: `src/mypackage/core.py`
```python
"""
Core module for mypackage.
"""

from typing import List

def greet_users(names: List[str]) -> List[str]:
    """
    Generate personalized greeting messages.

    Args:
        names (List[str]): List of user names.

    Returns:
        List[str]: List of greeting messages.

    Example:
        >>> greet_users(["Alice", "Bob"])
        ['Hello, Alice!', 'Hello, Bob!']
    """
    return [f"Hello, {name}!" for name in names]
```
### 10. Example Test: `tests/test_core.py`
```python
from mypackage.core import greet_users

def test_greet_users():
    result = greet_users(["Alice", "Bob"])
    assert result == ["Hello, Alice!", "Hello, Bob!"]

def test_greet_users_empty():
    assert greet_users([]) == []
```
### How to Use This Template 
**Option 1: Create a GitHub Template Repository** 

1. Create a new repo: `python-team-template`
1. Add all the files above
1. Go to S**ettings > General > Templates** and check "**Template repository**"
1. Now your team can create new projects using "Use this template"
     

**Option 2: Fork & Customize** 

*  Fork this structure into your organization.
*  Replace mypackage with your project name.
*  Update author/license info.
     
### Bonus: Onboarding Checklist for New Developers
```markdown
# 🚀 New Developer Onboarding Checklist

✅ Clone the template repo  
✅ Create virtual environment: `python -m venv .venv && source .venv/bin/activate`  
✅ Run `pip install -e . -r requirements-dev.txt`  
✅ Run `pytest` – all tests should pass  
✅ Run `pre-commit install`  
✅ Make a test change and verify pre-commit hooks run  
✅ Open a draft PR to practice the workflow  
✅ Read CONTRIBUTING.md and README.md  
✅ Attend team code review session
```
### Optional: Publish as a Package Template
Use Cookiecutter to generate prpjects from this template
```bash
pip install cookiecutter
cookiecutter https://github.com/your-org/python-team-template-cookiecutter
```