# FiscalAI — Automated Invoice & Expense Compliance Auditor

![Python](https://img.shields.io/badge/Backend-FastAPI_%2B_SQLite-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Frontend-Next.js_14_%2B_TypeScript-0F172A?style=flat-square&logo=nextdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose_Ready-2496ED?style=flat-square&logo=docker&logoColor=white)
![LLM](https://img.shields.io/badge/Extraction-Offline_%7C_Gemini_%7C_Claude_%7C_GPT-818CF8?style=flat-square)
![i18n](https://img.shields.io/badge/UI-AZ_%7C_EN_%7C_RU-10B981?style=flat-square)

**FiscalAI** is a full-stack internal expense compliance platform. Employees upload invoices or receipts (PDFs, images, or pasted text); FiscalAI validates each submission against corporate policy rules in seconds, cites **exact broken rule IDs and arithmetic traces**, blocks duplicates, routes exceptions to the audit desk, and gives auditors full review, reporting, and CSV export tools.

> **Core Design Principle — "The AI Reads, the Code Decides":**
> An LLM (or built-in offline parser) extracts structured fields from messy receipts, emails, and multilingual documents (AZ/EN/RU). A **deterministic Python rules engine** (`backend/rules_engine.py`, driven by `backend/policy.json`) computes every currency conversion, boundary check, and compliance verdict—while `backend/approval_guard.py` verifies every claimed approval directly against document text to neutralize prompt injection.

---

## Table of Contents

- [Architecture & Decision Pipeline](#architecture--decision-pipeline)
- [Quick Start (No API Key Required)](#quick-start-no-api-key-required)
- [Policy Rules (`policy.json` v2.5)](#policy-rules-policyjson-v25)
- [Roles & Pages](#roles--pages)
- [Key Capabilities](#key-capabilities)
- [Configuration (`backend/.env`)](#configuration-backendenv)
- [REST API Reference](#rest-api-reference)
- [Testing & Quality Results](#testing--quality-results)
- [Project Structure](#project-structure)
- [Known Limitations](#known-limitations)

---

## Architecture & Decision Pipeline

```mermaid
flowchart LR
    EMP(["Employee"]) -->|"Upload PDF / Image"| DUP["3-Layer Duplicate Gate<br/>File Hash · Vendor+No · Key"]
    DUP -->|"Duplicate"| REJ["409 Rejected<br/>Logged to Overview"]
    DUP -->|"Unique"| EXT["Extraction<br/>Offline Parser or Gemini/Claude/GPT"]
    EXT --> GUARD["Approval Guard<br/>Verify Claims & Flag Prompt Injection"]
    GUARD --> ENG["Deterministic Rules Engine<br/>policy.json · USD/EUR → AZN"]
    ENG --> DB[("SQLite Audit Log<br/>+ Stored File")]
    ENG --> REC["Stamped Receipt<br/>Approved / Flagged / Needs Review"]
    ENG -->|"Flagged / Review / Warning"| DESK["Audit Desk /audit<br/>+ Optional Webhook"]
    DESK -->|"Clear / Reject / Reopen"| MAIL["Background Email<br/>Brevo or SMTP"]
```

---

## Quick Start (No API Key Required)

Every feature works out of the box using the built-in offline text-PDF reader and 7 bundled sample PDFs (`backend/sample_pdfs/`). Add a Gemini, Anthropic, or OpenAI API key in `backend/.env` to parse scanned receipts, photos, and unstructured text.

### Option 1: Local Development (Python 3.11+ & Node.js 18+)

```bash
git clone https://github.com/ShahriyarHuseynli11/invoice-compliance-auditor.git
cd invoice-compliance-auditor

# Terminal 1 — FastAPI backend (:8000)
cd backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env              # Windows: copy .env.example .env
uvicorn main:app --port 8000

# Terminal 2 — Next.js frontend (:3000)
cd ../frontend
npm install
npm run dev
```

### Option 2: Docker Compose

```bash
docker compose up --build
```

- **Web App:** `http://localhost:3000/login` (frontend proxies `/api/*` to the backend)
- **API Docs (Swagger):** `http://localhost:8000/docs`
- **Persistence:** SQLite database and uploaded files live in `backend/data/` locally or the `ledger-data` Docker volume.

### Default Admin Account (Local Dev)

| Field | Default Value |
| :--- | :--- |
| **Email** | `admin@fiscalai.local` |
| **Password** | `FiscalAI-Admin-2026` |

> **Security Warning:** The default admin password is public. Before exposing FiscalAI on any network, set your own `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `backend/.env` (which disables the built-in default on next restart) or set `DEFAULT_ADMIN=off` for a one-time setup screen.

---

## Policy Rules (`policy.json` v2.5)

All limits, approval tiers, approved vendors, category aliases (AZ/EN/RU), and fixed FX rates (`1 USD = 1.7 AZN`, `1 EUR = 2.0 AZN`) live in [`backend/policy.json`](backend/policy.json) (fictional company: *Nordvik Holdings*):

| Rule ID | Policy Requirement |
| :--- | :--- |
| **EXP-1.1** | **Meals & Entertainment:** Maximum **150 AZN** per person per day |
| **EXP-1.2** | **Hotel Accommodation:** Maximum **300 AZN** per night unless Director/Finance Director pre-approved |
| **EXP-2.1** | **Software & Subscriptions:** Purchases over **1,000 AZN** require prior written **IT** approval |
| **EXP-3.1** | **Approved Vendors:** Must be on the Approved Vendor List unless Finance Director sign-off is documented |
| **EXP-4.1** | **Approval Tiers:** **500–2,000 AZN** requires **Manager** approval; **> 2,000 AZN** requires **Finance Director** approval |

Currencies outside `AZN`, `USD`, and `EUR`—as well as zero/negative amounts, missing required fields, or uncovered categories below 500 AZN—automatically route to **`needs_review`**.

---

## Roles & Pages

### Roles & Separation of Duties

| Role | Registration | Capabilities |
| :--- | :--- | :--- |
| **Employee** | Self-register on `/login` | Submit invoices, inspect personal spending reports and verdicts, run quick policy checks, query the assistant about their own invoices |
| **Auditor** | Register on `/login` (instant when `AUDITOR_SIGNUP=open`, or admin-gated when `AUDITOR_SIGNUP=approval`) | All Employee capabilities + Audit Desk (search/filter, clear/reject with comments, internal notes, reopen with reason), Employees reports, company Overview, and formula-safe CSV export |
| **Admin** | Single seeded/env account | All Auditor capabilities + Accounts management (role changes, password resets, deactivation, pending auditor approvals) |

**Built-in safeguards:** Users cannot approve or reject their own submissions, and finalized decisions cannot be silently overwritten (reopening requires an explicit reason and is recorded in the append-only audit trail).

### Web Pages

| Route | Access | Purpose |
| :--- | :--- | :--- |
| `/login` | Public | Sign in or register (`Employee` / `Audit team` tabs) |
| `/submit` | Authenticated | Upload PDF/image (or try 7 built-in sample PDFs) and receive an instant stamped verdict |
| `/my` | Authenticated | Personal monthly spending charts, top vendors, submission history, and original files |
| `/check` | Authenticated | Dry-run pasted invoice text against `policy.json` without creating an audit submission |
| `/audit` | Auditor / Admin | Live-polling alert queue (5 s), search & filters, PDF preview, rule calculations, notes, and decisions |
| `/employees` | Auditor / Admin | Per-employee spending breakdown and submission history |
| `/overview` | Auditor / Admin | Organization-wide AZN totals, duplicate blocks, most-broken rules, avg decision time, CSV export |
| `/users` | Admin | Account management, deactivation, and pending auditor approval queue |
| `/account` | Authenticated | Profile details and self-service password change |

---

## Key Capabilities

- **Prompt-Injection & Approval Defense:** Extraction prompts treat uploaded documents as untrusted input; `approval_guard.py` verifies every approval claim against actual document text and routes suspicious/AI-directed instructions to human review.
- **3-Layer Duplicate Prevention:** Blocks duplicate uploads (`409 Conflict`) by (1) exact file SHA-256 hash *before calling any LLM*, (2) same vendor + invoice number, or (3) same vendor + amount + currency + date. Rejected invoices can be corrected and resubmitted.
- **Deterministic Multi-Language Assistant:** Corner chat panel available in **Azerbaijani, English, and Russian** for policy lookups, *"what-if"* expense checks (`"hotel 900 AZN 2 nights"`), budget conversions, and personal/audit queries—computed directly by the rules engine with no API key required (read-only, 20 msg/min rate limit).
- **Notifications & Webhooks:** Optional employee decision emails via **Brevo HTTPS API** or **SMTP**, plus incoming webhook alerts for **Slack, Microsoft Teams, or Discord**.
- **Security Controls:** `scrypt` password hashing, `HttpOnly` session cookies (stored hashed), login brute-force lockout, file-type verification from magic bytes, split-purchase warnings, and formula-injection-safe CSV exports.

---

## Configuration (`backend/.env`)

All settings are optional (see [`backend/.env.example`](backend/.env.example); never commit `.env`):

| Variable | Purpose |
| :--- | :--- |
| `LLM_PROVIDER` | `offline` (default), `gemini`, `anthropic`, or `openai` |
| `GEMINI_API_KEY` / `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` | Provider API key (plus optional `*_MODEL` / `GEMINI_FALLBACK_MODEL`) |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ADMIN_NAME` | Custom admin account (replaces built-in default on startup) |
| `DEFAULT_ADMIN` | Set to `off` to disable built-in admin and show a one-time setup form |
| `AUDITOR_EMAIL`, `AUDITOR_PASSWORD`, `AUDITOR_NAME` | Optional pre-provisioned auditor account |
| `AUDITOR_SIGNUP` | `open` (default) or `approval` (requires admin confirmation) |
| `COOKIE_SECURE` | Set to `1` when serving behind HTTPS |
| `BREVO_API_KEY`, `MAIL_FROM` | Send decision emails via Brevo HTTPS API (recommended on hosts blocking SMTP ports) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` | Alternative SMTP email delivery (e.g. Gmail app password on port `587`) |
| `ALERT_WEBHOOK_URL`, `APP_PUBLIC_URL` | Slack/Teams/Discord alert webhook and public link base URL |
| `PRICE_IN_PER_MTOK`, `PRICE_OUT_PER_MTOK` | Optional token pricing (USD / 1M tokens) for per-invoice cost tracking |

---

## REST API Reference

All routes are served under `/api` (interactive docs at `http://localhost:8000/docs`).

| Endpoint | Access | Description |
| :--- | :--- | :--- |
| `GET /health`, `/policy`, `/samples`, `/sample-pdfs[/{name}]` | Public | Service status, active policy JSON, and sample invoices |
| `GET /auth/state`, `POST /auth/login`, `/register`, `/setup`, `/logout` | Public | Session authentication and registration |
| `POST /auth/password` | Authenticated | Change own password |
| `POST /submissions` | Authenticated | Upload invoice (`file`, `note`, `currency`); returns `409` on duplicate |
| `GET /my/submissions`, `GET /my/report?months=` | Authenticated | Own submissions and monthly spending report |
| `POST /analyze`, `POST /analyze-file` | Authenticated | Stateless quick policy check |
| `POST /chat` | Authenticated | Policy & invoice assistant (`{message, lang}`) |
| `GET /submissions`, `GET /submissions/{id}`, `/file` | Auditor | Filtered/paged queue (`X-Total-Count`), detail trace, and stored file |
| `POST /submissions/{id}/decision`, `/reopen`, `/notes` | Auditor | Clear/reject with comment, reopen with reason, add internal note |
| `GET /alerts/summary`, `/overview`, `/export.csv`, `/audit-log` | Auditor | Dashboard metrics, full CSV export, raw audit log |
| `GET /employees`, `GET /employees/{id}?months=` | Auditor | Employee spending directory and individual reports |
| `GET/POST /users`, `PATCH /users/{id}`, `GET /users/pending` | Admin | User administration and auditor approval queue |

---

## Testing & Quality Results

```bash
# Backend automated unit & integration tests
cd backend
pip install -r requirements-dev.txt
python -m pytest -q tests

# Deterministic policy quality benchmark (36 offline cases, strict status + exact rule IDs)
python run_quality_tests.py --provider offline

# Live LLM benchmark (6 free-text / multilingual / prompt-injection cases; requires API key)
python run_quality_tests.py --only-llm --suffix _live

# Frontend type check & production build
cd ../frontend
npx tsc --noEmit && npm run build
```

- **Strict Quality Scoring:** A case passes only when both the compliance verdict *and* the exact set of violated rule IDs match.
- **Benchmark Summary:** `36/36` strict pass on deterministic offline cases (vs. `14/36` for a naive threshold baseline) and `6/6` strict pass on live free-text multilingual & prompt-injection cases (`~5.5 s` median latency). See [`QUALITY_TESTING.md`](QUALITY_TESTING.md), [`QUALITY_TEST_REPORT_OFFLINE.md`](QUALITY_TEST_REPORT_OFFLINE.md), and [`QUALITY_TEST_REPORT_LIVE.md`](QUALITY_TEST_REPORT_LIVE.md) for detailed results.

---

## Project Structure

```text
invoice-compliance-auditor/
├── docker-compose.yml              # Full-stack Docker Compose setup (ports 3000 & 8000)
├── QUALITY_TESTING.md              # Methodology, test coverage, and benchmark reports
├── backend/
│   ├── main.py                     # FastAPI routes and role guards
│   ├── auth.py                     # Accounts, scrypt hashing, sessions, lockout
│   ├── submissions.py              # Uploads, 3-layer dedup, decisions, reports, CSV export
│   ├── service.py                  # Extraction → Approval Guard → Rules Engine → Audit Log
│   ├── rules_engine.py             # Deterministic compliance engine
│   ├── approval_guard.py           # Document text verification & prompt-injection guard
│   ├── llm_providers.py            # Gemini, Anthropic, and OpenAI extractors
│   ├── offline_extractor.py        # Zero-key structured PDF/text parser
│   ├── assistant.py                # Deterministic multilingual chat assistant
│   ├── mailer.py                   # Brevo HTTPS API & SMTP background emailer
│   ├── policy.json                 # Configurable rules, tiers, vendors, and FX rates
│   ├── tests/                      # Automated pytest suite
│   └── sample_pdfs/                # 7 ready-to-upload demo PDFs
└── frontend/
    ├── app/                        # Next.js 14 pages (login, submit, my, audit, employees, overview, users, account, check)
    ├── components/                 # Nav, ChatWidget, ResultView, Report, Pager, Stamp
    └── lib/                        # API client, auth context, AZ/EN/RU dictionary
```

---

## Known Limitations

- **Self-Contained Auth:** Local email/password authentication without SSO, email verification, or password-reset emails; deploy behind a corporate network or SSO proxy and set `AUDITOR_SIGNUP=approval` when exposed beyond the audit team.
- **Fixed FX & Single Policy File:** Exchange rates are static policy values (`policy.json`) rather than live market rates; rule parameters are configurable in JSON, while new rule types require code changes.
- **Scanned Inputs:** Offline mode reads text-layer PDFs only; scanned images require a vision-capable model (Gemini or Claude; the OpenAI extractor does not parse scanned PDFs directly). Approvals extracted from images cannot be text-verified and are marked *unverified*.
- **Polling & Localization Scope:** The audit desk polls every 5 seconds (not WebSockets); UI labels are localized in AZ/EN/RU, while generated rule explanation strings and backend error messages remain in English.
- **Synthetic Data:** All sample invoices and the *Nordvik Holdings* policy are synthetic—no real company or personal data is stored in this repository.
