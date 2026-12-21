# ArecaWise — Frontend Integration & Screenshot Findings

This web application was built to run **immediately without Node.js or Python installed** (open `index.html` in any modern browser). It preserves strict integrity: **zero invented API endpoints, zero fake live prices/weather, zero fabricated AI predictions, zero invented experts, and zero unverified pesticide dosages.**

---

## 1. Findings from the Two Uploaded Project Screenshots

Visible structure in the other machine's `ArecaWise` workspace:

```text
ArecaWise/
├── .pytest_cache/
├── .tools/
├── .venv/
├── backend/
│   ├── __pycache__/
│   │   └── main.cpython-312.pyc      # Python 3.12 bytecode
│   ├── application/                  # Likely holds DB/auth/new modules
│   ├── models/
│   │   ├── arecawise_best.keras
│   │   └── arecawise_classes.json
│   ├── rag_chatbot/
│   │   ├── .cache/
│   │   ├── .venv/                    # Separate nested venv (conflict risk!)
│   │   ├── knowledge_base/
│   │   ├── model/
│   │   ├── tessdata/                 # Tesseract OCR data
│   │   ├── tests/
│   │   ├── vector_store/
│   │   ├── __init__.py
│   │   ├── .env
│   │   ├── .env.example
│   │   ├── .gitignore
│   │   ├── api.py
│   │   ├── chat.py
│   │   ├── config.py
│   │   ├── contacts.json
│   │   ├── document_loader.py
│   │   ├── embeddings.py
│   │   ├── gemini.py
│   │   ├── ingest.py
│   │   ├── ocr.log
│   │   ├── README.md
│   │   ├── requirements.txt
│   │   ├── retriever.py
│   │   ├── schemas.py
│   │   ├── server.log
│   │   ├── setup_local.py
│   │   ├── sources.json
│   │   ├── STAGE2.md
│   │   ├── text_chunker.py
│   │   └── vector_database.py
│   ├── scanner/
│   └── main.py
├── fronend/                          # Typo: missing "t" ("frontend")
├── .gitignore
└── README.md
```

### Observed Backend Code (`backend/main.py`)
```python
from fastapi import FastAPI

from .scanner.router import router as scanner_router

app = FastAPI(title="ArecaWise")
app.include_router(scanner_router)

@app.get("/health")
def health():
    return {"status": "ok"}
```

### Observed Status from Codex Sidebar
- Alembic migrations applied to the existing database up to **`005_expert_records`**.
- Login system integration in progress.
- Directory, enquiry, and consultation routes in place, with photos stored behind participant checks and metadata stripped via re-encoding.

### Warnings & Potential Conflicts
1. **Dual virtual environments:** Both `ArecaWise/.venv` and `backend/rag_chatbot/.venv` exist. Consolidate or document which interpreter runs FastAPI (`python -m uvicorn backend.main:app`).
2. **Folder name typo:** `fronend/` is missing a `t`. Rename to `frontend/` only after checking scripts/docs that reference it.
3. **Environment secrets:** `.env` was open in an editor tab—verify `.env` stays inside `.gitignore` and never commit API keys or copy them into frontend code.
4. **CORS required:** When serving the frontend on a different origin/port than FastAPI, add `CORSMiddleware` to `backend/main.py` for the frontend origin.
5. **Unseen contracts:** Exact paths and JSON schemas for `backend/scanner/router.py`, `backend/rag_chatbot/api.py`, `backend/rag_chatbot/schemas.py`, `backend/application/`, and `contacts.json` are not visible in the screenshots, so this frontend keeps those routes as configurable placeholders in `js/services/api.js`.

---

## 2. How to Run This Frontend Right Now (No Installs Needed)

1. Open [index.html](index.html) directly in Chrome, Edge, or Firefox.
2. Click **Open Workspace Preview** from Landing, Login, or Signup to explore all 11 dashboard pages immediately.
3. Try the **Expense & Yield Tracker**—entries persist locally in browser `localStorage` and update all 4 charts in real time.

---

## 3. Connecting to Your Existing FastAPI Backend

1. Open **Profile & Settings** (`#/profile`).
2. Set **FastAPI Base URL** (e.g., `http://127.0.0.1:8000`) and click **Test `GET /health`**.
3. Once you share or inspect `backend/scanner/router.py` and `backend/rag_chatbot/api.py`, enter their exact POST paths in Profile & Settings (and adjust field names in `js/services/api.js` if they differ from `file` / `question`).

### Optional: Migrating to React + Vite Later
Because Node.js is not currently installed on this machine, this build uses zero-build HTML/CSS/JS so you can demo immediately. Once you install Node.js LTS, the exact design tokens (`css/tokens.css`), assets (`assets/images/`), guide data (`js/data/guides.js`), and page layouts can be dropped straight into a React + Vite + Tailwind project cleanly.
