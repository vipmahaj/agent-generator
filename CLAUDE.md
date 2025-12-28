# CLAUDE.md - AI Assistant Guide for agent-generator

**Last Updated**: 2025-12-28
**Project Version**: 0.1.2
**Repository**: https://github.com/ruslanmv/agent-generator

---

## 1. Project Overview

### 1.1 What is agent-generator?

`agent-generator` is a Python CLI and web application that transforms plain-English requirements into production-ready multi-agent workflows. It generates code for multiple frameworks (CrewAI, LangGraph, ReAct, WatsonX Orchestrate) using LLM providers (WatsonX, OpenAI).

**Core Value Proposition**: Turn "*I need an AI team that...*" into runnable code in seconds.

### 1.2 Key Features

- **Multi-framework support**: CrewAI, CrewAI Flow, LangGraph, ReAct, WatsonX Orchestrate
- **Provider-agnostic**: IBM WatsonX (default), OpenAI
- **MCP integration**: Optional FastAPI server wrapper for Python outputs
- **Web UI**: Flask-based form with live diagram preview
- **CLI**: Typer-based command-line interface
- **Cost estimation**: Token counting and USD approximation
- **Typed models**: Pydantic schemas for Agents, Tasks, Workflows

---

## 2. Codebase Structure

### 2.1 Directory Layout

```
agent-generator/
├── src/agent_generator/          # Main source code
│   ├── cli.py                    # Typer CLI entry point
│   ├── config.py                 # Pydantic Settings with env loading
│   ├── wsgi.py                   # WSGI entry for Flask web app
│   ├── frameworks/               # Code generators per framework
│   │   ├── base.py              # BaseFrameworkGenerator + FRAMEWORKS registry
│   │   ├── crewai/
│   │   │   └── generator.py     # CrewAI template & generator
│   │   ├── crewai_flow/
│   │   ├── langgraph/
│   │   ├── react/
│   │   └── watsonx_orchestrate/
│   ├── models/                   # Pydantic data models
│   │   ├── agent.py             # Agent, Tool, LLMConfig
│   │   ├── task.py              # Task model
│   │   └── workflow.py          # Workflow, WorkflowEdge
│   ├── providers/                # LLM provider implementations
│   │   ├── base.py              # BaseProvider + PROVIDERS registry
│   │   ├── watsonx_provider.py  # IBM WatsonX REST API wrapper
│   │   └── openai_provider.py   # OpenAI SDK wrapper
│   ├── utils/                    # Helper utilities
│   │   ├── parser.py            # NL → Workflow converter
│   │   ├── prompts.py           # Jinja prompt templates
│   │   ├── visualizer.py        # Diagram generation
│   │   └── logger.py            # Structured logging
│   └── web/                      # Flask web interface
│       ├── routes/
│       │   ├── main.py          # HTML form routes
│       │   └── api.py           # JSON API endpoints
│       ├── static/
│       │   ├── css/main.css
│       │   └── js/graph.js
│       └── templates/
│           ├── base.html
│           ├── index.html
│           └── visualization.html
├── tests/                        # Test suite
│   ├── test_cli.py
│   ├── test_watsonx_provider.py
│   └── frameworks/
│       └── to_test_*.py         # Framework-specific tests (WIP)
├── docs/                         # MkDocs documentation
│   ├── index.md
│   ├── installation.md
│   ├── usage.md
│   ├── architecture.md
│   ├── frameworks.md
│   └── images/
├── examples/                     # Example generated outputs
│   ├── customer_analytics_react.json
│   ├── research_assistant_crewai.py
│   └── social_media_team_langgraph.py
├── scripts/                      # Build/CI utilities
│   ├── ci_helpers.sh
│   └── generate_diagram.py
├── .github/workflows/            # GitHub Actions CI/CD
│   ├── ci.yml                   # Lint & test matrix (Py 3.10-3.12)
│   ├── docker-publish.yml       # Docker image publish
│   └── release.yml              # PyPI publish on tag
├── pyproject.toml               # Build config, dependencies, metadata
├── Makefile                      # Common development tasks
├── .pre-commit-config.yaml      # Pre-commit hooks (black, ruff, isort, mypy)
├── .env.template                # Environment variable template
├── Dockerfile                    # Alpine-based production image
├── mkdocs.yml                   # Documentation site config
├── requirements.txt             # Minimal runtime deps
└── requirements-dev.txt         # Dev dependencies (currently empty, use pyproject.toml)
```

### 2.2 Key File Purposes

| File | Purpose |
|------|---------|
| `src/agent_generator/cli.py:84-226` | Main `generate()` command: validates env, parses workflow, calls LLM, generates code |
| `src/agent_generator/config.py:20-137` | `Settings` class with env loading, credential validation, provider defaults |
| `src/agent_generator/frameworks/base.py:41-143` | Abstract base for all framework generators, MCP wrapper logic |
| `src/agent_generator/providers/base.py:28-88` | Abstract LLM provider interface with cost estimation |
| `src/agent_generator/models/workflow.py:29-86` | Core `Workflow` model with graph validation |
| `src/agent_generator/utils/parser.py` | Converts natural language to structured Workflow object |
| `src/agent_generator/utils/prompts.py` | Jinja templates for LLM prompts |

---

## 3. Architecture & Design Patterns

### 3.1 Pipeline Overview

```mermaid
flowchart LR
    A[User Input] --> B[Parser]
    B --> C[Workflow Model]
    C --> D[Prompt Renderer]
    D --> E[LLM Provider]
    E --> F[Framework Generator]
    F --> G[Generated Code/YAML]
    G --> H{MCP?}
    H -->|Yes| I[FastAPI Wrapper]
    H -->|No| J[Output File]
```

1. **User Input** → Natural language requirement via CLI or web form
2. **Parser** → Extracts structured `Workflow` (agents, tasks, edges)
3. **Prompt Renderer** → Jinja template combines workflow + settings → LLM prompt
4. **LLM Provider** → Calls WatsonX/OpenAI REST API
5. **Framework Generator** → Jinja templates render framework-specific code
6. **MCP Wrapper** (optional) → Adds FastAPI `/invoke` endpoint for Python outputs
7. **Output** → Write to file or print with syntax highlighting

### 3.2 Registry Pattern

**Used for**: Frameworks and Providers

Both `BaseFrameworkGenerator` and `BaseProvider` use `__init_subclass__` to auto-register subclasses:

```python
# In frameworks/base.py
FRAMEWORKS: Dict[str, Type[BaseFrameworkGenerator]] = {}

class BaseFrameworkGenerator(ABC):
    framework: ClassVar[str] = "base"

    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        if cls.framework != "base":
            FRAMEWORKS[cls.framework] = cls
```

**Key Locations**:
- `src/agent_generator/frameworks/base.py:33` - `FRAMEWORKS` registry
- `src/agent_generator/providers/base.py:25` - `PROVIDERS` registry

### 3.3 Settings Management

**Pattern**: Pydantic Settings with environment variable loading

```python
# In config.py
class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_prefix="AGENTGEN_",
        env_file=str(Path.cwd() / ".env"),
        case_sensitive=False,
        extra="ignore",
    )
```

**Environment Variables**:
- `AGENTGEN_PROVIDER` → `watsonx` | `openai`
- `AGENTGEN_MODEL` → Model identifier (defaults per provider)
- `WATSONX_API_KEY`, `WATSONX_PROJECT_ID`, `WATSONX_URL` → IBM credentials
- `OPENAI_API_KEY` → OpenAI credentials

**Singleton Pattern**: `get_settings()` in `config.py:134` uses `@functools.lru_cache(maxsize=1)`

### 3.4 Template-Based Code Generation

Each framework generator uses Jinja2 templates to render code:

```python
# In frameworks/crewai/generator.py
_CREWAI_TEMPLATE = Template(textwrap.dedent("""
    \"\"\"Auto‑generated CrewAI script.\"\"\"
    from crewai import Agent as CrewAgent, Task as CrewTask, Crew

    {% for agent in agents %}
    {{ agent.id }} = CrewAgent(role="{{ agent.role }}", ...)
    {% endfor %}
    ...
"""))

def _emit_core_code(self, workflow, settings):
    return _CREWAI_TEMPLATE.render(agents=workflow.agents, tasks=workflow.tasks)
```

**Key Principle**: Separate LLM interaction (for understanding intent) from deterministic code generation (templates).

---

## 4. Development Workflows

### 4.1 Initial Setup

```bash
# Clone repository
git clone https://github.com/ruslanmv/agent-generator.git
cd agent-generator

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install in editable mode with all extras
pip install -e ".[dev,web,openai]"

# Install pre-commit hooks
pre-commit install

# Copy environment template
cp .env.template .env
# Edit .env with your credentials
```

### 4.2 Common Make Commands

```bash
make help            # Show all available targets
make setup           # Create venv + install dev deps
make install         # Editable install (core only)
make dev-install     # Editable install with dev,web,openai extras

make lint            # Run ruff, black --check, isort --check
make format          # Auto-fix with ruff, black, isort
make type            # Run mypy type checking
make test            # Run pytest in parallel

make run PROMPT="Build a research agent" FRAMEWORK=crewai
make web             # Launch Flask dev server

make docs            # MkDocs live-reload at http://localhost:8000
make docs-build      # Build static docs into site/
make docs-deploy     # Deploy to GitHub Pages

make dist            # Build wheel + sdist
make clean           # Remove caches + build artifacts
```

### 4.3 Running the CLI

```bash
# Basic usage (outputs to stdout)
agent-generator "Create a research assistant" --framework crewai

# Save to file with MCP wrapper
agent-generator \
  "Create a customer service team" \
  --framework langgraph \
  --provider openai \
  --mcp \
  --output team.py

# Dry-run (no LLM call)
agent-generator "Test workflow" --framework watsonx_orchestrate --dry-run

# Cost estimation
agent-generator "Prompt" --framework crewai --show-cost
```

### 4.4 Running the Web UI

```bash
# Development server
make web
# OR
FLASK_APP=agent_generator.web FLASK_ENV=development flask run

# Visit http://localhost:5000
```

### 4.5 Running via Docker

```bash
# Build image
docker build -t agent-generator .

# Run web server
docker run -p 8000:8000 \
  -e WATSONX_API_KEY=your-key \
  -e WATSONX_PROJECT_ID=your-project-id \
  agent-generator

# Visit http://localhost:8000
```

---

## 5. Code Quality & Standards

### 5.1 Code Style

- **Formatter**: `black` (line length 88)
- **Linter**: `ruff` (includes flake8 rules, ignore F841)
- **Import Sorting**: `isort` with `--profile black`
- **Type Checker**: `mypy` (enabled in pre-commit)

### 5.2 Pre-commit Hooks

Configured in `.pre-commit-config.yaml:5-32`:

1. **black** (v24.4.2) - Auto-format
2. **ruff** (v0.4.7) - Lint with `--fix`
3. **isort** (v5.13.2) - Sort imports
4. **mypy** (v1.10.0) - Type checking

**Run manually**: `pre-commit run --all-files`

### 5.3 Docstring Conventions

- Use triple-quoted docstrings for modules, classes, functions
- Follow NumPy/Google style for parameters and returns
- See examples in `src/agent_generator/frameworks/base.py:67-90`

### 5.4 File Header Convention

All source files use comment-based headers:

```python
# ────────────────────────────────────────────────────────────────
#  src/agent_generator/<module_name>.py
# ────────────────────────────────────────────────────────────────
"""
Module docstring explaining purpose.
"""
```

### 5.5 Imports

Always use absolute imports from package root:

```python
from agent_generator.config import Settings, get_settings
from agent_generator.frameworks import FRAMEWORKS
from agent_generator.providers import PROVIDERS
```

Use `from __future__ import annotations` for forward references.

---

## 6. Testing

### 6.1 Test Structure

```
tests/
├── __init__.py
├── test_cli.py                          # CLI command tests
├── test_watsonx_provider.py             # Provider integration tests
├── to_test_models.py                    # Model validation tests (WIP)
└── frameworks/
    ├── to_test_crewai_generator.py      # Framework generator tests (WIP)
    └── ...
```

**Note**: Many tests are prefixed with `to_test_*` indicating work-in-progress.

### 6.2 Running Tests

```bash
# Run all tests in parallel
make test
# OR
pytest -n auto -v

# Run specific test file
pytest tests/test_cli.py -v

# Run with coverage
pytest --cov=agent_generator --cov-report=html
```

### 6.3 CI/CD Pipeline

**File**: `.github/workflows/ci.yml`

**Matrix**: Python 3.10, 3.11, 3.12

**Steps**:
1. Checkout code
2. Set up Python with pip cache
3. Install `pip install -e ".[dev,web,openai]"`
4. Run `make lint` (ruff, black --check)
5. ~~Run `make type`~~ (commented out)
6. ~~Run `make test`~~ (commented out)

**Release Pipeline**: `.github/workflows/release.yml`
- Triggered on version tags (e.g., `v0.1.2`)
- Builds wheel + sdist
- Publishes to PyPI

**Docker Pipeline**: `.github/workflows/docker-publish.yml`
- Builds and pushes Docker image to registry

---

## 7. Extension Points

### 7.1 Adding a New Framework

1. **Create generator file**:
   ```bash
   mkdir -p src/agent_generator/frameworks/my_framework
   touch src/agent_generator/frameworks/my_framework/__init__.py
   touch src/agent_generator/frameworks/my_framework/generator.py
   ```

2. **Implement generator**:
   ```python
   # In frameworks/my_framework/generator.py
   from agent_generator.frameworks.base import BaseFrameworkGenerator
   from agent_generator.config import Settings
   from agent_generator.models.workflow import Workflow

   class MyFrameworkGenerator(BaseFrameworkGenerator):
       framework = "my_framework"  # Registry key
       file_extension = "py"       # or "yaml"

       def _emit_core_code(self, workflow: Workflow, settings: Settings) -> str:
           # Return generated code as string
           return "# Generated code..."
   ```

3. **Auto-registration**: The `__init_subclass__` hook automatically adds it to `FRAMEWORKS` dict.

4. **Import in package**: Add to `src/agent_generator/frameworks/__init__.py`:
   ```python
   from .my_framework.generator import MyFrameworkGenerator
   ```

### 7.2 Adding a New Provider

1. **Create provider file**:
   ```bash
   touch src/agent_generator/providers/my_provider.py
   ```

2. **Implement provider**:
   ```python
   from agent_generator.providers.base import BaseProvider

   class MyProvider(BaseProvider):
       name = "my_provider"
       PRICING_PER_1K = (0.001, 0.002)  # (prompt, completion) per 1K tokens

       def generate(self, prompt: str, **kwargs) -> str:
           # Call your LLM API
           return response_text
   ```

3. **Register**: Import in `src/agent_generator/providers/__init__.py`

4. **Update Settings**: Add credentials to `config.py` if needed

### 7.3 Customizing Prompts

Edit Jinja templates in `src/agent_generator/utils/prompts.py` to modify how the workflow is presented to the LLM.

### 7.4 Adding Tools to Agents

Modify `src/agent_generator/models/agent.py:54-68` `Tool` model and update parser in `utils/parser.py` to extract tool definitions from natural language.

---

## 8. Important Conventions for AI Assistants

### 8.1 DO NOT Modify Without Reading First

- **ALWAYS** read files before editing them
- Use `Read` tool on any file you plan to modify
- Understand the existing code structure and patterns

### 8.2 Preserve Design Patterns

- **Registry pattern**: Don't manually update `FRAMEWORKS` or `PROVIDERS` - rely on `__init_subclass__`
- **Template-based generation**: Keep LLM interaction separate from code generation
- **Pydantic models**: Use for all data structures, not plain dicts
- **Settings singleton**: Use `get_settings()`, don't create multiple `Settings()` instances

### 8.3 File Naming Conventions

- Framework generators: `frameworks/<name>/generator.py`
- Providers: `providers/<name>_provider.py`
- Tests: `tests/test_<module>.py` or `tests/to_test_<module>.py` for WIP
- Models: `models/<entity>.py` (singular noun)

### 8.4 Code Generation Guidelines

When modifying framework generators:
- Use `textwrap.dedent()` for multi-line templates
- Strip leading/trailing whitespace appropriately
- Ensure generated code is runnable without modification
- Include proper imports in generated code
- Add docstrings to generated classes/functions

### 8.5 Environment Variables

- **Prefix convention**: All app settings use `AGENTGEN_` prefix
- **Credential variables**: Provider-specific (no prefix), e.g., `WATSONX_API_KEY`
- **Never commit**: `.env` is in `.gitignore`
- **Always provide template**: Update `.env.template` when adding new vars

### 8.6 Error Handling

- Validate credentials early with helpful error messages (see `cli.py:120-141`)
- Use `typer.Exit(code=1)` for CLI errors
- Provide copy-pasteable fix instructions in error messages
- Catch `SettingsError` from Pydantic and display user-friendly messages

### 8.7 MCP Server Convention

- MCP wrapper only applies to Python outputs (`file_extension == "py"`)
- Expects generated code to expose `main()` function
- Uses port from `settings.mcp_default_port` (default 8080)
- See implementation in `frameworks/base.py:104-142`

### 8.8 Commit Message Style

Based on repository history:
- Use imperative mood: "Add feature" not "Added feature"
- Be concise but descriptive
- Example: "Fix .env loading", "Add OpenAI provider support"

### 8.9 Version Management

- Update version in **three places** when releasing:
  1. `pyproject.toml:11` - `version = "0.1.2"`
  2. `cli.py:56` - `VERSION = "0.1.2"`
  3. Create git tag: `git tag v0.1.2`

---

## 9. Common Patterns & Examples

### 9.1 Loading Settings

```python
from agent_generator.config import get_settings

settings = get_settings()  # Cached singleton
print(settings.provider)   # "watsonx" or "openai"
print(settings.model)      # Provider-specific default
```

### 9.2 Using Framework Generators

```python
from agent_generator.frameworks import FRAMEWORKS
from agent_generator.models.workflow import Workflow

workflow = Workflow(agents=[...], tasks=[...], edges=[...])
generator = FRAMEWORKS["crewai"]()
code = generator.generate_code(workflow, settings, mcp=True)
```

### 9.3 Calling LLM Providers

```python
from agent_generator.providers import PROVIDERS

provider_cls = PROVIDERS["watsonx"]
provider = provider_cls(settings)
response = provider.generate("Your prompt here")
```

### 9.4 Parsing Natural Language

```python
from agent_generator.utils.parser import parse_natural_language_to_workflow

workflow = parse_natural_language_to_workflow(
    "Create a research assistant that summarizes papers"
)
print(workflow.agents)  # List of Agent objects
print(workflow.tasks)   # List of Task objects
```

---

## 10. Troubleshooting & FAQ

### 10.1 Missing Environment Variables

**Symptom**: CLI exits with "⚠️ Missing environment variables"

**Solution**:
1. Copy `.env.template` to `.env`
2. Fill in your credentials
3. Ensure `.env` is in repository root (same dir as `pyproject.toml`)

### 10.2 Import Errors for OpenAI

**Symptom**: `ImportError: OpenAI provider requires 'openai' package`

**Solution**: Install with OpenAI extra:
```bash
pip install -e ".[openai]"
```

### 10.3 Pre-commit Hook Failures

**Symptom**: Commit blocked by `black`, `ruff`, or `isort`

**Solution**: Run `make format` to auto-fix, then re-commit

### 10.4 Mypy Type Errors

**Note**: Mypy checks are currently commented out in CI (`.github/workflows/ci.yml:51-52`)

**Solution**: Run `make type` locally and fix errors incrementally

### 10.5 Test Failures

**Note**: Many tests are prefixed `to_test_*` (WIP) and not run in CI

**Solution**: Focus on `test_*.py` files for active tests

---

## 11. Quick Reference

### 11.1 Key Commands

```bash
# Development
make setup           # Initial setup
make dev-install     # Install with all extras
make lint            # Check code quality
make format          # Auto-fix formatting
make test            # Run tests

# Usage
agent-generator "Prompt" -f crewai -o output.py
make run PROMPT="..." FRAMEWORK=crewai
make web             # Web UI

# Documentation
make docs            # Live docs server
make docs-deploy     # Deploy to GitHub Pages
```

### 11.2 Important Files

| File | Purpose |
|------|---------|
| `pyproject.toml` | Dependencies, build config, metadata |
| `Makefile` | Development task shortcuts |
| `.env.template` | Environment variable template |
| `.pre-commit-config.yaml` | Code quality hooks |
| `src/agent_generator/cli.py` | CLI entry point |
| `src/agent_generator/config.py` | Settings & env loading |
| `src/agent_generator/frameworks/base.py` | Framework registry |
| `src/agent_generator/providers/base.py` | Provider registry |

### 11.3 Registry Keys

**Frameworks**: `crewai`, `crewai_flow`, `langgraph`, `react`, `watsonx_orchestrate`

**Providers**: `watsonx`, `openai`

### 11.4 Environment Variables

**Required for WatsonX**:
- `WATSONX_API_KEY`
- `WATSONX_PROJECT_ID`
- `WATSONX_URL` (default: `https://us-south.ml.cloud.ibm.com`)

**Required for OpenAI**:
- `OPENAI_API_KEY`

**Optional Overrides**:
- `AGENTGEN_PROVIDER` (default: `watsonx`)
- `AGENTGEN_MODEL` (provider-specific defaults)
- `AGENTGEN_TEMPERATURE` (default: `0.7`)
- `AGENTGEN_MAX_TOKENS` (default: `4096`)
- `AGENTGEN_LOG_LEVEL` (default: `INFO`)
- `AGENTGEN_MCP_DEFAULT_PORT` (default: `8080`)

---

## 12. Additional Resources

- **Documentation**: https://ruslanmv.github.io/agent-generator/
- **GitHub**: https://github.com/ruslanmv/agent-generator
- **PyPI**: https://pypi.org/project/agent-generator/
- **Issues**: https://github.com/ruslanmv/agent-generator/issues
- **License**: Apache License 2.0

---

## 13. Changelog

**v0.1.2** (Current)
- Multi-framework support (5 frameworks)
- WatsonX and OpenAI providers
- MCP server wrapper for Python outputs
- Flask web UI
- Cost estimation
- Docker support

---

**End of CLAUDE.md**

*This document is maintained for AI assistants working on the agent-generator codebase. When making significant architectural changes, update this file accordingly.*
