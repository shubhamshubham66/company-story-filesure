# FileSure — Company Story

A lightweight company intelligence dashboard for a hiring assignment.

[Live dashboard](https://shubhamshubham66.github.io/company-story-filesure/)

## Run locally
Serve the repository root with `python -m http.server 8000` and open http://localhost:8000. Run `node test.cjs` for engine tests.

## Architecture
- `index.html`: page shell
- `styles.css`: responsive interface
- `app.js`: rendering, charts and uploads
- `engine.js`: validation, normalization and financial calculations
- `filings.json`: fictional sample dataset

Missing years remain gaps. Suspicious amounts are flagged, not silently corrected. Financial units are normalized to lakhs. Conflicting filings are retained for review; latest dated valid accounts are used for each year. CAGR uses the elapsed financial years.

## Limitations
The sample is fictional; validation is not an audit. Loan matching uses lender and amount, which may not uniquely identify a loan.
