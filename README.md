# MM RAG Full Stack 1.0

## Project overview

MM RAG Full Stack 1.0 is a Python project scaffold. It is configured for Python **3.12** and uses **uv** to manage the Python version, virtual environment, and project dependencies. The current starter program is `main.py`; it prints a greeting. RAG application functionality and dependencies have not yet been added.

## Prerequisites

- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- Python 3.12 (uv can install it if it is not already available)

## Python version and virtual environment

Run the following commands from the project directory.

List available Python installations:

```bash
uv python list
```

To list Python 3.12 installations specifically:

```bash
uv python list 3.12
```

If Python 3.12 is not installed, install it with:

```bash
uv python install 3.12
```

Create the project virtual environment using Python 3.12:

```bash
uv venv --python 3.12
```

This creates a `.venv` directory in the project by default. The project's `.python-version` file is set to `3.12` as well.

## Install dependencies

Install the dependencies declared in `pyproject.toml` and synchronized with `uv.lock`:

```bash
uv sync
```

No project dependencies are currently declared.

## Run the starter program

Run the current `main.py` entry point with uv:

```bash
uv run python main.py
```

It currently prints:

```text
Hello from mm-rag-full-stack-1-0!
```

## Project files

```text
.
|-- main.py          # Current starter program
|-- pyproject.toml   # Project metadata and dependencies
|-- uv.lock          # Locked dependency resolution
|-- .python-version  # Selects Python 3.12 for uv
`-- README.md        # Project overview and setup instructions
```
