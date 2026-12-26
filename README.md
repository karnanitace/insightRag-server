# InsightRAG — Server

Express + MongoDB backend for **InsightRAG**, an agentic RAG chatbot. It parses uploaded documents, splits them into chunks, embeds them with Google Gemini, and answers questions with grounded, cited responses streamed over Server-Sent Events.

The frontend lives in a separate repo ([`client`](../client)).

---

## Tech Stack

| Concern      | Library                                         |
|--------------|-------------------------------------------------|
| Runtime      | Node.js ≥ 18 (ES modules)                       |
| HTTP         | Express 4, CORS                                 |
| Database     | MongoDB Atlas via Mongoose 8                    |
| Vectors      | Atlas Vector Search (in-memory cosine fallback) |
| LLM / embeds | LangChain.js + `@langchain/google-genai`        |
| Auth         | JWT (7-day expiry) + bcryptjs                   |
| Uploads      | Multer (disk storage in `uploads/`)             |
| Parsing      | pdf-parse, mammoth (DOCX), marked (Markdown)    |
| Email        | Resend (password reset)                         |

---

## Getting Started

### Prerequisites

- Node.js ≥ 18
- A MongoDB Atlas cluster (a local MongoDB works too, without vector search)
- A Google Gemini API key

### Setup

```bash
cp .env.example .env    # then fill in your values
npm install
mkdir -p uploads        # Multer writes uploaded files here
```

### Run

```bash
npm run dev     # node --watch, restarts on file changes
npm start       # production
```

The server listens on `http://localhost:5000` by default. Check it with:

```bash
curl http://localhost:5000/api/health
```

---

## Environment Variables

| Variable               | Description                                                    | Default                |
|------------------------|----------------------------------------------------------------|------------------------|
| `PORT`                 | Port to listen on                                              | `5000`                 |
| `MONGO_URI`            | MongoDB connection string                                      | required               |
| `JWT_SECRET`           | Secret used to sign JWTs                                       | required               |
| `GOOGLE_GENAI_API_KEY` | Google Gemini API key                                          | required               |
| `EMBEDDING_MODEL`      | Gemini embedding model                                         | `gemini-embedding-001` |
| `LLM_MODEL`            | Gemini chat model                                              | `gemini-2.0-flash`     |
| `CLIENT_URL`           | Allowed CORS origin, also used to build password-reset links   | `http://localhost:5173`|
| `RESEND_API_KEY`       | Resend key for reset emails. If unset, links are logged to the console | —              |
| `EMAIL_FROM`           | Sender address, on a domain verified in Resend                 | —                      |
| `DEMO_ENABLED`         | Set to `false` to turn off the shared demo account             | `true`                 |
| `DEMO_EMAIL`           | Email of the demo account                                      | `demo@insightrag.app`  |
| `DEMO_NAME`            | Display name of the demo account                               | `Demo User`            |

> `.env.example` sets `EMBEDDING_MODEL=text-embedding-004` (768 dimensions). Whatever model you pick, the vector index's `numDimensions` must match its output size. Changing models means re-indexing existing documents.

---

## Atlas Vector Search Index

Create a **Vector Search** index on the `chunks` collection:

- **Index name:** `vector_index`
- **Definition:**

```json
{
  "fields": [
    { "type": "vector", "path": "embedding", "numDimensions": 768, "similarity": "cosine" },
    { "type": "filter", "path": "userId" },
    { "type": "filter", "path": "documentId" }
  ]
}
```

If the index is missing or the query fails, the server logs a warning once and falls back to in-memory cosine similarity. That loads every matching chunk into memory, so it only suits small datasets.

---

## Project Structure

```
src/
├── index.js                     # App setup, routes, startup
├── config/
│   ├── db.js                    # Mongoose connection (exits on failure)
│   └── demo.js                  # Demo account settings
├── middlewares/
│   ├── authMiddleware.js        # protect (JWT), blockDemo
│   ├── uploadMiddleware.js      # Multer: type filter, 20 MB limit
│   └── errorHandler.js          # Global error handler
├── models/
│   ├── User.js                  # Credentials, reset token (15 min expiry)
│   ├── Document.js              # Upload metadata, status, chunkCount
│   ├── Chunk.js                 # Text chunk + embedding vector
│   ├── Chat.js                  # Chat scoped to a document set
│   └── ChatHistory.js           # Question/answer/sources per turn
├── controllers/
│   ├── authController.js
│   ├── documentController.js
│   └── chatController.js
├── routes/
│   ├── authRoutes.js            # /api/auth
│   ├── documentRoutes.js        # /api/documents
│   └── chatRoutes.js            # /api/chats
└── services/
    ├── documentParser.js        # PDF / DOCX / TXT / MD → text
    ├── chunkService.js          # Recursive splitter (1000 chars, 200 overlap)
    ├── embeddingService.js      # Gemini embeddings
    ├── vectorSearchService.js   # Atlas search, fallback, per-document balancing
    ├── ragService.js            # Agentic RAG pipeline
    ├── chatService.js           # Chat scoping, archiving, serialization
    ├── emailService.js          # Resend client
    └── emailTemplates.js        # Password reset email
```

---

## How It Works

### Indexing (`POST /api/documents/upload`)

1. Multer saves the file to `uploads/` (PDF, DOCX, TXT or Markdown, max 20 MB).
2. Text is extracted, then split into 1000-character chunks with 200 characters of overlap.
3. All chunks are embedded in one batch and stored in `chunks`.
4. The document's status changes from `processing` to `indexed` (or `failed` if no text could be extracted).

### Chats

- A chat is scoped to `all` of the user's documents (one per user) or to a specific set of up to 20 `documents`.
- There is one chat per unique document set. `POST /api/chats` returns the existing chat when one matches.
- When a document is deleted it is removed from every chat. A chat that ends up empty, or that now duplicates another chat's set, is **archived** and becomes read-only.

### RAG pipeline (`ragService.js`)

```
Question
  → Rewrite follow-ups into a standalone query (using the last 4 turns)
  → Vector search, scoped to the chat's documents
      • 1 document or all documents: top 5 chunks
      • document group: top 3 per document, best of each first, up to 10
  → If the top score is below 0.5: LLM rewrites the query and searches again
  → Single document with ≤ 15 chunks: include the full text as well
  → Gemini generates a grounded answer citing [Source N]
  → Stream tokens to the client, then save the turn to ChatHistory
```

---

## API Reference

All endpoints are under `/api`. Protected endpoints need `Authorization: Bearer <token>`. Responses use `{ success, ... }`, and errors use `{ success: false, message }`.

### Auth — `/api/auth`

| Method | Endpoint                 | Body                        | Description                                    |
|--------|--------------------------|-----------------------------|------------------------------------------------|
| POST   | `/register`              | `{ name, email, password }` | Create an account, returns a token             |
| POST   | `/login`                 | `{ email, password }`       | Log in, returns a token                        |
| POST   | `/demo`                  | —                           | Log in to the shared demo account (404 if off) |
| POST   | `/forgot-password`       | `{ email }`                 | Send a reset link (valid 15 minutes)           |
| POST   | `/reset-password/:token` | `{ password }`              | Set a new password (min 6 characters)          |
| GET    | `/me`                    | —                           | Current user (protected)                       |

### Documents — `/api/documents` (protected)

| Method | Endpoint  | Body                      | Description                          |
|--------|-----------|---------------------------|--------------------------------------|
| POST   | `/upload` | `multipart/form-data` `file` | Upload and index a document       |
| GET    | `/`       | —                         | List the user's documents            |
| DELETE | `/:id`    | —                         | Delete a document and its chunks (blocked for demo) |

### Chats — `/api/chats` (protected)

| Method | Endpoint         | Body / Query                               | Description                                   |
|--------|------------------|--------------------------------------------|-----------------------------------------------|
| GET    | `/`              | —                                          | List chats                                    |
| POST   | `/`              | `{ documentIds }`                          | Get or create the chat for this document set  |
| GET    | `/:id`           | —                                          | Get one chat                                  |
| PATCH  | `/:id`           | `{ title?, documentIds? }`                 | Rename, or change the chat's documents (409 if that set already has a chat) |
| DELETE | `/:id`           | —                                          | Delete a chat (blocked for demo)              |
| GET    | `/:id/messages`  | `?limit=30&before=<ISO date>`              | Paged message history (limit 1–100)           |
| POST   | `/:id/messages`  | `{ message }`, `?stream=true`              | Ask a question                                |

### Streaming

Send `?stream=true` or `Accept: text/event-stream` to get SSE. Each event is `data: <json>`:

```
data: {"type":"sources","sources":[{"documentId":"…","filename":"report.pdf","chunkText":"…","score":0.82}]}
data: {"type":"token","content":"The report "}
data: {"type":"token","content":"finds that…"}
data: {"type":"done","id":"…","createdAt":"…"}
```

On failure the stream sends `{"type":"error","message":"…"}` and closes. If the client disconnects, generation stops and the partial answer is not saved.

Without streaming, the response is `{ success: true, data: { id, answer, sources, createdAt } }`.

### Health

`GET /api/health` returns `{ status: "ok", timestamp }`.

---

## Example Requests

```bash
# Register
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com","password":"secret123"}'

# Upload a document
curl -X POST http://localhost:5000/api/documents/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@./report.pdf"

# Open a chat for that document
curl -X POST http://localhost:5000/api/chats \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"documentIds":["<DOCUMENT_ID>"]}'

# Ask a question (streamed)
curl -N -X POST "http://localhost:5000/api/chats/<CHAT_ID>/messages?stream=true" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message":"What are the key findings?"}'
```

---

## Deployment Notes

- Uploaded files are written to local disk (`uploads/`). On hosts with ephemeral storage, the originals are lost on restart. The indexed chunks in MongoDB are not affected.
- Set `CLIENT_URL` to the deployed frontend origin for CORS and for correct reset links.
- `npm run build` only installs dependencies (`--legacy-peer-deps`); there is no compile step.
