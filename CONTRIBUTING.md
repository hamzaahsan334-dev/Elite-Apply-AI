# Contributing to EliteApply AI

Thank you for your interest in contributing to EliteApply AI! This document provides guidelines and instructions for contributing to this project.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Issue Reporting](#issue-reporting)

---

## Code of Conduct

This project adheres to our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to [research@eliteapply.ai](mailto:research@eliteapply.ai).

---

## Getting Started

### 1. Fork and Clone

```bash
git clone https://github.com/YOUR-USERNAME/Autonomous-Agentic-Bridge-to-Career-Opportunities.git
cd Autonomous-Agentic-Bridge-to-Career-Opportunities
```

### 2. Install Dependencies

```bash
# Using Poetry (recommended)
poetry install

# Install Playwright browsers
poetry run playwright install chromium
```

### 3. Set Up Environment

```bash
cp .env.example .env
# Edit .env with your API keys
```

### 4. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

---

## Development Workflow

### Running the Project Locally

```bash
# Start Chrome with remote debugging
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222

# Run the standard agent
python -m jobber

# Run the FSM agent
python -m jobber_fsm
```

### Code Quality Checks

```bash
# Lint with Ruff
poetry run ruff check .

# Format with Ruff
poetry run ruff format .

# Type checking (if applicable)
poetry run mypy jobber jobber_fsm
```

---

## Pull Request Process

1. **Update Documentation**: Ensure your changes are reflected in relevant documentation
2. **Add Tests**: Include tests for new functionality
3. **Pass CI/CD**: Ensure all tests and linting pass
4. **Request Review**: Tag at least one maintainer for review
5. **Merge**: Once approved, a maintainer will merge your PR

### PR Checklist

- [ ] Code follows project style guidelines
- [ ] Tests added for new functionality
- [ ] All tests pass locally
- [ ] Documentation updated (if applicable)
- [ ] Commit messages are clear and descriptive
- [ ] No linting errors or warnings

---

## Coding Standards

### Python Style Guide

We follow **PEP 8** with these specific conventions:

- **Line length**: 120 characters maximum
- **Indentation**: 4 spaces (no tabs)
- **Imports**: Grouped and sorted (standard library, third-party, local)
- **Naming**: 
  - Classes: `PascalCase`
  - Functions/Methods: `snake_case`
  - Constants: `UPPER_SNAKE_CASE`
  - Private methods: `_leading_underscore`

### Type Hints

All public functions must include type hints:

```python
async def process_query(self, query: str) -> Dict[str, Any]:
    """Process a user query and return the response.
    
    Args:
        query: The user's command string
        
    Returns:
        Dictionary containing response content and termination flag
    """
    pass
```

### Docstrings

Use Google-style docstrings:

```python
def example_function(param1: str, param2: int) -> bool:
    """Short description of function.
    
    Longer description if needed explaining complex behavior.
    
    Args:
        param1: Description of param1
        param2: Description of param2
        
    Returns:
        Description of return value
        
    Raises:
        ValueError: When param1 is empty
    """
    pass
```

### Error Handling

- Use specific exception types, not bare `except:`
- Log errors with context using the logger module
- Raise custom exceptions for domain-specific errors
- Never expose sensitive information in error messages

---

## Testing Guidelines

### Running Tests

```bash
# Run all tests
poetry run pytest

# Run with coverage
poetry run pytest --cov=jobber --cov-report=html

# Run specific test file
poetry run pytest test/test_utils.py
```

### Writing Tests

```python
import pytest
from jobber.utils.extract_json import extract_json

async def test_extract_json_valid():
    """Test extract_json with valid JSON input."""
    message = '{"plan": "step 1", "next_step": "click", "terminate": "no"}'
    result = extract_json(message)
    assert result["plan"] == "step 1"
    assert result["terminate"] == "no"

async def test_extract_json_markdown_wrapped():
    """Test extract_json with markdown code block wrapper."""
    message = '```json\n{"plan": "test"}\n```'
    result = extract_json(message)
    assert result["plan"] == "test"
```

### Test Coverage Target

- **Unit tests**: >80% coverage
- **Integration tests**: Critical paths covered
- **E2E tests**: WebVoyager benchmark passing

---

## Commit Message Guidelines

We follow [Conventional Commits](https://www.conventionalcommits.org/) specification:

### Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Examples

```bash
# Good commits
feat(agent): add retry mechanism for LLM API calls
fix(browser): prevent infinite recursion in get_current_page
docs(readme): update installation instructions
refactor(utils): improve JSON extraction robustness
test(evals): add WebVoyager benchmark test cases

# Bad commits
fix: fixed stuff
update
changes
```

### Committing

```bash
git add .
git commit -m "feat(skill): add file upload validation"
git push origin feature/your-feature-name
```

---

## Issue Reporting

### Bug Reports

Use the bug report template and include:

1. **Environment**: OS, Python version, package versions
2. **Reproduction Steps**: Exact commands to reproduce
3. **Expected Behavior**: What should happen
4. **Actual Behavior**: What actually happened
5. **Logs**: Relevant error messages

### Feature Requests

Use the feature request template and include:

1. **Problem Statement**: What problem does this solve
2. **Proposed Solution**: How you envision it working
3. **Alternatives Considered**: Other approaches you've thought about
4. **Additional Context**: Examples, mockups, or references

---

## Architecture Decision Records (ADRs)

For significant changes, create an ADR:

```
docs/adr/
├── 001-use-playwright-for-browser-automation.md
├── 002-dual-engine-architecture.md
└── 003-implement-fsm-orchestrator.md
```

---

## Release Process

Maintainers handle releases following semantic versioning:

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

---

## Questions?

- 💬 [GitHub Discussions](https://github.com/your-username/eliteapply-ai/discussions)
- 🐛 [Issue Tracker](https://github.com/your-username/eliteapply-ai/issues)
- 📧 [Email Us](mailto:research@eliteapply.ai)

**Thank you for contributing! 🎉**
