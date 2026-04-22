# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
uv pip install -e .

# Start the MCP server
uv run main.py

# Run all tests
uv run pytest

# Run a single test
uv run pytest tests/test_document.py::TestBinaryDocumentToMarkdown::test_binary_document_to_markdown_with_docx
```

## Architecture

This is a Python MCP (Model Context Protocol) server that exposes document-processing tools to AI assistants via the `FastMCP` framework.

**Entry point:** `main.py` — creates a `FastMCP` instance and registers tools by calling `mcp.tool()(function)`.

**Tools** live in `tools/` as plain Python functions. Each module groups related tools (e.g. `tools/math.py`, `tools/document.py`). Importing a tool in `main.py` and wrapping it with `mcp.tool()()` is all that's needed to expose it.

**Tests** live in `tests/` with fixture files in `tests/fixtures/`.

## Defining MCP Tools

Tools are plain functions registered at startup. Follow this pattern:

```python
from pydantic import Field

def my_tool(
    param1: str = Field(description="Detailed description of this parameter"),
    param2: int = Field(description="Explain what this parameter does"),
) -> ReturnType:
    """One-line summary.

    Detailed explanation of what the tool does, when to use it (and when not to),
    and usage examples with expected input/output.
    """
    # implementation
```

Then register in `main.py`:

```python
from tools.my_module import my_tool
mcp.tool()(my_tool)
```

Key rules:
- Use `Field(description=...)` from pydantic for every parameter — these descriptions are surfaced to the AI consuming the tool.
- Always apply appropriate types to all function arguments and return values.
- Docstrings must include: one-line summary, detailed explanation, when to use/not use, and examples.
- `binary_document_to_markdown` in `tools/document.py` accepts raw bytes + a file extension string (e.g. `".docx"`, `".pdf"`) and returns markdown text via the `MarkItDown` library. It is implemented but **not yet registered** in `main.py`.
