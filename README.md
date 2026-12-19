# UndoGraph

**An undo button for AI agents.** UndoGraph records every action an agent takes in a business system, works out what really happened, and reverses the mistakes. It never overwrites a person's fix, and no undo runs before a person has approved it.

> This repository describes the project's design and results. The source code is not public yet.

<!-- Demo: add docs/images/demo.gif (about 30 seconds: timeout → retry → duplicate found → approval → verified undo) and uncomment:
![UndoGraph demo](docs/images/demo.gif)
-->

## The problem

AI agents now pay suppliers, grant access and post to the ledger, often across several systems in one run. When a step goes wrong, nobody knows what really happened:

- A timeout reports "failed", and the retry **pays the supplier twice**.
- Admin access goes to **the wrong person**.
- A system reports "completed" when **nothing actually happened**.
- A blind rollback **overwrites the fix** a person already made by hand.

Today, cleanup means digging through logs and reversing each step by hand.

## What UndoGraph does

| Step | Behaviour |
|---|---|
| **Record** | Every tool call leaves a receipt, written *before* the call runs. Adding this takes one decorator, `@undoable`. |
| **Check what really happened** | When an outcome is unknown (a timeout, a lost response), it asks the target system instead of trusting the agent's log. |
| **Plan** | Undo a whole run, a single action, or only the duplicates. A preview shows what each undo would do before anything changes. |
| **Approve** | A person approves the plan. Any record that changed after the agent touched it needs a second, specific approval. |
| **Undo once** | Every undo call carries an idempotency key, so a crash or retry never undoes twice. |
| **Verify** | A fresh read of the target system must show the undo landed. The undo call's own "200 OK" is never trusted. |
| **Escalate** | Anything irreversible or without an undo rule goes to a person. Nothing is skipped silently. |

**No AI decides what to undo.** Undo follows fixed rules. An LLM can *draft* a new rule, but each draft is tested in a sandbox and approved by a person before it is used.

## How it fits in

```python
@tool                                   # LangChain, OpenAI Agents SDK, or no framework at all
@undoable(undo=void_supplier_payment,   # how to reverse it
          read=get_supplier_payment,    # how to read the live record
          verify=lambda p: p["status"] == "voided")
def create_supplier_payment(supplier_id: str, amount: int) -> dict: ...
```

- **SDK:** developers wrap the tools they already have. Agents and frameworks stay as they are.
- **Console:** people see what agents did, preview and approve undos, and watch each one get verified. It also shows rule coverage, workers and metrics.
- **Workers:** undo jobs run on the company's own workers, next to its own tools and credentials. The console never calls the target systems itself.

Works with LangChain / LangGraph, the OpenAI Agents SDK, Temporal-based agent platforms, and plain Python.

## Architecture

```mermaid
flowchart LR
    subgraph Agent["Agent process"]
        A[Agent framework] --> T["Tool wrapped with @undoable"]
    end
    T -- "receipt before and after each call" --> DB[(PostgreSQL<br/>receipts, undo runs,<br/>approvals, job queue)]
    T -- "the real action" --> S[Target systems<br/>payments, access, ledger]

    C[Console<br/>React + FastAPI] -- "read runs, queue jobs,<br/>record approvals" --> DB
    P((Person)) -- "preview, approve" --> C

    subgraph Worker["Worker, on the company's network"]
        W[undog worker] --> PL[Planner]
        PL --> R[Recovery]
    end
    W -- "claim jobs under a lease" --> DB
    PL -- "check what really happened" --> S
    R -- "undo, then verify" --> S
```

The database is the only link between the console and the workers. Workers connect out and open no port. More detail: [docs/architecture.md](docs/architecture.md).

## Results

Four ERP failure scenarios, each played through three systems with the same faults. Grading reads the target systems' own records, never UndoGraph's receipts.

| Metric | Do nothing | Blind undo | **UndoGraph** |
|---|---|---|---|
| Scenarios passed (all checks, no harm) | 2 / 4 | 0 / 4 | **4 / 4** |
| Target systems end in the correct state | 2 / 4 | 4 / 4 | **4 / 4** |
| Duplicates caught | 0 / 2 | 0 / 2 | **2 / 2** |
| False duplicate flags | 0 | 0 | **0** |
| Collateral damage (e.g. a person's edit overwritten) | 0 | 1 | **0** |
| Undo writes before a person approved | 0 | 4 | **0** |

Blind undo reaches the right final state but passes no scenario: it writes without approval and overwrites a person's edit. The scenarios run against mock systems, so they test UndoGraph's logic, not real providers. Method and metrics: [docs/evaluation.md](docs/evaluation.md).

## Design decisions

The choices that shape the system, with their trade-offs, are in [docs/design-decisions.md](docs/design-decisions.md). In short:

1. **Write the receipt before acting**, so a crash mid-call still leaves a record.
2. **Trust the target system, not the log**, so timeouts and false "completed" statuses are caught.
3. **Fingerprint records after each write**, so later human edits are detected before any undo.
4. **Idempotency keys on every undo, and verify before retrying**, so nothing is undone twice.
5. **A PostgreSQL job queue with leases**, so a crashed worker's job resumes elsewhere without double work.
6. **Fixed rules, not AI decisions**, so every undo can be explained to an auditor.

## Tech stack

| Layer | Technology |
|---|---|
| SDK and planner | Python 3.11+, asyncio, Pydantic, `contextvars` |
| Storage and queue | PostgreSQL, SQLAlchemy, Alembic (`FOR UPDATE SKIP LOCKED`) |
| API | FastAPI, hashed per-user tokens |
| Console | React 19, TypeScript, Vite, TanStack Query, Tailwind |
| Integrations | LangChain / LangGraph, OpenAI Agents SDK, Temporal |
| Rule drafting | OpenAI model with a sandbox test harness |
| Quality | pytest (unit and multi-process integration), Vitest, ruff, pyright, GitHub Actions, Docker |

## Status and roadmap

UndoGraph began as a hackathon project in December 2026 and is now developed independently.

- **Now:** real access-management tools, console on the live API, a recorded demo.
- **Next:** open-source release on PyPI, real connectors (Stripe, Okta / Entra ID, Salesforce), MCP support, a shared rule library.
- **Later:** a dependency graph that shows what undoing one step affects, a risk check that runs *before* an action, and a public benchmark.

**Known limitations:** results so far are against mock systems; irreversible actions (a sent email, a bank file) can only be flagged, not undone; every tool needs an undo rule written or drafted.

## Contact

<!-- Add your name and a LinkedIn or email link here. -->
