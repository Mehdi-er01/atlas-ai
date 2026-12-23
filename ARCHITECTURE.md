# Atlas AI — Architecture (Banque Atlas Finance)

## 1. Architectural Decision
Modular Python monolith built around a Streamlit UI, direct Python module calls, SQLite (via SQLAlchemy), FAISS, a fine-tuned LoRA intent classifier, MLflow observability, and a single provider-swappable LLM wrapper (`ollama` local `qwen3:4b`, or Groq/Gemini fallback on masked fictional data).

```text
Streamlit UI (session + streaming chat + 2-step confirmation buttons)
        │
        ▼
Python Orchestrator (agent loop, max 3 tool calls)
  ├── llm/              → single LLM client (versioned prompts, model, temp)
  ├── classification/   → DistilBERT + LoRA intent tagger (advisory only)
  ├── rag/              → per-scope FAISS indexes (public / conseiller / conformite)
  ├── tools/ + security/ → Pydantic validation, RBAC, masking, atomic SQLite ops
  └── evaluation/       → filtered MLflow traces & offline metrics
```

## 2. Core Principles
1. **Strict authority separation:** The classifier suggests an intent; the LLM proposes tool calls; Python code alone verifies permissions, computes numbers, and mutates state.
2. **Actor vs. account holder:** `acteur` (logged-in `UserContext`) and `titulaire` (account owner) are always distinct. Every tool receives `UserContext` from the Streamlit session—never from LLM-generated arguments.
3. **Docs vs. live data:** Products, fees, and procedures come from RAG documents; balances, card statuses, and complaints come exclusively from SQLite.
4. **No raw chat persistence:** Keep conversation history in `st.session_state` (do not store raw unmasked messages in SQLite) to prevent persisting accidental RIB/card numbers.
5. **Single source of truth:** `data/contract.json` defines shared roles, doc scopes, intent labels, tool names, interest rates, card limits, and fees so Markdown docs and tool logic stay consistent.

## 3. Roles & Permission Matrix

| Capability | `client` | `conseiller` | `conformite` |
| :--- | :--- | :--- | :--- |
| RAG documents | `public` | `public` + `conseiller` | `public` + `conformite` |
| `simulate_loan` | Yes | Yes | Yes |
| `get_account_balance` | Own accounts | Assigned clients | Denied |
| `block_card` | Own cards | Denied | Denied |
| `create_complaint` | Self | Assigned clients | Denied |
| Track complaints | Own cases | Assigned cases | Authorized alerts |
| View `audit_logs` | Denied | Denied | Yes (masked) |

Unknown actions default to **deny**.

## 4. Module Boundaries

| Module | Responsibility | Hard Boundary |
| :--- | :--- | :--- |
| `src/ui/` & `src/agent/` | Session UI, streaming, tool loop (max 3 calls) | No direct SQL access |
| `src/llm/` | Model, temperature, timeouts, versioned prompts | No execution permissions |
| `src/classification/` | Intent prediction + model version | No access-control decisions |
| `src/rag/` | Chunking, indexing, scope-filtered retrieval + citations | Never reads live account data |
| `src/tools/` & `src/security/` | Input validation, RBAC, masking, audit logging | Default-deny on unknown action |
| `src/database/` | SQLAlchemy transactions, FK enforcement, `Decimal` math | No LLM text executed as SQL |
| `src/evaluation/` | Test runners and filtered MLflow logging | No raw RIB, PAN, or user messages |

## 5. Database Schema (SQLite + SQLAlchemy)
Enable SQLite foreign keys on every connection. Store monetary amounts as integer **centimes** and compute loan math with `Decimal`. (`conversations`, `messages`, and `loan_simulations` tables are intentionally omitted for the 5-day build.)

- `users` (`id`, `email` UNIQUE, `password_hash`, `role`, `status`)
- `client_assignments` (`client_id`, `advisor_id`, UNIQUE pair; roles verified)
- `accounts` (`id`, `account_ref` UNIQUE, `user_id`, `rib_masked`, `balance_centimes`, `currency`)
- `cards` (`id`, `card_ref` UNIQUE, `account_id`, `last4`, `status`) — never identify cards by `last4` alone
- `transactions` (`id`, `account_id`, `amount_centimes`, `label`, `created_at`)
- `complaints` (`id`, `complaint_ref` UNIQUE, `client_id`, `created_by`, `category`, `description`, `status`)
- `action_confirmations` (`id`, `session_id`, `actor_id`, `target_ref`, `action`, `step`, `expires_at`, `consumed_at`)
- `operation_requests` (`idempotency_key` UNIQUE, `actor_id`, `result_ref`, `created_at`)
- `audit_logs` (`id`, `correlation_id`, `actor_id`, `role`, `action`, `target_masked`, `decision`, `reason`, `created_at`)

## 6. Business Tools & Safety Flows
All LLM-supplied tool arguments pass through Pydantic schemas with `extra="forbid"`.

- **`get_account_balance(account_ref)`:** Filter by allowed `account_ref` and authorized owner/assignment before reading; return balance in centimes, currency, and masked reference.
- **`simulate_loan(amount, duration_months, product_code | annual_rate_pct)`:** Prefer `product_code` from `data/contract.json` (allow explicit custom rate only on user request). Monthly rate $i = t / 1200$, payment $M = C \cdot \frac{i}{1 - (1 + i)^{-n}}$ (or $C / n$ if $i = 0$), rounded once at the end with `Decimal`. Reference test: `100 000 MAD`, `60 months`, `5%` → `1 887.12 MAD/month`.
- **`block_card(card_ref)` (stateful 2-step UI confirmation):**
  1. Model proposes `block_card`; tool checks ownership and `active` status, creates a step-1 row in `action_confirmations`, and pauses the agent loop immediately.
  2. First UI click binds the target card to the session and warns that blocking is irreversible.
  3. Second UI click re-verifies RBAC, expiry, step, and card status; updates `cards` (`WHERE status = 'active'`), consumes `action_confirmations`, and inserts into `audit_logs` inside a single atomic transaction.
  4. Logout, refusal, target change, or timeout cancels the pending confirmation. Failed/refused attempts are logged outside rolled-back transactions.
- **`create_complaint(category, description, client_ref?)`:** Uses `operation_requests` idempotency key to prevent duplicate tickets on Streamlit reruns or retries.
- **Asset discovery:** UI/session injects the actor's masked references (`account_ref`, `card_ref`, assigned clients) so the model never guesses internal IDs.

## 7. AI Pipeline

### RAG
- 15–20 Markdown documents across `data/docs/{public,conseiller,conformite}/` (products, fees, claim procedures, role guides). Cite `doc title + section`.
- Chunk size: ~300 tokens, 50-token overlap.
- Embedding model: `intfloat/multilingual-e5-small` (normalize vectors; prefix chunks with `passage: ` and queries with `query: `).
- Build **separate FAISS indexes per scope** and select allowed indexes before vector search.
- Treat retrieved chunks as untrusted data (embedded instructions cannot trigger tools). Below relevance threshold → refuse explicitly (`"Les documents accessibles ne permettent pas de répondre."`).

### Classification (LoRA vs. Prompt-Only)
- Labels: `FRAUDE` (unrecognized debit/transaction), `FRAIS`, `CARTE`, `CREDIT`, `COMPTE`, `AUTRE` (general/unrecognized query intent).
- Dataset: 400–600 French banking requests (grouped by paraphrase before splitting 70/15/15, e.g., 420/90/90), including typos and ambiguous phrasing.
- LoRA track: Multilingual DistilBERT (`SEQ_CLS`) with PEFT LoRA (`r=8`, `alpha=16`, `dropout=0.1`, target modules `q_lin`, `v_lin`), saving the best checkpoint by validation macro-F1 (train on Colab T4).
- Baseline: Prompt-only classification via the primary LLM on the exact same held-out test split (track invalid outputs, macro-F1, recall per class, confusion matrix, latency). Note in the report that different base models prevent isolating LoRA's effect alone.

## 8. Security, Masking & Observability
- Mask 24-digit Moroccan RIBs and 16-digit card numbers (spaces/hyphens tolerated), keeping only the last 4 digits, **before** returning tool outputs, writing `audit_logs`, or logging MLflow spans.
- Never decorate raw DB/tool functions directly with `@mlflow.trace`; log masked payloads explicitly via span inputs/outputs.
- Hash demo user passwords with `hashlib.scrypt` or `bcrypt`.
- Keep retrieved content and user messages strictly separated from system instructions and tool authorization logic.

## 9. Validation Targets
| Component | Test Set | Evidence Kept |
| :--- | :--- | :--- |
| RAG | 20 annotated questions | `P@k`, `MRR`, citation accuracy, out-of-context refusals |
| Agent | 8 tool scenarios (incl. cancellation) | Tool/args called, DB state before & after |
| Security | 5 unauthorized accesses, 4 prompt injections, 3 out-of-context queries | Proper denials, masked audit entries, zero forbidden writes |
| Classification | 90 held-out test requests | Macro-F1, accuracy, per-class recall, confusion matrices |
| Latency | Timed calls & end-to-end turns | Mean & p95 latency per version |

## 10. Open Day 1 Decisions
- [ ] Populate `products` (credits, cards, fees) in `data/contract.json`
- [ ] Benchmark local Ollama (`qwen3:4b`) tool-calling latency (with thinking mode off if supported) vs. Groq/Gemini fallback
- [ ] Lock `FRAUDE` vs. `AUTRE` boundary examples in the LoRA labeling guide
- [ ] Finalize RIB/card masking regex and test edge cases
