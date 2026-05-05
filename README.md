Task 1: Install & sanity check
"irm https://astral.sh/uv/install.ps1 | iex" to install
uv --version for check

Task 2: Create a clean project using uv
mkdir uv-playground
cd uv-playground

Task 3: Create and use a virtual environment
uv venv
.venv\Scripts\activate

Task 4: Install packages (core skill)
uv add numpy pandas

Task 5: Understand dependency locking
uv sync

Task 6: Remove a dependency
uv remove pandas

Task 7: Run a Python script via uv
uv run python main.py

Task 8: Try installing a dev dependency
uv add --dev pytest

Task 9: Compare with old workflow (IMPORTANT)
| Old Way          | uv Way         |
| ---------------- | -------------- |
| requirements.txt | pyproject.toml |
| pip install      | uv add         |
| pip freeze       | uv.lock        |
| virtualenv       | uv venv        |

