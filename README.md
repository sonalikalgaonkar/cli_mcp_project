# MCP Chat

MCP Chat is a command-line interface application that enables interactive chat capabilities with AI models through the Anthropic API. The application supports document retrieval, command-based prompts, and extensible tool integrations via the MCP (Model Control Protocol) architecture.

## Prerequisites

- Python 3.9+
- Anthropic API Key

## Setup

### Step 1: Configure the environment variables

1. Create or edit the `.env` file in the project root and verify that the following variables are set correctly:

```
ANTHROPIC_API_KEY=""  # Enter your Anthropic API secret key
```

### Step 2: Install dependencies

#### Option 1: Setup with uv (Recommended)

[uv](https://github.com/astral-sh/uv) is a fast Python package installer and resolver.

1. Install uv, if not already installed:

```bash
pip install uv
```

2. Create and activate a virtual environment:

```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:

```bash
uv pip install -e .
```

4. Run the project

```bash
uv run main.py
```

#### Option 2: Setup without uv

1. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

2. Install dependencies:

```bash
pip install anthropic python-dotenv prompt-toolkit "mcp[cli]==1.8.0"
```

3. Run the project

```bash
python main.py
```

## Usage

### Basic Interaction

Simply type your message and press Enter to chat with the model.

### Document Retrieval

Use the @ symbol followed by a document ID to include document content in your query:

```
> Tell me about @deposition.md
```

### Commands

Use the / prefix to execute commands defined in the MCP server:

```
> /summarize deposition.md
```

Commands will auto-complete when you press Tab.

## Quick Reference

Run these from the project root (`cli_mcp_project`). Use a normal terminal (not all environments support the interactive `>` prompt).

### Environment

```bash
source ~/.zshrc   # load PATH if `uv` is not found
source .venv/bin/activate
```

If `uv` was installed with `pip install --user uv`:

```bash
export PATH="$HOME/Library/Python/3.9/bin:$PATH"
```

### Setup

| Task | Command |
|------|---------|
| Create virtualenv | `uv venv --python 3.12` |
| Activate virtualenv | `source .venv/bin/activate` |
| Install project | `uv pip install -e .` |

Prefer Python 3.12 for the venv. Plain `uv venv` may pick a newer Python and break some dependencies on `uv run`.

### Run

| Task | Command |
|------|---------|
| Chat app (main entry point) | `uv run main.py` |
| Test MCP client (lists tools) | `uv run mcp_client.py` |
| MCP server only (stdio; waits for a client) | `uv run mcp_server.py` |
| MCP Inspector (browser UI) | `mcp dev mcp_server.py` |
| MCP server via MCP CLI | `mcp run mcp_server.py` |
| Chat app without uv | `python main.py` |
| Main Cmmasnds run | 'uv run main.py' | 'uv run mcp dev mcp_server.py'

`mcp dev` requires Node.js (`npx` on your PATH). Install with Homebrew: `brew install node`.

### Common mistakes

| Wrong | Right |
|-------|-------|
| `mcp uv run main.py` | `uv run main.py` |
| `mcp uv run mcp_server.py` | `mcp dev mcp_server.py` or `uv run mcp_server.py` |

The `mcp` CLI does not have a `uv` subcommand. `mcp` and `uv` are separate tools.

## Development

### Adding New Documents

Edit the `mcp_server.py` file to add new documents to the `docs` dictionary.

### Implementing MCP Features

To fully implement the MCP features:

1. Complete the TODOs in `mcp_server.py`
2. Implement the missing functionality in `mcp_client.py`

### Linting and Typing Check

There are no lint or type checks implemented.
