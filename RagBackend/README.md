# RagBackend

FastAPI backend for document ingestion and retrieval-augmented generation.

## Stack

- Python 3.10+, FastAPI, Uvicorn
- LangGraph and LangChain
- Google Gemini
- Pinecone
- Supabase PostgreSQL and Storage
- SQLAlchemy

## Setup

Create `.env` in this directory:

```env
GOOGLE_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.6-flash
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=djrag
DATABASE_URL=postgresql://user:password@host:5432/database
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
SUPABASE_JWT_SECRET=your_supabase_jwt_secret
ALLOWED_ORIGINS=http://localhost:3000
MAX_UPLOAD_MB=10
RATE_LIMIT_RPM=45
```

Install and run:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Open `http://localhost:8000/docs` for the interactive API documentation.

## Main routes

- `GET /health`
- `POST /sessions`
- `GET /sessions`
- `POST /sessions/{session_id}/upload`
- `POST /sessions/{session_id}/chat`
- `GET /sessions/{session_id}/messages`
- `POST /sessions/{session_id}/evaluate`

## Tests

```bash
python -m unittest discover -s tests
```
