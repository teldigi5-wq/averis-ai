<div align="center">

# 🔎 Averis

### Evidence-first academic integrity and similarity analysis

![Next.js](https://img.shields.io/badge/Next.js-Web-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%2B%20RLS-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Python](https://img.shields.io/badge/Python-Similarity%20Engine-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pgvector](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

**A zero-cost-first student SaaS for document similarity evidence. It never pretends an LLM can prove plagiarism or AI authorship.**

[Overview](#overview) · [Architecture](#architecture) · [Getting started](#getting-started) · [Challenges](#engineering-challenges-and-how-we-solved-them) · [Roadmap](#roadmap) · [CI](https://github.com/teldigi5-wq/averis-ai/actions)

</div>

---

## Overview

Averis follows the workflow of commercial similarity checkers while keeping the analysis **transparent, deterministic and reviewable**. AI is optional and advisory, and similarity evidence is always kept separate from any claim of misconduct.

| Area | What is implemented |
|---|---|
| **Document ingestion** | TXT, PDF and DOCX extraction with adversarial parser hardening |
| **Similarity evidence** | Word shingles + Jaccard, sentence matching (RapidFuzz), MinHash candidate fingerprints |
| **Evidence report** | Side-by-side highlighted viewer, per-source coverage, quote and bibliography exclusion, printable PDF report |
| **Scholarly verification** | DOI normalisation, live Crossref search and resolution, citation-to-reference consistency audits |
| **Revision Studio** | Citation-aware and quote-aware revision support, private in-browser AI |
| **Student SaaS** | Supabase Auth and RLS, scan credits, private scan history, password recovery, self-service export and delete |
| **Billing** | Creem subscriptions with idempotent webhook handling |
| **Integrity boundary** | Similarity and AI-writing indicators are review aids, never automatic proof |

## Architecture

```mermaid
flowchart LR
    subgraph Web["apps/web (Next.js)"]
        UI[Workspace · Report · Studio · Pricing]
        BAI[Private in-browser AI]
    end

    subgraph API["services/api (FastAPI)"]
        AUTH[Supabase session verification]
        ING[Ingestion<br/>magic and container checks · resource budgets]
        SIM[Similarity engine<br/>shingles · Jaccard · RapidFuzz · MinHash]
        REF[Reference intelligence<br/>Crossref · DOI · citation audit]
        CR[Credits and rate limits<br/>atomic, server-side]
        AIP[AI provider abstraction<br/>Ollama default · optional cloud]
    end

    SB[(Supabase Postgres<br/>RLS · profiles · scan history)]
    PG[(PostgreSQL + pgvector<br/>source corpus · fingerprints)]
    CREEM[[Creem billing webhooks]]
    CROSS[[Crossref public API]]

    UI -->|JWT| AUTH --> CR --> SIM
    UI --> ING --> SIM
    SIM --> PG
    REF --> CROSS
    CR --> SB
    CREEM -->|idempotency ledger| CR
    AIP -.advisory only.-> UI
```

**Design principle:** the similarity score is computed by deterministic code from evidence you can inspect. Model output is only an explanation layer and is never the score. See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Repository layout

```text
averis-ai/
├── apps/web/              Next.js web application
├── services/api/          FastAPI API, analysis services, migrations
├── docs/                  Architecture, roadmap, security and deployment guides
├── .github/workflows/     CI (backend tests, frontend build, secret hygiene)
├── docker-compose.yml     Local PostgreSQL/pgvector, Redis, MinIO
└── .env.example
```

## Getting started

### 1. API

```bash
cd services/api
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000     # docs at http://localhost:8000/docs
```

### 2. Web

```bash
cd apps/web
npm install
npm run dev                                   # http://localhost:3000
```

### 3. Optional local infrastructure

```bash
docker compose up -d                          # PostgreSQL + pgvector, Redis, MinIO
```

### Optional local AI

```env
AI_PROVIDER=ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:4b
```

Core similarity checking never needs an AI provider. See [`docs/ZERO_COST_SAAS.md`](docs/ZERO_COST_SAAS.md) and [`docs/DEPLOY_ZERO_COST_BETA.md`](docs/DEPLOY_ZERO_COST_BETA.md) for Supabase and Vercel setup.

## API examples

**Compare two blocks of text:** `POST /api/v1/similarity/compare`

```json
{
  "document_text": "Machine learning improves intrusion detection systems.",
  "source_text": "Intrusion detection systems can be improved with machine learning.",
  "source_name": "reference-paper.txt"
}
```

**Extract a document:** `POST /api/v1/documents/extract` (multipart, `file` field: `.txt`, `.pdf` or `.docx`)

## Engineering challenges and how we solved them

| # | Challenge | How we solved it |
|---|---|---|
| 1 | **Duplicate or out-of-order billing webhooks** granting or removing credits twice | A **webhook idempotency ledger** makes credit mutations idempotent. Pause, resume and cancel transitions are guarded and locked, ended cancellations are persisted once, and the provider's "cancelled" spelling variants are normalised. |
| 2 | **Credit races** (two scans spending the last credit) | Credits are consumed **atomically on the server**, and ended entitlements are reconciled before any scan uses them. |
| 3 | **Malicious uploads** | Magic-byte and container validation, filename safety and resource budgets in the parser. Original files are **not persisted** in the beta flow. |
| 4 | **Misconfigured auth silently opening the beta** | Beta and production auth **fail closed**. The Supabase secret key is sent only as `apikey`, and secret-shaped values are banned from tests. |
| 5 | **Leaked credentials** | A repository secret-hygiene CI gate scans tracked files for Creem and Supabase credentials, with ignore policies for `.vercel` and environment files. |
| 6 | **Rate limiting on serverless,** where in-memory limits do not work | **Supabase-backed distributed** per-user rate limiting. |
| 7 | **Monorepo builds on Vercel deploying the wrong app** or skipping needed builds | Project-root ignored-build protection, with a hardened fallback for stale or missing previous deployment SHAs. |
| 8 | **An LLM returning empty proposals** (Groq GPT-OSS) | Empty cloud proposals are detected and rejected, and the deterministic path stays primary. |
| 9 | **A layered UI accumulating residue across many iterations** | UI layers were consolidated into one premium tool shelf, with scroll reset across routes and keyboard-reachable pricing on mobile. Studio accessibility is certified. |

## Branches and development workflow

| Prefix | Purpose |
|---|---|
| `main` | Deployed beta |
| `feat/*`, `feature/*` | Product features (Studio, evidence, reference intelligence, billing) |
| `fix/*`, `hardening/*`, `security/*` | Fixes and hardening |
| `dependabot/*`, `chore/*`, `docs/*` | Dependencies, maintenance and documentation |

## Roadmap

| Milestone | Status |
|---|---|
| **M1** Foundation: extraction, shingles, sentence matching, CI | ✅ Done |
| **M1.5** Zero-cost student SaaS: Supabase Auth and RLS, credits, deployed beta | ✅ Done (end-to-end production scan certification pending) |
| **M2** Corpus and semantic similarity | 🟡 Schema, pgvector, MinHash done. BGE-M3 worker and semantic reranking next. |
| **M3** Evidence report: viewer, coverage, exclusions, PDF report | ✅ Done |
| **M4** Scholarly verification: Crossref, DOI, citation audits | 🟡 Current milestone |
| **M5** Educator and institution workflows: courses, batch, collusion graph | ⏳ Planned |
| **M6** Advanced intelligence: multilingual, authorship consistency, human review | ⏳ Planned |
| **M7** Code integrity: AST and token-normalised similarity | ⏳ Planned |
| **M8** Production hardening: malware sandbox, SLOs, secret rotation | 🟡 In progress |

Full checklist: [`docs/ROADMAP.md`](docs/ROADMAP.md)

## License

MIT · Built by [Poojana Kaveesh Sellahewa](https://poojana-portfolio.vercel.app/)
