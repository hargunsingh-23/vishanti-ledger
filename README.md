<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Vishanti Ledger — animated SHA-256 hex-chain hero banner" />
</p>

<p align="center">
  <a href="https://www.python.org"><img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /></a>
  <a href="https://fastapi.tiangolo.com"><img src="https://img.shields.io/badge/FastAPI-0.110.0-10b981?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /></a>
  <a href="https://www.uvicorn.org"><img src="https://img.shields.io/badge/Uvicorn-0.28.0-0b1614?style=flat-square" alt="Uvicorn" /></a>
  <a href="https://www.sqlite.org"><img src="https://img.shields.io/badge/SQLite-WAL_Mode-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" /></a>
  <a href="https://docs.python.org/3/library/hashlib.html"><img src="https://img.shields.io/badge/Integrity-SHA--256_Chain-f59e0b?style=flat-square" alt="SHA-256" /></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#key-features">Key Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#tech-stack--structure">Tech Stack &amp; Structure</a> ·
  <a href="#getting-started">Getting Started</a>
</p>

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="Divider" />
</p>

## Overview

Vishanti Ledger is a tamper-evident grievance and ticket API built with FastAPI and SQLite WAL mode. Every ticket creation appends a SHA-256-chained record into an append-only `audit_log` table guarded by SQLite triggers that block `UPDATE` and `DELETE` operations, letting callers independently verify whether any historical entry has been modified.

## Key Features

- **Database-Enforced Immutability** — SQLite triggers (`prevent_audit_tampering_update` and `prevent_audit_tampering_delete`) abort modifications or deletions on `audit_log` via `RAISE(ABORT, ...)`.
- **SHA-256 Hash Chaining** — `append_audit_entry()` computes each entry hash from `prev_hash + ticket_id + seq + actor + action + sorted JSON payload` starting from a 64-zero genesis hash.
- **Tamper-Detection Endpoint** — `GET /tickets/{ticket_id}/verify` recomputes the entire chain sequentially and pinpoints the exact `broken_at_seq` if a previous hash or entry hash mismatches.
- **Strict Ticket Input Validation & UTC SLA** — `POST /tickets` trims form fields, rejects blank `category`/`priority`/`description` with HTTP `400`, defaults blank `petitioner_name` to `"Anonymous"`, and computes `created_at` and `sla_due_at` (+24h) from a single timezone-aware `datetime.now(timezone.utc)` value.
- **Role-Guarded State Machine (Core Logic)** — Defines `TRANSITIONS` and `validate_transition()` for `Filed → Assigned → In Review → Resolved` and `Escalated` transitions across `admin`, `official`, and `petitioner` roles.

### Current HTTP Endpoints

| Method | Path | Purpose |
| :--- | :--- | :--- |
| `GET` | `/` | HTML portal landing page linking to `/docs` and `/tickets` |
| `GET` | `/tickets` | Lists all stored tickets |
| `POST` | `/tickets` | Validates inputs, creates a ticket with a 24h SLA, and appends the genesis audit entry |
| `GET` | `/tickets/{ticket_id}/verify` | Recomputes and verifies the ticket's SHA-256 audit chain |

> **Note:** `jinja2` and `bcrypt` are declared in `requirements.txt`, and `TRANSITIONS`/`validate_transition()` live in `main.py`, but dedicated authentication and status-transition HTTP endpoints are not yet wired into the router.

## Architecture

```mermaid
flowchart LR
    C["HTTP Client / Swagger UI"] --> API["FastAPI App (main.py)"]
    API -->|"POST /tickets"| VAL["Strip & Validate<br/>(HTTP 400 on Blank)"]
    VAL --> T["tickets table<br/>(Single UTC + 24h SLA)"]
    VAL --> AL["append_audit_entry()<br/>(SHA-256 Chain)"]
    AL --> DB[("ledger.db<br/>(SQLite WAL · audit_log)")]
    TR["SQLite Triggers<br/>(Block UPDATE / DELETE)"] -.-> DB
    API -->|"GET /tickets/{id}/verify"| V["Chain Verifier<br/>(Recomputes Hashes)"]
    V --> DB
```

### Audit Entry Schema (`audit_log`)

| Column | Type | Role |
| :--- | :--- | :--- |
| `id` | `INTEGER PRIMARY KEY` | Auto-increment row ID |
| `ticket_id` | `INTEGER NOT NULL` | Foreign ticket reference |
| `seq` | `INTEGER NOT NULL` | Monotonic per-ticket sequence (`UNIQUE(ticket_id, seq)`) |
| `actor` | `TEXT NOT NULL` | Submitting actor name |
| `action` | `TEXT NOT NULL` | Event action (e.g., `FILE_TICKET`) |
| `payload` | `TEXT NOT NULL` | Canonical JSON (`sort_keys=True`) |
| `prev_hash` | `TEXT NOT NULL` | Previous entry's SHA-256 (`"0" * 64` for genesis) |
| `entry_hash` | `TEXT NOT NULL` | SHA-256 digest of this entry |

## Tech Stack & Structure

| Category | Technology | Version | Role |
| :--- | :--- | :--- | :--- |
| Language | Python | 3.x | API server, validation, and hashing |
| Web Framework | `fastapi` | `0.110.0` | REST endpoints and `/docs` OpenAPI UI |
| ASGI Server | `uvicorn` | `0.28.0` | Development and production server |
| Storage | `sqlite3` (stdlib) | WAL Mode | `ledger.db` with append-only triggers |
| Cryptography | `hashlib` (stdlib) | SHA-256 | Hash-chain generation and verification |
| Form Parsing | `python-multipart` | `0.0.9` | `POST /tickets` form data |
| Listed / Planned | `jinja2`, `bcrypt`, `pytest`, `httpx` | `3.1.3`, `4.1.2`, `8.0.0`, `0.27.0` | Declared in `requirements.txt` |

```text
vishanti-ledger/
├── assets/
│   ├── hero.svg       # Animated SHA-256 hex-chain hero banner
│   └── divider.svg    # Section divider
├── main.py            # FastAPI app, SQLite schema, triggers, hash chain, and routes
├── requirements.txt   # Pinned Python dependencies
└── README.md          # Project documentation
```

## Getting Started

```bash
git clone https://github.com/hargunsingh-23/vishanti-ledger.git
cd vishanti-ledger

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
uvicorn main:app --reload
```

- Interactive Swagger UI: `http://127.0.0.1:8000/docs`
- Verify a ticket's integrity chain: `curl http://127.0.0.1:8000/tickets/1/verify`

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="Divider" />
</p>

<p align="center">
  Built by <a href="https://github.com/hargunsingh-23">@hargunsingh-23</a> · Pull requests welcome.
</p>