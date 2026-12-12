# RagFrontend

Next.js frontend for document upload, chat sessions, streamed answers, citations, and RAG evaluation.

## Stack

- Next.js 16 and React 19
- TypeScript
- Tailwind CSS
- SWR
- Supabase Auth
- Framer Motion

## Setup

Create `.env.local` in this directory:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Install and run:

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Scripts

```bash
npm run dev
npm run build
npm run start
npm run lint
```
