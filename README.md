# SAP CDS Intelligence Agent

## Prerequisites (Windows)
- **Python 3.12+**
- **Node.js 18+** (with `npm`)
- **Git LFS** (`git lfs install` before cloning/pulling large `.db` files)

## Required Local Databases (Project-Relative)
- `backend/data/sap_cds.db` (~825.81 MB)
- `backend/data/knowledge/sap_cds_metadata_enriched.db` (~317.30 MB)
- `backend/data/knowledge/sap_business_field_knowledge.db` (~298.21 MB)

## First-Time Setup
1. Run `SETUP_BACKEND.cmd` (creates `backend/.venv`, installs `requirements.txt`, copies `backend/.env.example` to `backend/.env`).
2. Run `SETUP_FRONTEND.cmd` (installs `frontend/node_modules`).
3. *(Optional)* Edit `backend/.env` to add `SAP_BASE_URL`, `SAP_USER`, `SAP_PASSWORD`, and `GEMINI_API_KEY` for Live Mode. Offline Mode works out of the box without SAP ADT connectivity.

## Running the Application (Two Separate CMD Windows)
1. **Window 1:** Double-click or run `START_BACKEND.cmd` (starts FastAPI on `http://localhost:8000`).
2. **Window 2:** Double-click or run `START_FRONTEND.cmd` (starts Vite dev server).
"# cds-agent" 
