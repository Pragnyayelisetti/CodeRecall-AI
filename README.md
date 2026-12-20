# 🧠 CodeRecall AI

**An AI coach that turns your competitive programming history into a personalised practice plan, and answers questions grounded in your own submissions. Supports English, Telugu and Hindi.**

**Team 418 – Infinite Sleep Loop** · HackWithAditya 2026 · Track: AI For Bharat

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open-brightgreen)](FILL_FRONTEND_URL)
[![API Docs](https://img.shields.io/badge/API%20Docs-Swagger-blue)](FILL_BACKEND_URL/docs)
[![Demo Video](https://img.shields.io/badge/Demo%20Video-3%20min-red)](FILL_DEMO_VIDEO_URL)

---

## Why CodeRecall AI?

Competitive programmers practise on Codeforces, LeetCode, CodeChef and AtCoder, but their history stays split across four dashboards. Those dashboards show statistics, not insight. CodeRecall AI pulls all four histories into one place and answers questions such as *"Which topic should I practise next?"* or *"Why do I keep failing DP problems?"* using the student's own submissions as evidence.

## Highlights

- **Four-platform collection:** Codeforces, LeetCode, CodeChef and AtCoder, normalised into one schema.
- **Topic mastery score (0–100):** Combines accept rate, attempts before AC, problem difficulty and recency.
- **14-day practice plan:** Targets the three weakest topics, excludes solved problems, and tracks progress.
- **Grounded RAG chat:** Multi-source retrieval, cross-encoder re-ranking, and citation verification.
- **Citation checker:** Blocks any problem or submission ID that is not in the retrieved context.
- **Automatic sync:** Background scheduler with exponential back-off. One platform failing does not stop the others.
- **Security:** JWT with refresh tokens, rate limiting, restricted CORS, prompt-injection defence, and full account deletion.
- **Multilingual and mobile-ready:** English, Telugu and Hindi UI and chat, responsive down to 360 px, keyboard-accessible.

---

## Demo

| Screen | What it shows |
|---|---|
| Dashboard | Topic mastery chart and sync status |
| Practice Plan | 14-day plan with reasons for each problem |
| Chat | Answers in Telugu, Hindi or English with verified citations |
| Sync History | Per-platform sync results and retries |

`FILL: add 2–3 screenshots or a GIF here (e.g., docs/screenshots/dashboard.png)`

---

## Architecture

```mermaid
flowchart LR
    U[User] --> FE[React Frontend]
    FE --> BE[FastAPI Backend]
    BE --> AUTH[Auth and Security]
    BE --> COL[Platform Collectors]
    COL --> NORM[Normalisation and Chunking]
    NORM --> SQL[(SQLite)]
    NORM --> EMB[Embedding Model]
    EMB --> VEC[(ChromaDB)]
    SQL --> MAST[Mastery Engine]
    MAST --> PLAN[Practice Plan Generator]
    BE --> RAG[RAG Pipeline]
    RAG --> VEC
    RAG --> RR[Cross-Encoder Re-Ranker]
    RR --> LLM[LLM]
    LLM --> CC[Citation Checker]
    CC --> FE
```

| Component | Responsibility |
|---|---|
| React Frontend | Dashboard, chat, practice plan, sync history |
| FastAPI Backend | API, auth, business logic |
| Platform Collectors | Fetch submissions from the four platforms |
| Background Scheduler | Incremental sync every `SYNC_INTERVAL_MINUTES` |
| ChromaDB | Stores embeddings for semantic search |
| SQLite (SQLAlchemy) | Users, submissions, plans, sync records |
| RAG Pipeline | Retrieval, re-ranking, answer generation, citation check |

---

## How It Works

### 1. Connect and sync
Link your handles. The scheduler fetches only submissions newer than the last sync point, normalises them, stores them, and updates the vector index.

### 2. Measure mastery
Each topic gets a score from 0 to 100:

```text
Mastery = 100 × (w1·AcceptRate + w2·AttemptsScore + w3·DifficultyScore + w4·RecencyScore)
where w1 + w2 + w3 + w4 = 1
```

Weights used: `w1 = FILL, w2 = FILL, w3 = FILL, w4 = FILL`. Full normalisation rules are in [`docs/MASTERY_MODEL.md`](docs/MASTERY_MODEL.md).

### 3. Plan practice
The planner takes the three weakest topics and selects unsolved Codeforces problems rated between your comfort rating +100 and +300. Each day gets 3–5 problems, each with a reason such as *"multiple unsuccessful attempts in Dynamic Programming."*

### 4. Ask questions
A question goes through intent detection, then multi-source retrieval (tag, problem ID, metadata, source code, and vector search), then cross-encoder re-ranking. The LLM answers from the top results, and the citation checker verifies every ID before the answer is shown.

```text
Question → Retrieve → Re-rank → Generate → Verify citations → Answer
                                              │
                                  IDs not in context? → regenerate or remove claim
```

---

## Results

Measured on `eval/gold_set.json` (FILL: number of questions) and a dataset of 2,000 submissions.

| Metric | Target | Result |
|---|---|---|
| Recall@10, before re-ranking | Baseline | FILL |
| Recall@10, after re-ranking | ≥ 0.80 | FILL |
| Improvement over Phase-1 pipeline | Positive | FILL |
| Citation-check pass rate | 100% | FILL |
| Semantic search latency (p95) | < 300 ms | FILL |
| Mock chat latency (p95) | < 1.5 s | FILL |
| Real LLM chat latency (p95) | < 6 s | FILL |
| Backend test coverage | ≥ 70% | FILL |
| Lighthouse accessibility (Dashboard, Chat) | ≥ 90 | FILL |
| Weak-topic plan matching | ≥ 70% | FILL |

Reproduce with:

```bash
python -m eval.run_eval          # RAG recall and citation checks
python scripts/benchmark.py      # latency
pytest --cov=app --cov-report=term-missing   # coverage
```

Full evidence: [`docs/R2_EVALUATION_REPORT.md`](docs/R2_EVALUATION_REPORT.md) and Lighthouse reports in [`docs/lighthouse/`](docs/lighthouse/).

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, JavaScript, react-i18next |
| Backend | Python, FastAPI, Uvicorn, SQLAlchemy |
| Database | SQLite, ChromaDB |
| Embeddings | sentence-transformers `all-MiniLM-L6-v2` |
| Re-ranking | `cross-encoder/ms-marco-MiniLM-L-6-v2` |
| LLM | Gemini / Groq / OpenAI, or Mock Mode |
| Auth and security | JWT, password hashing, SlowAPI rate limiting |
| Scheduling and retries | APScheduler, Tenacity |
| Testing | Pytest, pytest-cov, Playwright |
| Deployment | Docker Compose; Render / Railway / HF Spaces (backend), Vercel / Netlify (frontend) |

---

## Getting Started

### Option A: Docker (recommended)

```bash
git clone https://github.com/Pragnyayelisetti/phase2-final.git
cd phase2-final
cp .env.example .env          # Windows PowerShell: Copy-Item .env.example .env
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8000 |
| API docs | http://localhost:8000/docs |

### Option B: Manual setup

**Backend**

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

**Prerequisites:** Python 3.10+, Node.js 20+, npm, Git, Docker Desktop (optional).

### No API key? Use Mock Mode

```env
LLM_PROVIDER=mock
```

Mock Mode runs the full workflow, including chat templates in all three languages, without any paid LLM API.

---

## Configuration

| Variable | Purpose |
|---|---|
| `LLM_PROVIDER` | `gemini`, `groq`, `openai` or `mock` |
| `LLM_API_KEY` | Key for the selected provider |
| `SECRET_KEY` | JWT signing secret. Use a long random value. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Access token lifetime (max 30) |
| `REFRESH_TOKEN_EXPIRE_DAYS` | Refresh token lifetime |
| `ALLOWED_ORIGIN` | The only frontend origin allowed by CORS |
| `SYNC_INTERVAL_MINUTES` | Background sync interval (5 for the demo) |
| `RATE_LIMIT_LOGIN` | Default `5/minute` |
| `RATE_LIMIT_CHAT` | Default `20/minute` |
| `DATABASE_URL` | SQLAlchemy connection string |
| `EMBEDDING_MODEL_NAME` | Sentence-transformers model |
| `CHUNK_SIZE` / `CHUNK_OVERLAP` | Text chunking for embeddings |

---

## API Overview

Interactive docs are served at `/docs` (Swagger UI).

| Group | Endpoints cover |
|---|---|
| Auth | Register, login, refresh |
| Platforms | Link accounts, trigger sync |
| Submissions | History and filters |
| Statistics | Performance summaries |
| Topic Mastery | Per-topic scores |
| Practice Plan | Generate plan, track progress |
| Chat | RAG question answering |
| Sync History | Sync records and failures |
| Account | Account and data deletion |
| Health | Liveness check |

---

## Testing

| Category | What is verified |
|---|---|
| Unit and integration | Collectors, mastery calculation, planner, retrieval |
| Security | CORS rejection, login and chat rate limits, at least five prompt-injection strings |
| User isolation | Two-user test confirming no cross-user data access |
| Sync | Incremental fetch and retry behaviour |
| Account deletion | SQL rows and ChromaDB vectors removed (`scripts/check_deletion.py`) |
| End-to-end (Playwright) | Login → sync → plan; chat; account deletion |

```bash
cd backend && pytest -v
pytest tests/test_security.py -v
cd frontend && npx playwright install && npx playwright test
```

---

## Security

- Access tokens expire within 30 minutes; refresh tokens renew sessions.
- Passwords are hashed and must be at least 8 characters with letters and digits.
- Login and chat endpoints are rate-limited and return `429` when exceeded.
- Source code and comments from platforms are treated as untrusted data, never as instructions.
- Every database query and vector search is scoped to the authenticated user ID.
- Account deletion removes user records, profiles, submissions, plans, and vectors.

To report a security issue, please open a private security advisory on GitHub rather than a public issue.

---

## Multilingual and Accessibility

- UI and chat responses in **English, Telugu and Hindi**. The language switcher is in the header.
- Code, problem names, tags and identifiers stay in English.
- Semantic HTML, labelled form fields, visible focus states, and full keyboard navigation.
- Guided onboarding tour, replayable from the help menu.

---

## Project Structure

```text
CompetitiveProgrammingUsingRAG/
├── backend/app/
│   ├── auth/            collectors/ (codeforces, leetcode, codechef, atcoder)
│   ├── scheduler/       planner/       mastery/       preprocessing/
│   ├── vectorstore/     rag/           services/      models/
│   └── main.py          config.py
├── backend/tests/
├── frontend/src/        components/ pages/ context/ services/ i18n/ e2e/
├── eval/                gold_set.json, run_eval.py
├── scripts/             benchmark.py, check_deletion.py
├── docs/                MASTERY_MODEL.md, R2_EVALUATION_REPORT.md, architecture.md
├── docker-compose.yml
└── .env.example
```

---

## Compliance

- Uses only free and open-source tools, and free-tier hosting.
- Uses public platform APIs and data. Demo accounts were used with consent.
- No real-money transactions and no real personal data beyond demo accounts.
- Runs without a paid LLM key via Mock Mode.

---

## Roadmap

- Support for more competitive programming platforms
- More Indian languages
- Voice-based coaching
- Code-level debugging hints from submission diffs
- Richer progress analytics over time

---

## Team

**Team 418 – Infinite Sleep Loop**, Aditya University, HackWithAditya 2026

| Member | Role | Ownership |
|---|---|---|
| Yelisetti Pragnya | Team Lead, Backend | FastAPI backend, auth and security, platform collectors, background scheduler |
| Kondepudi Jyotshna | RAG Pipeline | Retrieval, cross-encoder re-ranking, LLM answer generation, citation checker, evaluation |
| Patnala Asritha Satya | Frontend | React UI, dashboard, mastery chart, practice plan, chat, i18n, responsive and accessible UI |
| Palla Sai Veera Poojitha | Database | SQLite schema and SQLAlchemy models, ChromaDB vector store, data normalisation, account deletion |
---

## License

`FILL: add license, e.g. MIT`

---

*Learn from your submissions. Understand your weaknesses. Practise smarter.*
