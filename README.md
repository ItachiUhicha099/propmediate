# Propmediate (FastAPI + React)

## Backend (Python 3.11+)
    cd backend
    python -m venv .venv && source .venv/bin/activate
    pip install -r requirements.txt
    cp .env.example .env            # SQLite by default; set DATABASE_URL for PostgreSQL
    python -m app.seed              # demo data (wipes tables)
    uvicorn app.main:app --reload   # http://localhost:8000/docs

## Frontend (Node 18+)
    cd frontend
    npm install
    npm run dev                     # http://localhost:5173 (proxies /api to :8000)

Demo logins (password `Password@123`): admin@ / anita@ / rahul@ / sameera@ / buyer@ propmediate.in

## Status
Done: models, auth (JWT, roles), properties (filters, sorting, pagination, radius search, CRUD),
leads, blog, agents, Cloudinary signing; header/auth modal, home, listings, detail, EMI, compare tray.
Next: map view, 5-step wizard, agents/blog/videos/contact pages, dashboard.
