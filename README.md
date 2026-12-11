# ServiceMate V17 — Campus Library Services Conversational Agent

**Course:** AIMLCZG521 — Conversational AI (BITS Pilani WILP)  
**Group:** 124 | **Variant:** V17 (Domain: Library Services | Special Challenge: Mixed-Language Customers)

## Team Members
| Name | BITS ID | Email | Role & Ownership |
|---|---|---|---|
| Praveen Kumar Mishra (Team Leader) | 2025ab05198 | 2025ab05198@wilp.bits-pilani.ac.in | Architecture, Orchestrator (`src/manager.py`), Prompting & Structured Output (`src/schemas.py`, `prompts/`), Repo Coordination |
| Birender Singh | 2025ab05253 | 2025ab05253@wilp.bits-pilani.ac.in | Library Tools, SQLite DB, Safety/Idempotency, Preflight Cache (`src/tools.py`, `src/db.py`), ReAct Loop (`src/react_agent.py`, `src/baseline_router.py`) |
| Praveen Raj T | 2025aa05687 | 2025aa05687@wilp.bits-pilani.ac.in | Conversation State (`src/state.py`), Short-Term & Long-Term Memory (`src/memory.py`), Privacy & Token Budget (`src/context_budget.py`) |
| Selvarajan T | 2025ab05201 | 2025ab05201@wilp.bits-pilani.ac.in | Mixed-Language Handler (`src/lang_handler.py`), LLM Client & Logging (`src/llm_client.py`, `src/logger.py`), 36-Case Eval Harness (`eval/run_all_experiments.py`) |

## Quick Setup (BITS Prayogshala / Local)

```bash
# 1. Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure environment
cp .env.example .env
# Edit .env: set LLM_PROVIDER=ollama (BITS Prayogshala) or local_sim (offline dry run)

# 4. Pull models on BITS Prayogshala (Ollama)
ollama pull qwen2.5:7b-instruct
ollama pull llama3.1:8b-instruct
```

## Running ServiceMate

### Interactive CLI Demo (Supports Crash/Restart Resume)
```bash
# Start fresh session with seeded synthetic DB
python cli.py --reset-db --member MEM101 --session SES-DEMO-01 --date 2026-11-15

# To test crash & restart mid-confirmation: press Ctrl+C after confirmation prompt, then run:
python cli.py --member MEM101 --session SES-DEMO-01 --date 2026-11-15
```

### Run Full Reproducible Evaluation Suite (Generates Unedited Log)
```bash
python eval/run_all_experiments.py
```
Outputs:
- `logs/servicemate_run.jsonl` — unedited JSONL log of every LLM call, tool call, and evaluation result (PII-scrubbed).
- `eval/summary_metrics.json` — aggregated accuracy, latency (P50/P95/P99), token usage, and monthly cost metrics.

### Run Unit & Integration Tests
```bash
pytest -v tests/test_servicemate.py
```

## Repository Structure
- `cli.py` — Interactive terminal interface
- `src/manager.py` — Main conversation orchestrator & pattern router
- `src/react_agent.py` & `src/baseline_router.py` — Custom ReAct loop & single-shot baseline
- `src/tools.py` & `src/db.py` — Validated SQLite tools, ownership checks, idempotency, preflight eligibility & TTL cache
- `src/state.py`, `src/memory.py`, `src/context_budget.py` — Persistent state, STM/LTM, privacy rules, priority budget manager
- `src/lang_handler.py` — Challenge 2: Hinglish & Tanglish detector, normalizer, relative date parser
- `src/llm_client.py` & `src/logger.py` — Ollama / OpenAI-compatible client & PII-scrubbed JSONL logger
- `prompts/system_v1.txt`, `prompts/system_v2.txt` — Versioned system prompts
- `data/test_cases.json` — Fixed 36-case test suite (33.3% mixed-language)
- `eval/run_all_experiments.py` — Automated benchmark runner
- `logs/servicemate_run.jsonl` — Unedited execution log
- `docs/demo_video_script.md` — 16-minute Microsoft Stream demo plan

## Tagging for Submission
```bash
git add .
git commit -m "Final ServiceMate V17 release for Assignment 1"
git tag assignment-1
git push origin main --tags
```
