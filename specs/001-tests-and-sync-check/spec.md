# Spec 001: Tests and a sync check for the public demo

## Problem
The only automated check opens the live app after Streamlit Cloud has deployed it. A malformed
`demo_data.json`, an app error, or files that drifted from the main repository are found only
once visitors can see them, or not at all.

## Requirements
- R1 Data tests: question scopes, answer and source shape, sources match the question's company,
  citation markers point at listed sources, unique questions.
- R2 App tests: headless run, every question selectable, answer and every source rendered.
- R3 A CI job that fails when the two files differ from sec-filings-rag `dashboard/`.
- R4 Lint the tests (ruff); the copied app stays byte-identical.
- R5 ADR and README describe what runs when.

## Acceptance
- `pytest` passes locally and in CI; the sync job passes against sec-filings-rag main.
