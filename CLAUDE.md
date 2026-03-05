# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Project Overview

A minimal Python utility for sending a prompt to multiple OpenAI models simultaneously and comparing their responses. The entire project is a single script (`check_models.py`).

## Repository Structure

```
tools/
├── check_models.py   # Main (and only) script
├── README.md         # Documentation in Chinese
└── CLAUDE.md         # This file
```

## Setup

**Install the only dependency:**
```bash
pip3 install openai
```

**Set the API key:**
```bash
export OPENAI_API_KEY='your-api-key'
```

## Running the Script

```bash
python3 check_models.py
```

This sends the hardcoded `question` to each model in the `models` list and prints each response.

## How the Script Works

- `check_models.py` (16 lines, no classes):
  - Initializes an `OpenAI` client using `OPENAI_API_KEY` from the environment.
  - Iterates over a hardcoded list of models.
  - Sends a hardcoded question via `chat.completions.create`.
  - Prints each model's reply prefixed with the model name.

## Modifying Models or the Test Question

Edit these two lines directly in `check_models.py`:

```python
models = ["gpt-3.5-turbo", "gpt-4o-mini", "gpt-5-nano"]
question = "what is 1 plus 1"
```

## Key Conventions

- **No build system, test suite, or linter** — the project has none; do not add them unless explicitly requested.
- **Procedural style** — the script is intentionally flat with no classes or abstractions.
- **Environment variable for secrets** — the API key must never be hardcoded.
- **No error handling** — the script assumes a valid API key and reachable models; do not add error handling unless asked.
- **No `.gitignore`** — none exists; avoid committing secrets or generated files.

## Git Workflow

- Default development branch: `master`
- Feature/AI branches follow the pattern `claude/<description>-<id>`
- Remote: `origin` (local proxy at `127.0.0.1:56884`)
- Push with: `git push -u origin <branch-name>`

## What Not to Do

- Do not refactor the script into classes or modules unless explicitly asked.
- Do not add dependencies beyond `openai`.
- Do not create configuration files (pyproject.toml, setup.py, etc.) unless asked.
- Do not translate the README from Chinese without being asked.
