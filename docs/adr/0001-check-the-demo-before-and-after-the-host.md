# 0001. Check the demo before the host builds it, and after

**Status:** Accepted

## Context
This repository exists only so a free host can serve precomputed answers without installing the
main project's dependencies ([sec-filings-rag ADR 0005](https://github.com/DiegoTDDD/sec-filings-rag/blob/main/docs/adr/0005-separate-public-demo.md)).
Streamlit Community Cloud deploys every push to `main`, so a broken data file or app reaches
visitors within minutes. Until now the only check was `app-health.yml`, which opens the live app
after the host has rebuilt it: it notices a broken page, but only once visitors can see it.

## Decision
- **Before**: `tests.yml` runs on every push and pull request.
  - `tests/test_demo_data.py` checks `demo_data.json`: every company plus cross-company questions,
    sources that are 10-K/10-Q filings of the question's company, dates and sections that parse,
    and citation markers (`[n]`) that point at a listed source.
  - `tests/test_app.py` runs `demo_app.py` headless with Streamlit's `AppTest` and picks every
    question: no exception, the answer shown, one line per source with its ticker and date.
  - A second job compares both files with `dashboard/` in sec-filings-rag, where the answers are
    generated. The main repository runs the same comparison from its side; this one also runs
    weekly, so a change there that was never copied here fails here too.
- **After**: `app-health.yml` keeps opening the live app in a browser after each push and every hour, well under the host's 12-hour sleep threshold.

## Alternatives considered
- **Only the live check.** Cheaper, but it reports a problem after visitors have seen it.
- **Copy the files in CI instead of checking them.** A bot commit to `main` would deploy without
  review; a failing check that asks for the copy keeps a person in the loop.

## Consequences
- `demo_app.py` stays a byte-for-byte copy, so it is excluded from ruff here and linted upstream.
- A push that fails `tests.yml` has still reached the host (it deploys `main` directly); the
  failure is the signal to revert, and pull requests get the check before merging.
