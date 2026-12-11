# Task 8 — Microsoft Stream Demo Video Script (16 Minutes Total)

**Target Length:** 16 minutes (2 min shared intro/wrap-up + 3.5 min per team member).  
**Platform:** Microsoft Stream (ensure faculty view permission is enabled before copying the link to Page 1 of `report.pdf`).

## 00:00 – 01:30 | Shared Introduction (Praveen Kumar Mishra)
- Introduce Group 124, Variant V17 (Library Services + Mixed-Language Customers).
- Launch the app live on BITS Prayogshala (`python cli.py --reset-db --member MEM101 --session SES-DEMO-01 --date 2026-11-15`).
- Briefly show the GitHub repo at tag `assignment-1` and `logs/servicemate_run.jsonl`.

## 01:30 – 05:00 | Member 1: Praveen Kumar Mishra (2025ab05198)
- **Commits/PRs:** Show commits for `src/manager.py`, `src/schemas.py`, `prompts/system_v1.txt` -> `system_v2.txt`.
- **Design Decision:** Why we chose a hybrid pattern router (Fixed FAQ for hours, Single Tool for fines, ReAct Agent for multi-step booking) + Pydantic v2 3-stage JSON recovery instead of routing every turn through an LLM agent.
- **Live Run:** Run an out-of-scope query, an FAQ hours query, and a missing-details query (`"Reserve a book"`), showing structured JSON parsing and zero wasted tool calls.
- **Technical Problem Solved:** Fixing malformed markdown-wrapped JSON emitted by 7B local models using `repair_and_validate_turn_analysis()`.

## 05:00 – 08:30 | Member 2: Birender Singh (2025ab05253)
- **Commits/PRs:** Show commits for `src/tools.py`, `src/db.py`, `src/react_agent.py`, `src/baseline_router.py`.
- **Design Decision:** Why we added Pre-Confirmation Eligibility Preflight (`preflight_reservation_eligibility`) and SQLite `idempotency_keys` before mutating the database.
- **Live Run (Required Scenario 1 & 2):**
  1. Multi-step reservation (`"Find Clean Code and reserve it"`) showing **confirmation before change** and SQLite copy decrement.
  2. Business-rule refusal for `MEM103` (unpaid fines Rs 280 > Rs 200) and simulated DB timeout **failure recovery**.
- **Technical Problem Solved:** Preventing duplicate reservations when a patron double-submits `"yes"` using deterministic idempotency keys.

## 08:30 – 12:00 | Member 3: Praveen Raj T (2025aa05687)
- **Commits/PRs:** Show commits for `src/state.py`, `src/memory.py`, `src/context_budget.py`.
- **Design Decision:** Separating Semantic Memory (patron profile facts) from Episodic Memory (dated events) with hybrid relevance+recency ranking instead of pure recency.
- **Live Run (Required Scenario 3):**
  1. Start a reservation, hit `Ctrl+C` before confirming, relaunch `cli.py --session SES-DEMO-01`, and show **resumed pending confirmation**.
  2. Run across 3 dates (`2026-11-15`, `2026-11-19`, `2026-11-24`): save preference with consent -> update branch -> ask `"What do you remember about me?"` -> ask `"Forget my preferred branch"` -> verify complete deletion.
- **Technical Problem Solved:** Eliminating "forgotten fact leakage" where a deleted semantic preference still lingered inside `episodic_memory` and `session_state` rolling summaries, solved via cascading delete/scrub in `forget_fact()`.

## 12:00 – 15:30 | Member 4: Selvarajan T (2025ab05201)
- **Commits/PRs:** Show commits for `src/lang_handler.py`, `src/llm_client.py`, `src/logger.py`, `eval/run_all_experiments.py`.
- **Design Decision:** Handling Challenge 2 (Mixed-Language Customers) in deterministic Python preprocessing (`detect_and_normalize`) instead of bloating the system prompt with bilingual glossaries.
- **Live Run:** Run Hinglish (`"Mera fine kitna hai aur Deep Learning kitab kal ke liye reserve kar do"`) and Tanglish (`"Enna nyabagam irukku?"`), then run `python eval/run_all_experiments.py` and show `logs/servicemate_run.jsonl` (pointing out PII redaction and exact token/latency numbers).
- **Technical Problem Solved:** Controlling the ~24% BPE token inflation on Hinglish/Tanglish inputs by pairing prefix caching with compact normalized prompts.

## 15:30 – 16:00 | Shared Wrap-Up (Praveen Kumar Mishra)
- Summarize key metrics (100% pass on 36 cases, 35.5% monthly cost reduction via caching, zero leaked PII) and thank evaluators.
