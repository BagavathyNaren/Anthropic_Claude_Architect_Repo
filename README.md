# Anthropic Claude Interactive Tutorials & Projects

This repository is a comprehensive collection of tutorials, reference implementations, and practical projects using the Anthropic Claude API, Prompt Engineering best practices, Model Control Protocol (MCP), and related integrations. It serves as both a learning resource and a foundation for building agentic and LLM-powered applications.

## Project Overview

The repository consists of multiple specialized modules:
- **Jupyter Notebook Tutorials**: A comprehensive numbered series of 33+ guides ranging from basic API requests to advanced RAG (Retrieval-Augmented Generation), function calling, prompt evaluations, and code-based grading.
- **app_starter**: A Python package implementing various document format conversions and processing tools, exposed via an MCP (Model Context Protocol) server interface.
- **cli_project**: A command-line interface (CLI) chat application integrating the Anthropic API, document retrieval, and extensible MCP tool components.
- **Reference Material**: Core PDFs and documents like the *Anthropic Claude The Architect's Playbook*, certification guides, and API configuration manuals.

## Directory Structure
```
root
├── app_starter/                   # Document Tools MCP package
├── cli_project/                   # MCP Chat CLI application
├── images/                        # Visual assets for notebooks/documentation
├── *.ipynb                        # 30+ interactive step-by-step tutorials
├── *.pdf / *.docx / *.csv / *.png # Reference manuals and dataset files
├── .env / .gitignore              # Environment configurations
└── main.py / notes.md / dataset.json # Additional utility & data scripts
```

## Major Files and Modules Description

### 1. Interactive Notebooks (`*.ipynb`)
A systematic course progressing from basics to advanced LLM implementations:
- **001-009**: Core fundamentals (API requests, system prompts, temperature, streaming, structured JSON output, prompt evaluations, grading by model).
- **10-14**: Prompt formatting guides (being clear & direct, specific, XML tagging).
- **15-21**: Tool Calling & Agents (defining tool schemas, multi-turn conversations, text editors, web searches).
- **22-26**: RAG Pipeline (chunking, embeddings, VectorDBs, BM25, hybrid multi-index search).
- **27-33**: Advanced capabilities (thinking, vision/image support, PDF parsing, citations, caching, and code execution API).

### 2. `cli_project/` (MCP Chat)
A CLI meant to test interactive Anthropic chat with custom `mcp_server.py` functionalities and `mcp_client.py`. It integrates Anthropic's new capabilities like tool auto-complete and document-based queries (`@doc_id`).

### 3. `app_starter/` (Document Tools)
A Python toolset providing extensible tools for interacting with and generating multiple document endpoints exposing through `uv run main.py`.

### 4. Reference Material
- **Anthropic_ Claude_The Architect_s Playbook.pdf**: Comprehensive architecture manual.
- **Claude Architect.docx**: Associated reference for system integration setups.

## Setup / Installation Instructions

To set up the sub-projects, you need **Python 3.9+**, **uv** (recommended fast package installer), and an **Anthropic API Key**.

**Global Setup:**
Ensure your root environment file `.env` has your key:
```env
ANTHROPIC_API_KEY="sk-ant-xxx..."
CLAUDE_MODEL="claude-3-7-sonnet-20250219"
```

**Running `cli_project`:**
```bash
cd cli_project
uv venv
source .venv/bin/activate
uv pip install -e .
uv run main.py
```

**Running `app_starter`:**
```bash
cd app_starter
uv venv
source .venv/bin/activate
uv pip install -e .
uv run main.py # Starts MCP server
uv run pytest # Runs internal tests
```

**Running the Jupyter Notebooks:**
```bash
pip install jupyterlab anthropic python-dotenv
jupyter lab
```

## Usage Examples

**CLI Project Example:**
Within the CLI application:
```text
> Tell me about @deposition.md
> /summarize deposition.md
```

**Notebook Execution Example:**
In any `001_Requests.ipynb` style notebook, ensure `.env` is loaded via `dotenv`, instantiate the `Anthropic()` client, and stream responses directly to the cells.

## License Information

This repository consists of internal Anthropic tutorials, exercise files, and reference material. Please refer to individual nested `.py` or `pyproject.toml` files for specific distribution licenses. Ensure you properly secure your Anthropic API credentials when cloning or executing any scripts inside public environments.
