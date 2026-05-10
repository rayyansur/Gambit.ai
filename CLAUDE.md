# Gambit.ai – CLAUDE.md

## Project Overview
Chess practice web app with two core features:
1. **Opening Explorer** – interactive opening tree with main-line branches for drilling positions
2. **Game RAG Bot** – chat interface that answers chess questions grounded in the user's chess.com games

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript, Vite |
| Chess logic | chess.js, react-chessboard |
| Backend | FastAPI (Python) |
| Vector store | Chroma (local dev) → Pinecone (prod) |
| Embeddings | `nomic-embed-text` via Ollama (local, free) |
| LLM (RAG) | `llama3.1:8b` via Ollama (local, free) |
| Chess.com data | chess.com Public API (no auth required) |
| Opening data | Lichess Opening Explorer API |
| DB | PostgreSQL (user data, game cache) |
| Auth | Clerk |

---

## Project Structure

```
gambit-ai/
├── frontend/          # React/Vite app
│   ├── components/
│   │   ├── Board/         # Chessboard + move controls
│   │   ├── OpeningTree/   # Branch sidebar
│   │   └── ChatBot/       # RAG chat UI
│   └── pages/
│       ├── Openings.tsx
│       └── GameAnalysis.tsx
├── backend/
│   ├── main.py            # FastAPI entrypoint
│   ├── routers/
│   │   ├── openings.py    # Lichess proxy + tree builder
│   │   ├── games.py       # chess.com fetch + ingest
│   │   └── rag.py         # embed, query, generate
│   ├── rag/
│   │   ├── ingest.py      # PGN → chunks → Chroma
│   │   └── query.py       # retrieval + Claude call
│   └── models/            # SQLAlchemy models
└── docker-compose.yml
```

---

## Key Commands

```bash
# Ollama (one-time setup)
ollama pull llama3.1:8b
ollama pull nomic-embed-text

# Frontend
cd frontend && npm install && npm run dev

# Backend
cd backend && pip install -r requirements.txt
uvicorn main:app --reload

# Ingest user's chess.com games into vector store
POST /api/games/ingest { "chess_com_username": "..." }
```

---

## Feature Notes

### Opening Explorer
- Source: `https://explorer.lichess.ovh/masters?fen=<FEN>` for positions
- Build tree client-side: each node = `{ move, fen, children[], name? }`
- Board responds to click on branch → updates FEN → re-fetches children
- "Practice mode": hide moves, user must play correct main line from memory
- Store user progress (correct/attempts) per opening line in PostgreSQL

### RAG Bot
- **Local model serving**: Ollama — `ollama pull llama3.1:8b` and `ollama pull nomic-embed-text`; exposes OpenAI-compatible REST API at `http://localhost:11434`
- **Ingest flow**: fetch PGN from `https://api.chess.com/pub/player/{user}/games/{year}/{month}` → parse with `python-chess` → chunk by game + annotate with result/opening/date → embed via `nomic-embed-text` → upsert to Chroma
- **Query flow**: embed user question → top-k retrieval → pass game excerpts as context → `llama3.1:8b` generates answer with citations
- Ollama is OpenAI SDK-compatible — set `base_url="http://localhost:11434/v1"` and `api_key="ollama"`; no other code changes needed
- Scope RAG to the authenticated user's own games only (filter by `user_id` metadata in Chroma)
- System prompt must instruct the model to cite specific games (date + opponent) when referencing positions

### Auth
- Clerk handles frontend auth; pass JWT to FastAPI; verify with Clerk SDK middleware
- All `/api/games/*` and `/api/rag/*` routes are protected

---

## Constraints & Gotchas
- chess.com API is rate-limited; cache fetched PGNs in DB, don't re-fetch if already ingested
- `react-chessboard` requires `chess.js` for legal move validation — keep them in sync via a single `game` state object
- Lichess explorer returns `moves[]` sorted by frequency; main line = `moves[0]`
- RAG chunks should be at the game level (not move-by-move) to keep context coherent
- Chroma collection must include `user_id` metadata field for per-user filtering
- Do not store raw PGNs in vector store — store structured summaries + key positions as text

---

## Environment Variables

```
# backend/.env
DATABASE_URL=
OLLAMA_BASE_URL=http://localhost:11434   # local; update if running in Docker
OLLAMA_LLM_MODEL=llama3.1:8b
OLLAMA_EMBED_MODEL=nomic-embed-text
PINECONE_API_KEY=       # prod only
CLERK_SECRET_KEY=

# frontend/.env
VITE_CLERK_PUBLISHABLE_KEY=
VITE_API_BASE_URL=
```