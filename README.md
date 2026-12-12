# DPR Cross-Checker

**Chainage-anchored cross-document checking of National Highway Detailed Project Reports (DPRs)**

> **Findings are machine-generated and are for review by NHAI officers. This tool assists the reviewer. It does not approve, reject or certify a DPR.**

Live: https://dpr-cross-checker.onrender.com/

---

## 1. The problem

A DPR runs to thousands of pages, and the same facts appear in many places: report text, technical schedules, drawings, BOQ and cost estimates. Review is largely manual and sample-based, so these documents drift out of sync, and errors tend to surface only at the execution stage.

## 2. What this tool does

It converts DPR documents into one structured **register keyed by chainage**, then runs deterministic checks across it. Every finding is an observation with:

- severity (Critical, Major, Minor, Advisory)
- the source file, page, table or drawing reference, and the value as written
- the second source it conflicts with
- the requirement relied on (an internal consistency check, or a verified citation)
- a suggested action for the consultant
- a confidence level and the label **"Machine-generated, for officer review"**

Design principle: **code computes, the language model only helps with extraction and wording.** Numbers and references always come from the register.

## 3. Supported document types

| Type | File extension | What it extracts |
|------|---------------|------------------|
| Technical schedule (TCS schedule) | `.pdf` | Chainage rows: From, To, Length, TCS code, description |
| Drawings (TCS sheets) | `.pdf` | TCS codes per sheet, title-block text |
| Report chapter | `.pdf` | Stated project lengths, TCS code mentions |
| Cost estimate / BOQ | `.xlsx`, `.xlsm` | TCS schedule sheets, lane configuration, BOQ items (qty × rate = amount), spreadsheet error cells |

Maximum upload size: **50 MB** per file.

## 4. Checks implemented

### Schedule integrity (within one document)
- **Length = To − From** for every row
- **Contiguity:** each From equals the previous To (gaps and overlaps reported)
- **Serial numbers** complete and in order
- **Sum of lengths** equals stated total

### Cross-document (between documents)
- **XDC-001** Asset present in one document but missing from another
- **XDC-002** Asset chainage differs beyond tolerance across documents
- **XDC-003** Total length stated in one document differs from another
- **XDC-004** Chainage schedule does not cover the declared project limits
- **XDC-005** Same TCS code has a different total length in two sources
- **XDC-006** Drawing title contradicts the schedule description of the same TCS code

### BOQ / cost
- **BOQ-001** Quantity × rate does not equal amount (line arithmetic)
- **BOQ-004** Duplicate BOQ items within a section
- **BOQ-005** Spreadsheet error cells (`#REF!`, `#N/A`, `#DIV/0!`, etc.) in the cost workbook — one observation per workbook

## 5. How it works

```
PDF / Excel  ->  Classify  ->  Ingest (with page + table provenance)
              ->  Chainage register  ->  Reconcile across documents
              ->  Rule engine (YAML rules)  ->  Observations
              ->  Reviewer UI / Export
```

Key ideas:

- **Chainage is the key.** `116+670` is stored as `116670` m so documents can be matched on the same linear scale.
- **Provenance everywhere.** Each extracted value keeps its file, page and table reference.
- **Rules are data.** Checks and their references live in versioned YAML files (`backend/rules/definitions/`), so updating a requirement means editing a rule.
- **No citation, no observation.** Findings without evidence are dropped and logged.
- **Unverified clauses stay as drafts.** No IRC/MoRTH clause or numeric limit is used unless it has been verified against a licensed copy.

## 6. Repository layout

```
dpr-cross-checker/
  README.md
  render.yaml                 # Render deployment spec
  Dockerfile                  # Multi-stage: Node frontend + Python backend
  docker-entrypoint.sh        # Entrypoint: mkdir DB dir, start uvicorn
  requirements.txt            # Production Python deps
  backend/
    api/main.py               # FastAPI app: /upload, /health, /observations, /documents
    engine/
      checks.py               # All check functions + CHECK_REGISTRY
      features.py             # TCS description vs title comparison
      runner.py               # Rule engine runner
    ingest/
      documents.py            # Document classifier + dispatch
      report_facts.py         # Report chapter extraction (lengths, codes)
      drawings.py             # Drawing sheet + title-block extraction
      tcs_schedule.py         # TCS schedule row extraction
      boq_xlsx.py             # Cost workbook extraction
    observations/
      generator.py            # Observation generator (evidence resolution)
      pdf_report.py           # PDF report export
    register/
      db.py                   # SQLite register persistence
      models.py               # Register data models
      chainage.py             # Chainage normalisation
    rules/definitions/        # YAML rule files (cross_doc_rules.yaml, boq_rules.yaml)
  frontend/
    src/                      # React + Vite reviewer UI
    dist/                     # Built frontend (served by backend)
  tests/                      # pytest suite
```

## 7. Setup (local development)

Requirements: Python 3.10 or later.

```bash
git clone https://github.com/Shourya1507/DPR-Cross-Checker.git
cd DPR-Cross-Checker
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
pip install -r backend/requirements.txt
```

### Run the backend locally

```bash
set PYTHONPATH=.        # Windows
export PYTHONPATH=.     # macOS/Linux
uvicorn backend.api.main:app --reload --port 8000
```

Visit `http://localhost:8000/docs` for the API, or `http://localhost:8000/` for the reviewer UI.

### Run tests

```bash
pytest backend/tests -q
```

### Lint

```bash
ruff check backend/
```

### Build and serve the frontend

```bash
cd frontend
npm install
npm run build
```

The built `dist/` is copied into the Docker image and served by the FastAPI backend.

## 8. Uploading documents

Use the **"Upload Document"** button on the UI, or POST directly:

```bash
curl -X POST "https://dpr-cross-checker.onrender.com/projects/NH-753B/upload" \
  -F "file=@TCS Schedule NH-753B (02-09-2026).pdf"
```

Upload as many document types as you have — cross-document checks only run when at least two relevant document types are present. A single schedule upload will ingest cleanly but produce no cross-document findings.

## 9. Observations

Each observation in the UI shows:

- **ID** — deterministic, content-based fingerprint (same finding re-run = same ID, so officer decisions are preserved)
- **Severity** — Critical / Major / Minor / Advisory
- **Location** — chainage range, TCS code, or asset
- **Summary** — plain-language description of the discrepancy
- **Evidence A / B** — file, page, table/drawing reference, and the exact value as written
- **Requirement** — `internal_check` or verified citation
- **Suggested action** — what to ask the consultant to confirm or correct
- **Confidence** — High / Medium / Low (with reason)
- **Status** — Open / Accepted / Rejected (carried over across re-runs)

Use **"Export PDF Report"** to download a review-ready report of all open observations.

## 10. Data and confidentiality

The sample DPR material was provided by NHAI solely for this hackathon. It must not be shared, published or used for any other purpose.

- Sample files are **not** included in this repository.
- Do not commit screenshots or extracts of the sample data to any public location.
- No document content is sent to external services. All extraction and checking runs locally.
- The production design is fully local.

## 11. Limitations

- Drawing tables in CAD-exported PDFs are often not in the text layer and may need image or OCR reading, which is less reliable.
- Drawing title extraction relies on readable title-block text; handwritten or fully rasterised frames are not supported.
- No compliance check against IRC or MoRTH clauses is claimed. Clause-based rules remain drafts until verified.
- Matching thresholds and tolerances have been tuned on one project only (NH-753B sample).
- "No findings" means no discrepancy was found by the implemented checks. It does **not** mean the DPR is compliant.
- On Render's free tier the SQLite database resets on redeploy; observations do not persist across container spin-downs.

## 12. Deployment (Render)

The app is configured as a single Docker container that serves both the FastAPI backend and the built React frontend.

### Render Blueprint

A `render.yaml` at the repo root defines a free Docker web service:

- `plan: free`
- `healthCheckPath: /health`
- Env vars: `DPR_DB_PATH=/tmp/dpr.db`, `PYTHONPATH=.`

### Deploy steps

1. Push this repository to GitHub.
2. In the Render dashboard, click **"New +"** → **"Blueprint"**, connect your GitHub repo, and select `render.yaml`.
3. Render builds the Docker image (Node stage builds the React frontend; Python stage serves it) and deploys.
4. Verify:
   ```bash
   curl https://<your-service>.onrender.com/health
   # → {"status":"ok"}
   ```

### Free-tier limitation

On Render's free tier the filesystem is ephemeral and the service spins down after inactivity. `DPR_DB_PATH=/tmp/dpr.db` therefore resets on every container spin-down/redeploy — SQLite observations and officer decisions do **not** persist across deploys. For persistent storage, upgrade to a paid Render plan with a persistent disk.

## 13. Licence and acknowledgements

Built for the NHAI Innovation Hackathon 8.0.

Uses open-source libraries including FastAPI, PyMuPDF, openpyxl, React and Vite.

Licence: All rights reserved for the hackathon submission.