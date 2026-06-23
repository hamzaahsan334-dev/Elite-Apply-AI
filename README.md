# EliteApply AI

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-3776AB.svg)](https://www.python.org/downloads/)
[![Code style: Ruff](https://img.shields.io/badge/code%20style-ruff-000000.svg)](https://github.com/astral-sh/ruff)
[![Pydantic v2](https://img.shields.io/badge/pydantic-v2-E92063.svg)](https://docs.pydantic.dev/2.0/)
[![CI](https://github.com/your-username/eliteapply-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/your-username/eliteapply-ai/actions)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**Autonomous AI agents that navigate job boards, interpret application forms, and execute end-to-end job application workflows with human-level precision.**

---

## 📑 Table of Contents

- [Why EliteApply AI?](#-why-eliteapply-ai)
- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Quick Start](#-quick-start)
- [Installation](#-installation)
- [Usage](#-usage)
- [Configuration](#-configuration)
- [API Reference](#-api-reference)
- [Running Evaluations](#-running-evaluations)
- [Project Structure](#-project-structure)
- [Development](#-development)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

---

## 🎯 Why EliteApply AI?

### The Problem

Job seekers spend **10+ hours per week** manually filling repetitive application forms across LinkedIn, Indeed, Wellfound, and dozens of company portals. Each application requires navigating multi-step forms, re-entering personal information, and adapting to dynamic web interfaces.

### The Solution

EliteApply AI is an **autonomous agentic system** that transforms job search from manual labor to strategic oversight:

1. **Plans** — Decomposes high-level objectives into executable steps
2. **Perceives** — Interprets DOM accessibility trees + visual screenshots
3. **Executes** — Interacts with real-world platforms via Playwright
4. **Adapts** — Revises strategy based on visual feedback and validation

> *"The future of job hunting isn't search — it's autonomy."*

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🧠 **Intelligent Planning** | Multi-step task decomposition with real-time plan revision based on browser feedback |
| 👁️ **Multimodal Perception** | Combines DOM accessibility trees with page screenshots for contextual understanding |
| 🤖 **Dual-Engine Architecture** | Choose between flexible Standard Agent (`jobber`) or deterministic FSM Orchestrator (`jobber_fsm`) |
| 🛡️ **Production-Ready** | Exponential backoff retries, structured logging, LangSmith observability, comprehensive error handling |
| 📊 **Benchmark Suite** | WebVoyager evaluation framework with 100+ test cases across multiple scoring strategies |
| 🔒 **Anti-Detection** | Stealth browser automation with `navigator.webdriver` property modification |
| 🔄 **Multi-Model Support** | LiteLLM abstraction enables GPT-4o, Claude, and open-source models via unified API |

---

## 🏗️ Architecture

### High-Level Design

```
┌──────────────────────────────────────────────────────────────┐
│                    System Orchestrator                        │
│   Command loop │ Browser lifecycle │ Task coordination       │
└───────────────────────┬──────────────────────────────────────┘
                        │
        ┌───────────────┴───────────────┐
        ▼                               ▼
┌───────────────────┐       ┌───────────────────────────────┐
│   PlannerAgent    │       │     FSM Orchestrator          │
│ Flexible planning │       │ Deterministic state machine   │
│ Task breakdown    │       │ PLAN → BROWSE → COMPLETED     │
└─────────┬─────────┘       └──────────────┬────────────────┘
          │                                │
          └────────────┬───────────────────┘
                       ▼
            ┌──────────────────────┐
            │   BrowserNavAgent    │
            │  URL navigation      │
            │  Form filling        │
            │  DOM querying        │
            │  File upload         │
            └──────────┬───────────┘
                       ▼
            ┌──────────────────────┐
            │    Skills Layer      │
            │  click │ enter_text  │
            │  get_dom │ open_url  │
            └──────────┬───────────┘
                       ▼
            ┌──────────────────────┐
            │  Playwright Browser  │
            │  CDP │ Stealth │Ctx  │
            └──────────────────────┘
```

### Engine Comparison

| Aspect | Standard Agent (`jobber`) | FSM Orchestrator (`jobber_fsm`) |
|--------|---------------------------|----------------------------------|
| **Flow** | Conversational loop | Deterministic state transitions |
| **Model** | GPT-4o-mini, Claude, OSS | GPT-4o (structured output) |
| **Use Case** | Experimental, flexible | Production, high-reliability |
| **Output** | Free-form text + JSON | Pydantic structured models |

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| **Language** | Python 3.8+ |
| **LLM Framework** | [LiteLLM](https://github.com/BerriAI/litellm) |
| **Browser Automation** | [Playwright](https://playwright.dev/) + stealth |
| **Data Validation** | [Pydantic v2](https://docs.pydantic.dev/) |
| **Observability** | [LangSmith](https://smith.langchain.com/), [AgentOps](https://www.agentops.ai/) |
| **Package Management** | [Poetry](https://python-poetry.org/) |
| **Code Quality** | [Ruff](https://github.com/astral-sh/ruff) |
| **Testing** | [Pytest](https://docs.pytest.org/) + Playwright |

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.8+** (recommended: 3.10+)
- **Google Chrome** installed
- **OpenAI API key** with GPT-4o access

### 3-Minute Setup

```bash
# 1. Clone and install
git clone https://github.com/your-username/eliteapply-ai.git
cd eliteapply-ai
poetry install

# 2. Configure environment
cp .env.example .env
# Edit .env with your OPENAI_API_KEY

# 3. Launch Chrome with debugging
# Windows:
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222

# 4. Run the agent
python -m jobber
```

**Enter your first command:**
```
> Apply for ML Engineer roles in San Francisco on LinkedIn
```

---

## 📦 Installation

### Option 1: Poetry (Recommended)

```bash
git clone https://github.com/your-username/eliteapply-ai.git
cd eliteapply-ai
poetry install
poetry shell
```

### Option 2: pip

```bash
pip install -r requirements.txt
playwright install chromium
```

### Configure Environment

```bash
cp .env.example .env
```

Edit `.env` with your credentials:

```env
MODEL_NAME="gpt-4o-2024-08-06"
OPENAI_API_KEY="sk-proj-your_key_here"
LANGSMITH_API_KEY="your_langsmith_key"  # Optional
```

### Browser Setup

**Windows:**
```powershell
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
```

**macOS:**
```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222
```

**Linux:**
```bash
google-chrome --remote-debugging-port=9222
```

### User Preferences

Edit `jobber/user_preferences/user_preferences.txt`:

```
Name: John Doe
Email: john@example.com
Phone: +1-555-0123
Resume: /path/to/resume.pdf
Skills: Python, Machine Learning, Data Science
```

---

## 💻 Usage

### Standard Agent (Flexible)

```bash
python -m jobber
```

**Example Commands:**
```
> Apply to all Easy Apply jobs for ML Engineer on LinkedIn in Bay Area
> Search for remote Python developer positions on Wellfound
> Find data science internships in Berlin on Indeed
```

### FSM Orchestrator (Deterministic)

```bash
python -m jobber_fsm
```

Optimized for high-reliability workflows with structured Pydantic outputs.

---

## ⚙️ Configuration

### Model Selection

| Model | Engine | Performance |
|-------|--------|-------------|
| `gpt-4o-2024-08-06` | Both | ⭐⭐⭐⭐⭐ (Recommended) |
| `gpt-4o-mini` | Standard only | ⭐⭐⭐⭐ |
| `claude-3-sonnet-20240229` | Standard only | ⭐⭐⭐⭐ |
| Local OSS | Standard only | ⭐⭐⭐ |

Change model in `.env`:
```env
MODEL_NAME="gpt-4o-mini"
```

### Browser Skills (Tools Available to Agents)

| Skill | Description |
|-------|-------------|
| `openurl(url)` | Navigate to URL |
| `click(selector)` | Click element by mmid selector |
| `entertext(selector, text)` | Enter text into field |
| `get_dom_with_content_type(type)` | Extract DOM as text/inputs/all |
| `geturl()` | Get current URL |
| `press_key_combination(keys)` | Keyboard shortcuts |
| `upload_file(selector, path)` | Upload file |
| `extract_text_from_pdf(url)` | Parse PDF content |
| `get_screenshot()` | Base64 screenshot |

---

## 📚 API Reference

### Core Agents

#### `PlannerAgent`

High-level task decomposition.

```python
from jobber.core.agents.planner_agent import PlannerAgent

planner = PlannerAgent()
result = await planner.process_query("Apply for ML jobs on LinkedIn")
# Returns: {terminate: bool, content: str}
```

#### `BrowserNavAgent`

Low-level web navigation with tool access.

```python
from jobber.core.agents.browser_nav_agent import BrowserNavAgent

browser = BrowserNavAgent(tools=[click, entertext, openurl])
result = await browser.process_query("Click 'Apply Now' button")
```

### System Orchestrator

```python
from jobber.core.system_orchestrator import SystemOrchestrator

orchestrator = SystemOrchestrator()
await orchestrator.start()
```

---

## 📊 Running Evaluations

EliteApply includes a comprehensive evaluation framework:

```bash
# Standard Agent benchmarks
python -m test.tests_processor --orchestrator_type vanilla

# FSM Agent benchmarks
python -m test.tests_processor --orchestrator_type fsm
```

### Evaluation Types

| Type | Description |
|------|-------------|
| `string_match` | Exact/fuzzy text matching |
| `url_match` | URL validation with query params |
| `program_html` | DOM state verification via JS |
| `manual` | Interactive human grading |

### Test Datasets

Located in `test/tasks/`:
- `test.json` — Hand-crafted test cases
- `webvoyager_test.json` — WebVoyager benchmark
- `two_tasks.json` — Quick dry-run suite

### Unit Tests

```bash
# Run unit tests only
poetry run pytest test/unit -v
```

---

## 📁 Project Structure

```
eliteapply-ai/
├── jobber/                      # Standard agentic engine
│   ├── core/
│   │   ├── agents/             # LLM agent implementations
│   │   │   ├── base.py         # Base agent with tool calling + retry
│   │   │   ├── planner_agent.py    # High-level task decomposition
│   │   │   └── browser_nav_agent.py  # Web navigation with skills
│   │   ├── skills/             # Browser automation primitives
│   │   ├── memory/             # Long-term memory (user preferences)
│   │   ├── playwright_manager.py   # Browser lifecycle (singleton)
│   │   ├── system_orchestrator.py  # Top-level command loop
│   │   └── prompts.py          # LLM system prompts
│   ├── utils/                  # Shared utilities
│   │   ├── retry.py            # Exponential backoff retry
│   │   ├── extract_json.py     # Robust JSON parsing
│   │   ├── function_utils.py   # OpenAI tool schema generation
│   │   └── logger.py           # Structured logging
│   └── user_preferences/       # User profile template
│
├── jobber_fsm/                  # FSM-based orchestration engine
│   ├── core/
│   │   ├── agent/              # FSM-aware agents
│   │   ├── orchestrator/       # State machine (PLAN→BROWSE→DONE)
│   │   ├── skills/             # Browser automation skills
│   │   ├── models/             # Pydantic data models
│   │   ├── prompts/            # LLM prompts
│   │   └── web_driver/         # Playwright wrapper
│   └── utils/                  # FSM-specific utilities
│
├── test/                        # Evaluation framework
│   ├── unit/                   # Unit tests (models, retry, utils)
│   ├── tasks/                  # Test case datasets
│   ├── tests_processor.py      # Test execution engine
│   └── evaluators.py           # Scoring strategies
│
├── .github/                     # GitHub infrastructure
│   ├── workflows/              # CI/CD pipelines
│   └── ISSUE_TEMPLATE/         # Bug report + feature request
│
├── .env.example                # Environment template
├── pyproject.toml              # Poetry + tool configurations
├── .pre-commit-config.yaml     # Pre-commit hooks
└── README.md                   # This file
```

---

## 🔧 Development

### Local Development Setup

```bash
# 1. Fork and clone
git clone https://github.com/YOUR-USERNAME/eliteapply-ai.git
cd eliteapply-ai

# 2. Install with dev dependencies
poetry install --with dev

# 3. Install pre-commit hooks
pre-commit install

# 4. Create feature branch
git checkout -b feature/amazing-feature
```

### Code Quality

```bash
# Lint and format
poetry run ruff check .
poetry run ruff format .

# Run tests
poetry run pytest test/ -v

# Security audit
poetry run pip-audit
poetry run bandit -r jobber/ jobber_fsm/ -ll
```

### Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add retry mechanism for LLM API calls
fix: resolve duplicate except clause in FSM PlaywrightManager
docs: improve installation instructions
test: add unit tests for Pydantic models
chore: update pre-commit hooks configuration
```

---

## 🗺️ Roadmap

### Q2 2025 — Core Enhancements
- [x] Exponential backoff retry mechanism
- [x] Fix type inconsistencies in Memory model
- [ ] Comprehensive test suite (>80% coverage)
- [ ] Input validation for all skill functions

### Q3 2025 — Feature Expansion
- [ ] Additional platforms (Glassdoor, ZipRecruiter)
- [ ] LLM-powered cover letter generation
- [ ] Resume tailoring based on job descriptions
- [ ] Application tracking dashboard

### Q4 2025 — Production Hardening
- [ ] REST API wrapper for cloud deployment
- [ ] Database-backed task persistence
- [ ] Multi-user support with isolated contexts
- [ ] Docker containerization

### 2026 — Advanced Capabilities
- [ ] Interview scheduling integration
- [ ] Salary negotiation coaching
- [ ] Network outreach automation
- [ ] ATS optimization recommendations

---

## 🤝 Contributing

We welcome contributions! See our [Contributing Guide](CONTRIBUTING.md) for details.

### Quick Contribution Flow

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/amazing-feature`
3. **Implement** changes with tests
4. **Lint**: `poetry run ruff check .`
5. **Test**: `poetry run pytest test/ -v`
6. **Commit**: `git commit -m 'feat: add amazing feature'`
7. **Push**: `git push origin feature/amazing-feature`
8. **Open** a Pull Request

### Code Standards

- ✅ Follow PEP 8 + Ruff rules
- ✅ Type hints for all function signatures
- ✅ Docstrings for public APIs
- ✅ Tests for new functionality
- ✅ Conventional commit messages

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

This project builds upon cutting-edge research in autonomous web navigation:

- **WebVoyager**: [Building an End-to-End Web Agent](https://arxiv.org/abs/2401.13919)
- **Agent-E**: [Foundational Design Principles in Agentic Systems](https://arxiv.org/abs/2407.13032)
- **Multi-Agent FSM**: [sentient-engineering/multi-agent-fsm](https://github.com/sentient-engineering/multi-agent-fsm)

Special thanks to the Playwright, LiteLLM, and open-source AI communities.

---

## 📬 Connect

**Built with ❤️ for the future of work**

| Resource | Link |
|----------|------|
| 🐛 Report a Bug | [GitHub Issues](https://github.com/your-username/eliteapply-ai/issues) |
| 💡 Request a Feature | [GitHub Issues](https://github.com/your-username/eliteapply-ai/issues) |
| 📧 Contact | research@eliteapply.ai |

If you find this project useful, please **⭐ star the repository** and share it with your network!

---

<div align="center">

**🌟 [Star](https://github.com/your-username/eliteapply-ai) · 🍴 [Fork](https://github.com/your-username/eliteapply-ai/fork) · 🐛 [Issues](https://github.com/your-username/eliteapply-ai/issues) · 💬 [Discussions](https://github.com/your-username/eliteapply-ai/discussions)**

</div>
