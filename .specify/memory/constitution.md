# Constitution: sec-filings-rag-demo

1. **Copies, not forks.** `demo_app.py` and `demo_data.json` are exact copies of
   sec-filings-rag's `dashboard/` files; changes are made there and copied here.
2. **Only what the host needs.** The runtime requirement is `streamlit`; test tools live in
   `requirements-dev.txt`.
3. **Checked before and after the host.** Tests and the sync check run on every push; the live
   app is opened in a browser after each push and daily.
4. **Every change is tested** (pytest, ruff) before it is pushed.
