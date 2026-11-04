# CodeRecall AI (418: Infinite Sleep Loop)

**A personal AI assistant for competitive programmers.** Connect your Codeforces, LeetCode, and CodeChef accounts, then ask questions about your own submission history in plain English.

Built for **HackWithAditya**, AI For Bharat track. Team: CodeRecall AI.

---

## The Problem

Competitive programmers solve problems on several platforms, and each one keeps its own history in its own format. Finding weak topics, repeated mistakes, or the right next problem means checking every site by hand. Existing profile pages and stats dashboards show one platform at a time and cannot answer open questions about your full history.

## The Solution

CodeRecall AI brings all of your submissions into one place and lets you ask about them.

1. **Connect** your Codeforces, LeetCode, and CodeChef handles.
2. **Sync** your submissions into one common format. Re-syncing never creates duplicates.
3. **Index** each submission, with its source code, as searchable vectors for your account only.
4. **Ask** a question in plain English. The assistant answers using only your data.

Example questions:
- "Which topics do I struggle with most?"
- "Compare my Codeforces and LeetCode performance on graph problems."
- "What should I practice next?"

## Key Features

**Data collection and sync**
- Pulls submissions from Codeforces (official API), LeetCode (public GraphQL), and CodeChef (profile pages, with rate-limit handling).
- Converts every platform's data into one schema, so a single question can span all three sites.
- Duplicate-free sync: re-running a sync adds only new submissions.
- Stores source code with each submission when it is available.

**Browse and search**
- Dashboard with stats across all linked platforms.
- My Submissions explorer with filters for platform, verdict, and language, plus a code view.
- Semantic Search over your own submissions.
- My Profiles page showing linked accounts.

**AI assistant**
- Knowledge Chat (Personal Coding Mentor) for plain-English questions.
- Intent-aware answers. Each question is classified as DIRECT, ANALYTICAL, COMPARISON, or RECOMMENDATION, and the prompt is shaped to match.
- Grounded answers. The assistant works only from retrieved submissions and stats, and is instructed not to invent problems, verdicts, or ratings.
- Works with Gemini, OpenAI, Groq, or a built-in mock provider, selected through configuration.

**Privacy and accounts**
- JWT authentication and bcrypt password hashing.
- Per-user data isolation: every database query and vector search is filtered by the logged-in user.
- Public profile lookup for friends. It reads public data and saves nothing.

**Demo-friendly**
- Mock mode runs the full RAG pipeline with no API key, so anyone can try the app immediately.

## How It Works: The RAG Pipeline

RAG (Retrieval-Augmented Generation) means the system first finds the relevant data, then gives it to an AI model along with the question. The model answers from that data, not from memory.

1. **Receive** the question with the user's identity from the JWT.
2. **Detect intent**: DIRECT, ANALYTICAL, COMPARISON, or RECOMMENDATION.
3. **Retrieve** through five sources, all filtered to the current user:
   - Tag match
   - Title or problem ID match
   - Metadata match (platform, verdict, language, date)
   - Source code text match
   - Vector search (meaning-based, using all-MiniLM-L6-v2 embeddings)
4. **Filter** with top-K = 20, a similarity threshold of 0.22, and a 12,000-character context cap.
5. **Build the prompt** from the question, the intent template, the user's stats, and the retrieved submissions.
6. **Generate** the answer with the configured LLM provider, or the mock provider.
7. **Return** the answer to the Chat page.

Why five retrieval sources? Vector search finds similar meanings but can miss exact matches such as a problem ID. Tag and metadata filters are precise but miss concepts described in different words. Source code search catches specific patterns. Together they cover each other's gaps.

## Architecture

CodeRecall AI has three layers: a React frontend, a FastAPI backend, and two storage systems. The backend also talks to external platform APIs and an LLM provider.

```
+------------------------------------------------------------+
|       React 19 Frontend (Vite, Axios, lucide-react)        |
|                                                            |
|  Pages: Auth, Onboarding, Dashboard, Profiles,             |
|  Submissions, Search, Chat, Public Profiles                |
+------------------------------------------------------------+

                        |  HTTPS / JSON, JWT in Authorization header
                        v
+------------------------------------------------------------+
|      FastAPI Backend (Uvicorn, SQLAlchemy, Pydantic)       |
|                                                            |
|  main.py          routes for every page and API call       |
|  auth/            JWT issue and verify, bcrypt hashing     |
|  collectors/      Codeforces, LeetCode, CodeChef           |
|  preprocessing/   submission documents, 1000/150 chunks    |
|  vectorstore/     embeddings and per-user ChromaDB index   |
|  rag/             intent, 5-source retrieval, prompts      |
|  services/llm.py  Gemini, OpenAI, Groq, Mock               |
+------------------------------------------------------------+
          |                       |                            |
          v                       v                            v
+------------------+   +--------------------+   +----------------------------+
|      SQLite      |   |      ChromaDB      |   |       Platform APIs        |
|                  |   |                    |   |                            |
|  users           |   |  vector chunks     |   |  Codeforces (official API) |
|  submissions     |   |  one collection    |   |  LeetCode (GraphQL)        |
|  source code     |   |  per-user filter   |   |  CodeChef (profile pages)  |
+------------------+   +--------------------+   +----------------------------+
                                                               |
                                                               v
                                           +--------------------------------------+
                                           |             LLM Provider             |
                                           |                                      |
                                           |  Gemini | OpenAI | Groq | Mock       |
                                           +--------------------------------------+
```

**Layer responsibilities**
- **Frontend:** Single-page app with eight pages. It holds the logged-in user in React context and calls the backend only through `services/api.js`.
- **Backend:** FastAPI routes handle requests, check the JWT, and call the right module. Collectors fetch submissions, the preprocessing step builds searchable documents, and the RAG module answers questions.
- **SQLite:** The system of record for users, submissions, and source code.
- **ChromaDB:** Stores embedding vectors for submission chunks. Every search is filtered by user ID.
- **External services:** Three platform APIs for data, and one LLM provider for answers. Mock mode replaces the LLM.

**Data flow: sync**
1. The user starts a sync from the Onboarding or Profiles page.
2. Each platform collector fetches submissions and converts them to the common schema.
3. Records that already exist are skipped, and new ones are written to SQLite.
4. Each new submission is turned into a document, split into 1000-character chunks with 150-character overlap, embedded, and stored in ChromaDB under the user's ID.

**Data flow: question**
1. The Chat page sends the question with the JWT.
2. The backend verifies the token and extracts the user ID.
3. The RAG module detects intent, runs five retrieval sources, filters the results, and builds the prompt.
4. The LLM service sends the prompt to the configured provider and returns the answer to the frontend.

**Data flow: public profile**
A visitor requests a profile by handle. The backend fetches public data and returns it without writing anything to the database.

**Design decisions**
- **SQLite for records, ChromaDB for vectors.** Each store does the job it is best at.
- **One common schema.** Adding a platform means writing one collector. Retrieval and chat stay unchanged.
- **One LLM service module.** Switching providers is a configuration change.
- **Chunks of 1000 characters with 150-character overlap.** Details at a chunk boundary, such as a function signature, appear in at least one chunk.
- **Similarity threshold and context cap.** These keep irrelevant material out of the prompt.

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Frontend | React 19, Vite, Axios, lucide-react | Fast, component-based UI |
| Backend | FastAPI, Uvicorn, Pydantic, SQLAlchemy | Typed, validated API with automatic docs |
| Auth | PyJWT, bcrypt | Stateless login tokens and secure password hashing |
| Relational storage | SQLite | Simple, file-based store for users, submissions, and code |
| Vector storage | ChromaDB | Per-user similarity search |
| Embeddings | sentence-transformers (all-MiniLM-L6-v2) | Compact model with good semantic quality |
| LLM | Gemini, OpenAI, Groq, Mock | Provider choice, and a free mock for demos and tests |
| Testing | pytest | Covers auth, collectors, sync, source code, schemas, vector store, and RAG |

## Project Structure

```
backend/app/
  main.py            API routes
  collectors/        Codeforces, LeetCode, CodeChef collectors
  preprocessing/     submission documents and chunking
  vectorstore/       embeddings and ChromaDB indexing
  rag/               intent detection, retrieval, prompts
  services/llm.py    LLM provider interface
  auth/              JWT and password handling
frontend/src/
  pages/             Auth, Onboarding, Dashboard, Profiles, Submissions,
                     Search, Chat, Public Profiles
  components/        reusable UI components
  context/           shared app state, including the logged-in user
  services/api.js    all backend calls
```

## Getting Started

### Prerequisites
- Python 3
- Node.js and npm
- Git

### 1. Clone
```bash
git clone https://github.com/Pragnyayelisetti/CompetitiveProgrammingUsingRAG
cd CompetitiveProgrammingUsingRAG
```

### 2. Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Set the LLM provider, its API key, and the JWT secret as environment variables. The backend configuration lists the variable names. You can skip the API key entirely by using mock mode.

Start the server:
```bash
uvicorn app.main:app --reload
```

### 3. Frontend
```bash
cd frontend
npm install
npm run dev
```

The frontend sends requests to the backend address set in its API service configuration.

### 4. Try It Without an API Key
Set the LLM provider to **mock** and start both servers. Sign up, connect a platform handle, sync, and ask questions in the chat. Answers are built from your retrieved submissions.

## Running Tests

From the `backend` folder, with the virtual environment active:
```bash
pytest
```

The suite covers authentication, all three collectors, sync and duplicate prevention, source code storage, Pydantic schemas, the vector store, and the RAG pipeline. Mock mode lets the RAG tests run without a live LLM.

## Security and Privacy

- Every request to protected data requires a valid JWT.
- Passwords are stored only as bcrypt hashes.
- All SQLite queries and ChromaDB searches are scoped to the authenticated user, so one user's data cannot appear in another's answers.
- Public profile lookups save nothing.
- The LLM sees only the user's retrieved data and is instructed not to invent facts.

## Limitations

- Platforms usually provide only metadata. Answers about code require the user's source code to be stored.
- The system depends on the Codeforces, LeetCode, and CodeChef interfaces, and on LLM providers. Changes to either can affect sync or answers.
- CORS is open for local development and must be tightened before production.
- Answer quality with real LLM providers has not been formally evaluated yet.

## Roadmap

- Automatic scheduled sync
- Support for more competitive programming platforms
- Personalized practice plans with progress tracking
- Production deployment with a production-ready configuration

## Team

CodeRecall AI
- Yelisetti Pragnya (Team Lead)
- Kondepudi Jyotshna
- Patnala Asritha Satya
- Palla Sai Veera Poojitha

Repository: https://github.com/Pragnyayelisetti/CompetitiveProgrammingUsingRAG
