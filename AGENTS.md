# AGENTS.md

## Cursor Cloud specific instructions

This is a multi-project learning repository (Complete MLOps BootCamp) with independent tutorial modules. There is no unified root-level dependency management—each subdirectory has its own `requirements.txt`.

### Key projects for development and testing

| Project | Type | Run Command | Port |
|---------|------|-------------|------|
| `ci-cd-ml-project/` | FastAPI ML prediction API | `python3 main.py` (from project dir) | 8005 |
| `ci-cd-python/` | Flask hello-world app | `python3 app.py` (from project dir) | 5000 |

### Running tests

- **ci-cd-ml-project**: `cd ci-cd-ml-project && python3 -m pytest tests/ -v`
- **ci-cd-python**: `cd ci-cd-python && python3 -m pytest tests.py -v`

### Important caveats

- **Model training required**: Before running the `ci-cd-ml-project` app or its tests, you must train the model: `cd ci-cd-ml-project && python3 -m prediction_model.training_pipeline`. This creates `prediction_model/trained_models/classification.pkl`. The trained model is not committed to the repo.
- **PATH**: The pip-installed scripts (pytest, uvicorn, flask, etc.) are in `/home/ubuntu/.local/bin`. Ensure this is on your PATH: `export PATH="/home/ubuntu/.local/bin:$PATH"`.
- **Python version**: The repo targets Python 3.10 but works with the system Python 3.12 using latest package versions (pinned versions in `requirements.txt` files are too old for 3.12; use unpinned installs).
- **No linter configured**: There is no global linting configuration (no flake8, pylint, or ruff config at root). Individual modules don't include lint setup.
- **Convergence warning**: The logistic regression model training emits a `ConvergenceWarning` (lbfgs fails to converge in 100 iterations). This is expected and does not affect functionality.
