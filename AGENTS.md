# AGENTS.md

## Cursor Cloud specific instructions

### Repository status

This is a **greenfield deep-learning exploration repository** (see `README.md`). As of
this writing it contains **no application code, dependency manifests, tests, or build
tooling** — only documentation. There is therefore currently **nothing to lint, test,
build, or run** beyond the base Python toolchain described below. Update this section as
real code and services are added.

### Toolchain

- Python `3.12` (`python3`) and `pip` are available on the VM.
- The system Python is PEP 668 "externally managed", so install project dependencies
  into the project virtual environment (`.venv`) rather than the system interpreter.
- `python3-venv` (system package `python3.12-venv`) is required to create the venv and is
  installed at environment-build time.

### Development setup

- A virtual environment lives at `.venv/` (git-ignored). The startup update script
  creates it if missing and installs `requirements.txt` when that file exists.
- Activate it for interactive work: `source .venv/bin/activate`.
- When you introduce Python dependencies, add a `requirements.txt` (or `pyproject.toml`);
  the startup script already installs `requirements.txt` into `.venv` automatically on the
  next session.

### Notes

- No frontend/backend services exist yet, so there are no ports, databases, or caches to
  start.
- For deep-learning work you will likely add a framework (PyTorch / TensorFlow / JAX) plus
  `numpy`; pin these in `requirements.txt` so the update script installs them into `.venv`.
