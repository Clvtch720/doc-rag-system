# Doc RAG System

A full-stack retrieval-augmented generation application for asking questions about uploaded documents. The FastAPI backend ingests documents, combines vector and keyword retrieval, reranks relevant passages, and streams answers from Google Gemini. The Next.js frontend provides chat sessions, citations, document management, authentication, and response evaluation.

## Features

- PDF, DOCX, PPTX, XLSX, CSV, and text ingestion
- Hybrid retrieval with Pinecone vectors and PostgreSQL full-text search
- LangGraph-based answer workflow with retrieval grading and query retries
- Server-Sent Events for streaming responses and progress updates
- Inline source citations and response metrics
- Supabase authentication and persistent chat sessions
- Bring-your-own-Gemini-key support
- RAG response evaluation

## Stack

**Frontend:** Next.js 16, React 19, TypeScript, Tailwind CSS, SWR

**Backend:** Python 3.10+, FastAPI, LangGraph, LangChain, SQLAlchemy

**Data and AI:** Supabase PostgreSQL and Storage, Pinecone, Google Gemini

## Repository layout

```text
RagFrontend/    Next.js web application
RagBackend/     FastAPI application and RAG pipeline
.env.example    Shared environment variable template
```

## Prerequisites

- Node.js 20+
- Python 3.10+
- A PostgreSQL database, preferably through Supabase
- A Supabase project
- A Pinecone index
- A Google Gemini API key

## Local setup

### 1. Configure the backend

Create `RagBackend/.env`:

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

# Optional
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=your_langsmith_api_key
LANGCHAIN_PROJECT=doc-rag-system
```

Install and run:

```bash
cd RagBackend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

The API docs are available at `http://localhost:8000/docs`. The health endpoint is `http://localhost:8000/health`.

### 2. Configure the frontend

Create `RagFrontend/.env.local`:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Install and run:

```bash
cd RagFrontend
npm install
npm run dev
```

Open `http://localhost:3000`.

## Scripts

```bash
# Frontend
cd RagFrontend
npm run dev
npm run build
npm run lint

# Backend
cd RagBackend
python -m unittest discover -s tests
```

## API overview

The backend exposes session, document, chat, and evaluation routes. Start with `POST /sessions`, then upload a document and stream chat responses.

- `GET /health` - service health
- `/sessions` - create, list, update, and delete chat sessions
- `/sessions/{session_id}/chat` - stream a RAG answer
- `/sessions/{session_id}/upload` - upload and index a document
- `/sessions/{session_id}/messages` - retrieve conversation history
- `/sessions/{session_id}/evaluate` - run response evaluation

## Deployment

The backend can be deployed as a FastAPI service or to Vercel using `RagBackend/vercel.json`. The frontend can be deployed to a Next.js-compatible host. Configure the same environment variables for production and set `NEXT_PUBLIC_API_BASE_URL` to the public backend URL.
