# PrivacyOps CA — DPDP Readiness Suite (MVP)

## Scope (Prelims)
A local Streamlit app generating **audit-ready artifacts** for CA firms:
1) Firm Profile (shared context)
2) RoPA Builder → PDF
3) Consent Register → CSV + PDF
4) Retention Scheduler → Policy PDF
5) DPIA QuickCheck → score + chart + PDF
6) AI Pre-flight Checklist → Certificate PDF
(7) DSAR Desk = stub page only

## Non-Goals (Prelims)
- No DB, no auth, no cloud.
- Heavy OCR/NER/redaction optional (skip).
- Vendor Register & Breach Drill to be added later.

## Architecture
- Python 3.11 + Streamlit multipage.
- Data in memory; exports as CSV/PDF to `outputs/`.
- PDF via ReportLab (simple header + table helpers).
- Charts via matplotlib/plotly as needed.

## Folder Structure
privacyops_ca/
  app.py
  PLAN.md
  requirements.txt
  modules/
    __init__.py
    firm_profile.py
    ropa_builder.py
    consent_manager.py
    retention_scheduler.py
    dpia_quickcheck.py
    ai_preflight.py
    dsar_stub.py
    utils_pdf.py
  outputs/   # generated artifacts
  samples/   # demo inputs
  README.md

## Coding Conventions
- Each page exposes `run(state)` and uses `st.session_state.state`.
- Buttons produce files in `outputs/` and a `st.download_button`.
- No breaking changes to structure without asking.

## Acceptance Criteria (must pass)
- App runs: `streamlit run app.py`
- Each module loads without error.
- Each module produces at least one downloadable artifact.
- All artifacts include firm name, partner, city in header.
- Clear disclaimer: “Local demo. No real client data.”

## Styling
- Clean sidebar with logo banner (placeholder ok).
- Teal accent `#0F766E` in PDF headings (can change later).

## Timeline
Day 1–2: scaffold + Firm Profile + RoPA  
Day 3: Consent + Retention  
Day 4: DPIA + chart  
Day 5: AI Pre-flight  
Day 6: polish + sample PDFs  
Day 7: dry run

