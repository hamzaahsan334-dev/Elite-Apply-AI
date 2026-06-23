# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Exponential backoff retry utility** with jitter for LLM API resilience (`jobber/utils/retry.py`, `jobber_fsm/utils/retry.py`)
- **Comprehensive unit test suite** for Pydantic models and retry utility (`test/unit/`)
- **Pre-commit hooks** configuration (`.pre-commit-config.yaml`) for automated code quality
- **GitHub issue templates** for bug reports and feature requests
- **Pull request template** for standardized code review
- **Enhanced `.env.example`** with detailed documentation and security warnings
- **Portfolio positioning guide** (`PORTFOLIO_GUIDE.md`) for professional presentation
- **Dev dependencies** in `pyproject.toml` (pytest, pytest-asyncio, pytest-cov, pip-audit, bandit)
- **Pytest configuration** with markers for slow and integration tests
- **Ruff configuration** with import sorting and Python 3.10 target

### Fixed
- **CRITICAL**: Duplicate `except Exception` blocks in `jobber_fsm/core/web_driver/playwright.py` `get_current_page()` causing syntax errors
- **CRITICAL**: Duplicate `go_to_homepage()` method body in FSM PlaywrightManager (appeared twice consecutively)
- **CRITICAL**: Broken `str()` call in error handling (`str("message", function_response)`) → proper f-string formatting in both `jobber/core/agents/base.py` and `jobber_fsm/core/agent/base.py`
- **CRITICAL**: Hardcoded model name `gpt-4o-2024-08-06` in FSM `BaseAgent.run()` → now reads from `MODEL_NAME` environment variable
- **CRITICAL**: Type inconsistency in `Memory.current_task` (`Optional[List[Task]]` → `Optional[Task]`) in `jobber_fsm/core/models/models.py`
- **HIGH**: Dead `ui_manager` references in FSM `PlaywrightManager` causing `AttributeError` at runtime → replaced with logger calls
- **MEDIUM**: Commented-out UI handler methods in `jobber/core/playwright_manager.py` → marked as TODO for future implementation

### Changed
- **Improved error messages** in tool execution to include function name and actual error details
- **Enhanced browser context recovery** in FSM `get_current_page()` with proper nested exception handling
- **Professionalized project structure** with comprehensive GitHub infrastructure (templates, workflows)
- **Updated pyproject.toml** with license, repository, keywords, classifiers, and tool configurations


## [1.0.0] - 2024-08-15

### Added
- Initial release of EliteApply AI
- Dual-engine architecture (Standard Agent + FSM Orchestrator)
- Playwright-based browser automation with stealth modifications
- LiteLLM integration for multi-model support
- Comprehensive skill set for web automation
- WebVoyager benchmark integration
- LangSmith and AgentOps observability
- User preferences-based personalization
- Multi-platform job application support (LinkedIn, Indeed, Wellfound)

### Architecture
- **PlannerAgent**: High-level task decomposition with visual feedback
- **BrowserNavAgent**: Low-level web navigation with tool calling
- **PlaywrightManager**: Singleton browser lifecycle manager
- **SystemOrchestrator**: Top-level command coordination
- **Skills Layer**: Modular browser automation primitives
- **Evaluation Framework**: Multi-strategy testing (string, URL, HTML, manual)

---

## Version History Quick Reference

| Version | Release Date | Key Changes |
|---------|-------------|-------------|
| 1.0.0 | 2024-08-15 | Initial release |
| 1.1.0 | TBD | Critical bug fixes, CI/CD, documentation |

---

**Note**: For detailed commit-level changes, refer to the [GitHub Releases](https://github.com/your-username/eliteapply-ai/releases) page.
