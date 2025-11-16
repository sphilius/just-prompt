# CLAUDE.md - AI Assistant Guide for Just Prompt

**Version:** 1.0
**Last Updated:** 2025-11-16
**Purpose:** Guide for AI assistants (Claude, GPT-4, etc.) working on the Just Prompt codebase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Architecture](#codebase-architecture)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Testing Guidelines](#testing-guidelines)
6. [Common Tasks](#common-tasks)
7. [Provider Integration](#provider-integration)
8. [Troubleshooting](#troubleshooting)
9. [File Reference](#file-reference)

---

## Project Overview

### What is Just Prompt?

Just Prompt is an MCP (Model Control Protocol) server that provides unified access to multiple LLM providers. It's designed to be lightweight, fast, and easy to use.

### Core Principles

1. **Unified Interface** - All providers expose the same interface
2. **Atoms & Molecules** - Low-level components (atoms) compose into high-level tools (molecules)
3. **Real Tests** - No mocked tests; all tests make real API calls
4. **Clear Documentation** - Every function has a docstring
5. **Graceful Degradation** - Continue working even if some providers fail

### Key Technologies

- **Python 3.12+** - Modern Python with type hints
- **uv** - Fast Python package manager (replaces pip/poetry)
- **MCP SDK** - Model Control Protocol framework
- **Pydantic** - Data validation and serialization
- **pytest** - Testing framework

---

## Codebase Architecture

### Directory Structure

```
src/just_prompt/
├── __init__.py                 # Package initialization
├── __main__.py                 # CLI entry point (~70 lines)
├── server.py                   # MCP server (~260 lines)
│
├── atoms/                      # Low-level components
│   ├── llm_providers/          # Individual provider implementations
│   │   ├── openai.py          # OpenAI provider (~180 lines)
│   │   ├── anthropic.py       # Anthropic provider (~185 lines)
│   │   ├── gemini.py          # Google Gemini provider (~150 lines)
│   │   ├── groq.py            # Groq provider
│   │   ├── deepseek.py        # DeepSeek provider
│   │   └── ollama.py          # Ollama provider
│   │
│   └── shared/                 # Shared utilities
│       ├── data_types.py      # Enums and Pydantic models
│       ├── model_router.py    # Request routing logic (~210 lines)
│       ├── utils.py           # Utility functions
│       └── validator.py       # Validation logic (~120 lines)
│
├── molecules/                  # High-level composed functionality
│   ├── prompt.py              # Basic prompt tool (~105 lines)
│   ├── prompt_from_file.py    # Prompt from file
│   ├── prompt_from_file_to_file.py  # File to file workflow
│   ├── ceo_and_board_prompt.py      # CEO decision tool (~150 lines)
│   ├── list_models.py         # List models tool
│   └── list_providers.py      # List providers tool
│
└── tests/                      # Test suite (15 test files)
    ├── atoms/
    │   ├── llm_providers/      # 6 provider test files
    │   └── shared/             # 3 shared utility test files
    └── molecules/              # 6 molecule test files
```

### Architectural Patterns

#### 1. Atoms & Molecules Pattern

**Atoms** are the smallest, indivisible components:
- Provider implementations (openai.py, anthropic.py, etc.)
- Shared utilities (utils.py, validator.py, etc.)
- Each atom should do ONE thing well

**Molecules** compose atoms into higher-level functionality:
- Tools exposed via MCP (prompt, ceo_and_board, etc.)
- Orchestrate multiple atoms
- Handle business logic

**Benefits:**
- Easy to test (test atoms independently)
- Easy to extend (add new atoms without changing molecules)
- Clear separation of concerns

#### 2. Provider Abstraction Pattern

Every provider module must implement:
```python
def prompt(text: str, model: str) -> str:
    """Send a prompt to the provider and return the response."""
    pass

def list_models() -> list[str]:
    """List all available models from the provider."""
    pass
```

This ensures consistency across providers.

#### 3. Router Pattern

`model_router.py` centralizes all request routing:
- Parses provider:model format
- Validates model exists
- Routes to correct provider
- Handles model correction ("magic" feature)

**Flow:**
```
User request → Router → Validator → Provider → Response
```

---

## Development Workflows

### Setting Up Development Environment

```bash
# Clone repository
git clone https://github.com/disler/just-prompt.git
cd just-prompt

# Install dependencies
uv sync

# Set up environment variables
cp .env.sample .env
# Edit .env with your API keys

# Run tests to verify setup
uv run pytest
```

### Running the Server

```bash
# Start MCP server with default models
uv run just-prompt

# Start with custom default models
uv run just-prompt --default-models "openai:gpt-4o,anthropic:claude-3-5-sonnet"

# Get help
uv run just-prompt --help
```

### Development Cycle

1. **Read Specifications** - Check `specs/` directory for requirements
2. **Write Tests First** - Add test in appropriate `tests/` directory
3. **Implement Feature** - Add code in atoms or molecules
4. **Run Tests** - `uv run pytest <test_file>`
5. **Update Documentation** - Update README.md if needed
6. **Commit** - Use clear, descriptive commit messages

### Git Workflow

```bash
# Current branch
git status

# Create feature branch
git checkout -b feature/your-feature-name

# Make changes and commit
git add .
git commit -m "feat: Add new feature"

# Push to remote
git push -u origin feature/your-feature-name
```

---

## Key Conventions

### Code Style

#### 1. Docstrings

**Every function must have a docstring:**

```python
def prompt(text: str, model: str) -> str:
    """
    Send a prompt to the OpenAI API.

    Args:
        text: The prompt text to send
        model: The model identifier (e.g., "gpt-4o-mini")

    Returns:
        The model's response as a string

    Raises:
        Exception: If the API request fails
    """
    pass
```

#### 2. Type Hints

Always use type hints:

```python
# Good
def split_provider_and_model(model: str) -> tuple[str, str]:
    pass

# Bad
def split_provider_and_model(model):
    pass
```

#### 3. Logging

Use logging for debugging and visibility:

```python
import logging

logger = logging.getLogger(__name__)

# Log important events
logger.info(f"Using model: {model}")
logger.error(f"Failed to connect to {provider}: {str(e)}")
logger.debug(f"Response from API: {response}")
```

#### 4. Error Handling

Always handle errors gracefully:

```python
try:
    response = api_call()
except ProviderError as e:
    logger.error(f"Provider error: {str(e)}")
    raise Exception(f"Failed to get response from {provider}: {str(e)}")
```

### Naming Conventions

#### Files
- `snake_case.py` for all Python files
- Test files: `test_<module_name>.py`

#### Functions
- `snake_case` for function names
- Verbs for actions: `get_api_key()`, `validate_model()`, `list_providers()`

#### Classes
- `PascalCase` for class names
- Example: `ModelProviders`, `PromptRequest`

#### Variables
- `snake_case` for variables
- Descriptive names: `api_key`, `model_name`, `response_text`

#### Constants
- `UPPER_SNAKE_CASE` for constants
- Example: `DEFAULT_TIMEOUT`, `MAX_RETRIES`

### Model Format Convention

**Critical Convention:**

All models MUST be prefixed with provider:
```python
# Correct
"openai:gpt-4o-mini"
"anthropic:claude-3-5-sonnet"
"gemini:gemini-2.0-flash"

# Also correct (short names)
"o:gpt-4o-mini"
"a:claude-3-5-sonnet"
"g:gemini-2.0-flash"

# Incorrect - will raise validation error
"gpt-4o-mini"
"claude-3-5-sonnet"
```

**Special Suffixes:**

OpenAI Reasoning Effort:
```python
"openai:o3:high"      # High reasoning effort
"o:o4-mini:medium"    # Medium reasoning effort
"o:o3-mini:low"       # Low reasoning effort
```

Anthropic Extended Thinking:
```python
"anthropic:claude-3-7-sonnet-20250219:4k"   # 4096 thinking tokens
"a:claude-3-7-sonnet-20250219:8000"         # 8000 thinking tokens
```

Gemini Thinking Budget:
```python
"gemini:gemini-2.5-flash-preview-04-17:4k"  # 4096 thinking budget
"g:gemini-2.5-flash-preview-04-17:8000"     # 8000 thinking budget
```

### Provider Enum Usage

```python
from src.just_prompt.atoms.shared.data_types import ModelProviders

# Get provider from name
provider = ModelProviders.from_name("openai")  # or "o"
print(provider.full_name)  # "openai"
print(provider.short_name) # "o"

# Iterate all providers
for provider in ModelProviders:
    print(f"{provider.full_name} ({provider.short_name})")
```

---

## Testing Guidelines

### Test Philosophy

1. **Real API Calls** - No mocked tests; all tests make real API calls
2. **Simple Queries** - Use "What is the capital of France?" for basic tests
3. **Case Insensitive** - Assertions should be case-insensitive
4. **Environment Variables** - Use `load_dotenv()` in tests

### Writing Tests

#### Basic Provider Test

```python
import pytest
from dotenv import load_dotenv
from src.just_prompt.atoms.llm_providers import openai

load_dotenv()

def test_openai_prompt():
    """Test OpenAI prompt function with a simple query."""
    text = "What is the capital of France?"
    model = "gpt-4o-mini"

    response = openai.prompt(text, model)

    assert response is not None
    assert len(response) > 0
    assert "paris" in response.lower()

def test_openai_list_models():
    """Test OpenAI list_models function."""
    models = openai.list_models()

    assert isinstance(models, list)
    assert len(models) > 0
    assert any("gpt-4o" in model for model in models)
```

#### Testing Molecules

```python
def test_prompt_multiple_models():
    """Test prompt with multiple models in parallel."""
    from src.just_prompt.molecules.prompt import prompt

    text = "What is 2+2?"
    models = ["o:gpt-4o-mini", "a:claude-3-5-haiku"]

    responses = prompt(text, models)

    assert len(responses) == 2
    assert all(isinstance(r, str) for r in responses)
    assert all("4" in r.lower() for r in responses)
```

### Running Tests

```bash
# Run all tests
uv run pytest

# Run specific test file
uv run pytest src/just_prompt/tests/atoms/llm_providers/test_openai.py

# Run specific test function
uv run pytest src/just_prompt/tests/atoms/llm_providers/test_openai.py::test_openai_prompt

# Run with verbose output
uv run pytest -v

# Run with output capture disabled (see print statements)
uv run pytest -s
```

### Test Models

Use these models for testing (they're fast and cheap):

```python
TEST_MODELS = {
    "openai": "gpt-4o-mini",
    "anthropic": "claude-3-5-haiku",
    "gemini": "gemini-2.0-flash",
    "groq": "qwen-2.5-32b",
    "deepseek": "deepseek-coder",
    "ollama": "gemma3:12b"
}
```

---

## Common Tasks

### Adding a New Provider

1. **Create provider file** in `src/just_prompt/atoms/llm_providers/`:

```python
# src/just_prompt/atoms/llm_providers/newprovider.py
import logging
import os

logger = logging.getLogger(__name__)

def prompt(text: str, model: str) -> str:
    """Send a prompt to NewProvider and return the response."""
    api_key = os.getenv("NEWPROVIDER_API_KEY")
    if not api_key:
        raise Exception("NEWPROVIDER_API_KEY not found")

    # Implementation here
    pass

def list_models() -> list[str]:
    """List all available models from NewProvider."""
    # Implementation here
    pass
```

2. **Update ModelProviders enum** in `src/just_prompt/atoms/shared/data_types.py`:

```python
class ModelProviders(Enum):
    # ... existing providers ...
    NEWPROVIDER = ("newprovider", "n")
```

3. **Update model_router.py** to handle the new provider

4. **Add tests** in `src/just_prompt/tests/atoms/llm_providers/test_newprovider.py`

5. **Update README.md** with new provider documentation

6. **Update .env.sample** with new API key

### Adding a New Tool

1. **Create molecule file** in `src/just_prompt/molecules/`:

```python
# src/just_prompt/molecules/new_tool.py
def new_tool(param1: str, param2: list[str]) -> list[str]:
    """
    Description of what this tool does.

    Args:
        param1: Description
        param2: Description

    Returns:
        Description of return value
    """
    # Implementation
    pass
```

2. **Register tool in server.py**:

```python
@server.list_tools()
async def list_tools() -> list[types.Tool]:
    return [
        # ... existing tools ...
        types.Tool(
            name="new_tool",
            description="Description of the new tool",
            inputSchema={
                "type": "object",
                "properties": {
                    "param1": {"type": "string"},
                    "param2": {"type": "array", "items": {"type": "string"}}
                },
                "required": ["param1"]
            }
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[types.TextContent]:
    if name == "new_tool":
        result = new_tool(
            arguments.get("param1"),
            arguments.get("param2", [])
        )
        return [types.TextContent(type="text", text=str(result))]
```

3. **Add tests** in `src/just_prompt/tests/molecules/test_new_tool.py`

4. **Update README.md** with tool documentation

### Adding Support for a Special Feature (like Reasoning Effort)

1. **Update provider file** (e.g., `openai.py`):

```python
def prompt(text: str, model: str) -> str:
    """Send a prompt with optional reasoning suffix."""

    # Check for special suffix
    if ":" in model:
        base_model, suffix = model.rsplit(":", 1)
        if suffix in ["low", "medium", "high"]:
            # Handle reasoning effort
            return prompt_with_reasoning(text, base_model, suffix)

    # Normal prompt
    return normal_prompt(text, model)
```

2. **Add tests** for the special feature

3. **Document in README.md** with examples

### Updating Default Models

Edit `.mcp.json`:

```json
{
  "mcpServers": {
    "just-prompt": {
      "type": "stdio",
      "command": "uv",
      "args": [
        "--directory", ".",
        "run", "just-prompt",
        "--default-models",
        "openai:o3:high,anthropic:claude-3-7-sonnet-20250219:4k"
      ]
    }
  }
}
```

---

## Provider Integration

### Provider File Structure

Every provider file follows this structure:

```python
"""
Provider name provider implementation.

This module provides functions to interact with the Provider API.
"""

import logging
import os
from typing import Optional

logger = logging.getLogger(__name__)

def prompt(text: str, model: str) -> str:
    """
    Send a prompt to Provider and return the response.

    Args:
        text: The prompt text
        model: The model identifier

    Returns:
        The model's response

    Raises:
        Exception: If API call fails
    """
    # 1. Get API key
    api_key = os.getenv("PROVIDER_API_KEY")
    if not api_key:
        raise Exception("PROVIDER_API_KEY not found in environment")

    # 2. Initialize client
    client = ProviderClient(api_key=api_key)

    # 3. Make API call
    try:
        response = client.chat.completions.create(
            model=model,
            messages=[{"role": "user", "content": text}]
        )
        return response.choices[0].message.content
    except Exception as e:
        logger.error(f"Provider API error: {str(e)}")
        raise Exception(f"Failed to get response from Provider: {str(e)}")

def list_models() -> list[str]:
    """
    List all available models from Provider.

    Returns:
        List of model identifiers
    """
    api_key = os.getenv("PROVIDER_API_KEY")
    if not api_key:
        logger.warning("PROVIDER_API_KEY not found, returning hardcoded list")
        return ["model-1", "model-2"]  # Fallback list

    try:
        client = ProviderClient(api_key=api_key)
        models = client.models.list()
        return [model.id for model in models.data]
    except Exception as e:
        logger.error(f"Failed to list models: {str(e)}")
        return ["model-1", "model-2"]  # Fallback list
```

### API Key Management

```python
from src.just_prompt.atoms.shared.utils import get_api_key

# Get API key with validation
api_key = get_api_key("OPENAI")  # Returns OPENAI_API_KEY from env

# Check if provider is available
from src.just_prompt.atoms.shared.validator import is_provider_available

if is_provider_available("openai"):
    # Provider can be used
    pass
```

### Model Validation

```python
from src.just_prompt.atoms.shared.validator import validate_model

# Validate model exists for provider
is_valid = validate_model("openai", "gpt-4o-mini")  # Returns True/False
```

### Model Correction (Magic Feature)

The model router includes automatic model name correction:

```python
# User provides: "openai:gpt4omini" (typo)
# Router detects model not in list
# Router uses first default model to find closest match
# Router corrects to: "openai:gpt-4o-mini"
# Logs: "Corrected 'gpt4omini' to 'gpt-4o-mini' for provider openai"
```

**Key Points:**
- Only triggers if model not found in provider's list
- Uses LLM (first default model) to find closest match
- Logs correction details
- Configurable via `--default-models` CLI argument

---

## Troubleshooting

### Common Issues

#### 1. API Key Not Found

**Error:**
```
Exception: OPENAI_API_KEY not found in environment
```

**Solution:**
```bash
# Create .env file
cp .env.sample .env

# Add your API key
echo "OPENAI_API_KEY=sk-..." >> .env

# Verify it's loaded
uv run python -c "from dotenv import load_dotenv; import os; load_dotenv(); print(os.getenv('OPENAI_API_KEY'))"
```

#### 2. Model Not Found

**Error:**
```
Model 'gpt-5' not found for provider 'openai'
```

**Solution:**
- Check model name spelling
- List available models: `python list_models.py openai`
- Use model correction by providing default models

#### 3. Provider Unavailable

**Error:**
```
Provider 'ollama' is not available
```

**Solution:**
- Check if Ollama is running: `curl http://localhost:11434`
- Start Ollama: `ollama serve`
- Verify OLLAMA_HOST in .env

#### 4. Test Failures

**Error:**
```
AssertionError: assert 'paris' in ''
```

**Solution:**
- Check API key is valid
- Check internet connection
- Check provider service status
- Try with a different model

### Debugging Tips

#### Enable Debug Logging

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

#### Print Provider Response

```python
# In provider file
logger.debug(f"Raw response: {response}")
```

#### Test Provider Directly

```python
# Test OpenAI directly
from src.just_prompt.atoms.llm_providers.openai import prompt
response = prompt("Hello", "gpt-4o-mini")
print(response)
```

#### Check Environment Variables

```python
import os
from dotenv import load_dotenv

load_dotenv()
print(f"OpenAI Key: {os.getenv('OPENAI_API_KEY')[:10]}...")
```

---

## File Reference

### Critical Files

#### `src/just_prompt/__main__.py`
- **Purpose:** CLI entry point
- **Key Functions:** `main()`, argument parsing
- **When to Edit:** Adding CLI arguments

#### `src/just_prompt/server.py`
- **Purpose:** MCP server implementation
- **Key Functions:** `serve()`, tool registration, tool handlers
- **When to Edit:** Adding new tools, modifying server behavior

#### `src/just_prompt/atoms/shared/model_router.py`
- **Purpose:** Central request routing
- **Key Functions:** `route_prompt()`, model validation, correction
- **When to Edit:** Changing routing logic, adding provider support

#### `src/just_prompt/atoms/shared/data_types.py`
- **Purpose:** Data models and enums
- **Key Classes:** `ModelProviders`, `PromptRequest`, etc.
- **When to Edit:** Adding providers, modifying data structures

#### `src/just_prompt/atoms/shared/utils.py`
- **Purpose:** Utility functions
- **Key Functions:** `split_provider_and_model()`, `get_api_key()`
- **When to Edit:** Adding helper functions

#### `src/just_prompt/atoms/shared/validator.py`
- **Purpose:** Validation logic
- **Key Functions:** `validate_model()`, `is_provider_available()`
- **When to Edit:** Adding validation rules

### Provider Files

Each provider file (`openai.py`, `anthropic.py`, etc.):
- **Must implement:** `prompt()`, `list_models()`
- **Should handle:** Special features (reasoning, thinking, etc.)
- **Should include:** Graceful error handling, logging

### Molecule Files

Each molecule file (`prompt.py`, `ceo_and_board_prompt.py`, etc.):
- **Purpose:** High-level tool implementation
- **Pattern:** Use atoms to compose functionality
- **Should handle:** Parallel processing, file I/O, orchestration

### Test Files

Each test file (`test_*.py`):
- **Naming:** `test_<module_name>.py`
- **Location:** Mirror source structure in `tests/`
- **Pattern:** Use real API calls, simple queries, case-insensitive assertions

---

## Best Practices for AI Assistants

### When Reading Code

1. **Start with specs/** - Understand original requirements
2. **Read README.md** - Understand user-facing documentation
3. **Check UPDATES.md** - Understand current state
4. **Review architecture** - Understand atoms vs molecules
5. **Read relevant tests** - Understand expected behavior

### When Writing Code

1. **Follow existing patterns** - Mirror existing code structure
2. **Add tests first** - Write test before implementation
3. **Document everything** - Add docstrings to all functions
4. **Log important events** - Use logging for debugging
5. **Handle errors gracefully** - Don't let exceptions crash the server

### When Making Changes

1. **Run tests** - `uv run pytest` before and after changes
2. **Update documentation** - Keep README.md in sync
3. **Follow conventions** - Use established naming patterns
4. **Test manually** - Try the MCP server with changes
5. **Commit clearly** - Use descriptive commit messages

### When Adding Features

1. **Check specs/** - See if it's already specified
2. **Plan architecture** - Atoms or molecules?
3. **Write tests** - Define expected behavior
4. **Implement** - Follow existing patterns
5. **Document** - Update README.md and docstrings
6. **Validate** - Run full test suite

---

## Quick Reference Commands

```bash
# Setup
uv sync                          # Install dependencies
cp .env.sample .env              # Create environment file

# Testing
uv run pytest                    # Run all tests
uv run pytest -v                 # Verbose output
uv run pytest -s                 # Show print statements
uv run pytest <file>             # Run specific test file

# Running
uv run just-prompt               # Start server
uv run just-prompt --help        # Show help

# Utilities
python list_models.py openai     # List OpenAI models
git status                       # Check git status
git log --oneline -10            # Recent commits

# Development
uv run pytest tests/atoms/       # Test atoms only
uv run pytest tests/molecules/   # Test molecules only
```

---

## Resources

### Documentation
- **README.md** - User documentation
- **UPDATES.md** - Repository status and roadmap
- **specs/** - Original specifications
- **ai_docs/** - Provider details and examples

### External Resources
- [MCP Documentation](https://modelcontextprotocol.io/)
- [OpenAI API Docs](https://platform.openai.com/docs)
- [Anthropic API Docs](https://docs.anthropic.com/)
- [Google AI Studio](https://ai.google.dev/)
- [Groq Documentation](https://console.groq.com/docs)

### Community
- [GitHub Repository](https://github.com/disler/just-prompt)
- [YouTube Channel](https://www.youtube.com/@indydevdan)
- [AI Coding Course](https://agenticengineer.com/principled-ai-coding)

---

## Version History

### v1.0 (2025-11-16)
- Initial CLAUDE.md creation
- Comprehensive codebase documentation
- Development workflows and conventions
- Testing guidelines and best practices

---

## Contributing

When contributing to this project as an AI assistant:

1. **Understand the context** - Read UPDATES.md and relevant specs
2. **Follow conventions** - Use established patterns
3. **Test thoroughly** - Add and run tests
4. **Document clearly** - Update docs and add docstrings
5. **Communicate changes** - Explain what and why

---

**Remember:** This is a production codebase. Changes should be careful, well-tested, and well-documented. When in doubt, ask for clarification or review the existing code for patterns to follow.
