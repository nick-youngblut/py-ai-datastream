# Repository Guidelines

## Project Structure & Module Organization
- `ai_datastream/` is the library code. Core protocol types live in `messages.py`, `stream_parts.py`, and `streamer.py`. Framework integrations are under `ai_datastream/agent/` and `ai_datastream/api/` (e.g., `langgraph`, `fastapi`).
- `tests/` contains unit and integration tests, organized by framework (`tests/langchain/`, `tests/fastapi/`) plus shared helpers like `tests/mock_streamer.py`.
- `external-repos/` is for vendored or reference material and should not be used as import targets for the package.

## Build, Test, and Development Commands
- `uv venv` creates a local virtual environment at `.venv/`.
- `uv pip install -e .` installs the package in editable mode.
- `uv pip install ruff mypy pytest pre-commit pytest-asyncio` installs dev tooling.
- `uv run ruff check .` runs linting and import sorting.
- `uv run mypy .` runs strict type checks.
- `uv run pytest` runs the full test suite.
- `uv run pre-commit run --all-files` runs the same checks as CI hooks.

## Coding Style & Naming Conventions
- Python 3.9+ with type hints required for all defs (mypy is configured strict).
- Indentation: 4 spaces; line length 88 (ruff default in `pyproject.toml`).
- Use `snake_case` for functions/variables and `PascalCase` for classes. Keep module names short and descriptive.
- Prefer small, composable helpers in `ai_datastream/` and keep framework-specific logic within the relevant subpackage.

## Testing Guidelines
- Framework: `pytest` with `pytest-asyncio` for async tests.
- Name tests `test_*.py` and keep test data close to the tests that use it.
- Add/adjust tests when adding a new framework adapter or changing stream parsing behavior.

## Commit & Pull Request Guidelines
- Git history shows short, descriptive subjects (e.g., “updated readme”, “Allow no checkpointer”); no strict convention enforced. Use concise, imperative messages and avoid “WIP”.
- PRs should include a clear description, linked issues if applicable, and passing lint/type/test checks.
- For new framework support, add a dependency group in `pyproject.toml` and a per-framework `README.md` under `ai_datastream/agent/<framework>/` or `ai_datastream/api/<framework>/` with install + usage notes.

## Configuration Tips
- Optional dependency groups are defined in `pyproject.toml` (e.g., `langgraph`, `fastapi`). Install the packages you need with `uv pip install` using the versions shown there.
