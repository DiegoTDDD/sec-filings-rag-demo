# Plan 001

- `tests/test_demo_data.py` (parametrized per question), `tests/test_app.py` (streamlit.testing.v1.AppTest).
- `requirements-dev.txt` (pytest, ruff, pinned like the main repository), `pyproject.toml`
  (ruff config excluding the copied app and the shared audit script).
- `.github/workflows/tests.yml`: test job, and a sync job with a sparse checkout of
  sec-filings-rag `dashboard/`; weekly schedule.
- ADR 0001, README "Automated checks".
