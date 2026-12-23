# Atlas AI — Banque Atlas Finance

Enterprise AI Challenge 2026/2027 (3e année, Génie Informatique).  
A role-aware internal banking assistant combining scope-filtered RAG, controlled tool calling, stateful security checks, a LoRA request classifier, and MLflow observability.

- **Repo submission (freeze):** Monday, December 28, 2026
- **Live defense:** Tuesday, December 29, 2026 (10 min presentation, 5 min live demo, 5 min Q&A)

## Core Features
- **Streamlit UI:** Login with role-based session, streaming chat, source citations, 2-step confirmation buttons for irreversible actions, and a masked compliance audit view.
- **RAG (`faiss-cpu` + `multilingual-e5-small`):** Separate FAISS indexes per scope (`public`, `conseiller`, `conformite`), citations (`title + section`), and explicit out-of-context refusal.
- **Business Tools (SQLite + SQLAlchemy + `Decimal`):** `get_account_balance`, `simulate_loan`, `block_card` (stateful 2-step UI confirmation), and `create_complaint` (idempotent).
- **Security:** Session-injected RBAC checked in Python tool code (never only in the prompt), RIB/card masking across outputs/logs/traces, `audit_logs`, and prompt-injection defenses.
- **LoRA Track:** Multilingual DistilBERT + PEFT LoRA classifier (`FRAUDE`, `FRAIS`, `CARTE`, `CREDIT`, `COMPTE`, `AUTRE`) benchmarked against prompt-only LLM classification.
- **Evaluation & Observability:** 20+ annotated RAG questions (`P@k`, `MRR`), unauthorized-role and prompt-injection test suite, and filtered MLflow tracing.

## Tech Stack
Python 3.11, Streamlit, Pydantic, `sentence-transformers`, `faiss-cpu`, SQLAlchemy/SQLite, MLflow, scikit-learn, Pytest, Faker, PyTorch/Transformers/PEFT (Colab T4 for LoRA training), and Ollama (`qwen3:4b`) with optional free API fallback (Groq/Gemini) on masked fictional data.

## Project Structure
```text
atlas-ai/
├── app.py
├── README.md
├── ARCHITECTURE.md
├── requirements.txt
├── .env.example
├── .gitignore
├── data/
│   ├── contract.json
│   ├── docs/{public,conseiller,conformite}/
│   ├── eval/
│   └── lora/
├── prompts/
├── notebooks/
├── src/
│   ├── schemas.py
│   ├── ui/
│   ├── agent/
│   ├── llm/
│   ├── classification/
│   ├── rag/
│   ├── tools/
│   ├── security/
│   ├── database/
│   └── evaluation/
├── tests/
└── docs/
```

## Setup & Run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Initialize the database, build the per-scope FAISS indexes, and start Streamlit:

```bash
python -m src.database.seed
python -m src.rag.indexer
streamlit run app.py
```

Optional MLflow UI (in a second terminal):

```bash
mlflow ui --backend-store-uri file:./mlruns
```

## Demo Accounts
Seeded by `src/database/seed.py`. Configure demo passwords via `.env` (see `.env.example`).

| Role | Demo Email | Access Scope |
| :--- | :--- | :--- |
| `client` | `client@atlas.test` | Own accounts, cards, complaints, `public` docs |
| `conseiller` | `conseiller@atlas.test` | Assigned clients (balance & complaints only; cannot block cards), `public` + `conseiller` docs |
| `conformite` | `conformite@atlas.test` | Read-only masked `audit_logs` & authorized alerts, `public` + `conformite` docs |

## Tests & Evaluation

```bash
pytest
python -m src.evaluation.eval_rag
python -m src.evaluation.eval_security
```

## Team Branches & Workflow
Work inside your assigned branch and integrate onto `main` daily at **20:00**:
- `feat/agent-ui` — `src/llm/`, `src/agent/`, `src/ui/`, `src/schemas.py`, `prompts/`, `app.py`
- `feat/rag` — `data/docs/`, `src/rag/`, `data/eval/`, `src/evaluation/eval_rag.py`
- `feat/tools-security` — `src/database/`, `src/tools/`, `src/security/`, `src/evaluation/eval_security.py`, `src/evaluation/mlflow_utils.py`, `tests/`
- `feat/lora` — `data/lora/`, `notebooks/`, `src/classification/`

Rules:
- Never commit `.env`, `*.db`, `mlruns/`, FAISS index binaries, or model weights.
- Use the exact role, scope, tool, and intent label names from `data/contract.json`.
- Reference `Closes #<issue>` in PR descriptions to auto-close GitHub Issues.

## Defense Checklist (Before Dec 28)
- Fresh-clone installation verified on a second machine
- Pinned versions in `requirements.txt`
- 8–12 page report and slides completed
- Live demo rehearsed: cited RAG answer, exact credit simulation, 2-step card block, unauthorized-access attempt, and out-of-context refusal
