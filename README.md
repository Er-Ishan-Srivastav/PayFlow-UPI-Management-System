<div align="center">

<img src="assets/payflow-banner.png" alt="PayFlow UPI — UPI Transaction Management System" width="100%">

# 💳 PayFlow UPI
### UPI Transaction Management System

> *"Every rupee that moves through this app is fake. Every guarantee that it moves correctly is real."*

**Simulate. Transact. Learn. Build for Real.**

A simulated UPI transaction platform built to demonstrate core DBMS concepts inside a working financial workflow — **ACID transactions, optimistic + row-level locking, relational modelling, triggers, views, stored procedures, authentication, fraud detection, complaints, and transaction analytics.**

<br>

`Python` · `Flask` · `MySQL 8` · `SQLAlchemy` · `PyMySQL` · `Bootstrap 5` · `Jinja2` · `WTForms` · `Chart.js`

<br>

[Overview](#-overview) • [Features](#-key-features) • [Architecture](#-system-architecture) • [Database](#-database-design) • [Transaction Flow](#-transaction-lifecycle) • [Setup](#-getting-started) • [Testing](#-testing)

</div>

---

## 📖 Overview

PayFlow is **simulated end to end** — dummy users, dummy bank accounts, dummy money, no real payment rails, and no real bank integration. That's a deliberate scope decision, not a shortcut: the goal is to prove out **relational database design, transaction handling, security, analytics, and DBMS concepts in a working system**, rather than to build a production fintech product.

### What it does

| | Capability | What it demonstrates |
|---|---|---|
| 🔐 | **User Authentication** | Hashed passwords, rate-limited login, sessions, CSRF protection |
| 🏦 | **Bank Account Management** | Account linking, ownership relationships, UPI mapping |
| 💳 | **UPI Management** | UPI ID creation, validation, and beneficiary workflows |
| 💸 | **Fund Transfers** | ACID debit/credit workflow with concurrency control |
| 🧾 | **Transaction History** | Search, filtering, status tracking, detailed audit history |
| 📊 | **Reports & Analytics** | Daily summaries, bank-wise reports, user-level insights |
| 🛡️ | **Fraud Detection** | High-value, rapid-fire, and repeated-failure rules |
| 💬 | **Complaints** | Raise, track, and manage transaction-related complaints |

### Project Philosophy

> **Not just a CRUD app. A database story in action.**

The project turns lecture-slide DBMS concepts into workflows that can actually be demonstrated: a user logs in, links an account, creates a UPI ID, sends simulated money, triggers transaction processing, generates audit records, and then explores the resulting data through reports and analytics.

---

## 🚀 Key Features

### 🔐 Secure Authentication
- Password hashing
- Rate-limited login attempts
- Session-based authentication
- CSRF-protected forms
- Secure user workflows

### 🏦 Bank & UPI Management
- Link simulated bank accounts
- Mint UPI IDs against bank accounts
- Manage beneficiaries
- Validate UPI relationships and ownership
- Enforce relational constraints

### ⚡ ACID Transaction Engine
- `START TRANSACTION`
- Sender debit + receiver credit
- `COMMIT` on success
- `ROLLBACK` on failure
- Account-row locking via SQLAlchemy `with_for_update()` on backends that support it
- A `version` counter incremented when account balances are updated
- Transaction logging and status tracking

### 🛡️ Fraud Detection
- High-value transaction detection
- Rapid-fire transaction detection
- Repeated-failure detection
- Fraud flags connected to transaction history

### 📊 Analytics & Reporting
- Daily transaction summaries
- Bank-wise balance reports
- User-level transaction summaries
- SQL aggregation, joins, CTEs and window functions
- Dashboard-ready reporting views

### 💬 Complaints
- Raise complaints against transactions
- Track complaint status
- Link complaints to users and transactions
- Support future admin/triage workflows

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    U["👤 User"]

    subgraph P["🖥️ Presentation Layer"]
        UI["Jinja2 + HTML<br/>Bootstrap 5 + JavaScript"]
        DASH["Dashboard"]
        TXUI["Transactions"]
        COMPUI["Complaints"]
        REPORT["Reports"]
    end

    subgraph A["⚙️ Application Layer — Flask"]
        AUTH["Flask-Login<br/>Authentication"]
        FORMS["Flask-WTF / WTForms<br/>Forms + CSRF"]
        CORE["Business Logic"]
        FRAUD["Fraud Rule Engine"]
        TX["Transaction Engine"]
        COMP["Complaint Workflow"]
    end

    subgraph DA["🔌 Data Access Layer"]
        ORM["SQLAlchemy ORM"]
        RAW["PyMySQL / Raw SQL"]
    end

    subgraph DB["🗄️ Database Layer — SQLite default / MySQL optional"]
        TABLES["Tables + Constraints"]
        IDX["Indexes"]
        VIEWS["Views"]
        TRIG["Triggers"]
        SP["Stored Procedures"]
    end

    U --> UI
    UI --> DASH
    UI --> TXUI
    UI --> COMPUI
    UI --> REPORT

    UI --> AUTH
    UI --> FORMS
    UI --> CORE

    CORE --> TX
    CORE --> FRAUD
    CORE --> COMP

    TX --> ORM
    AUTH --> ORM
    CORE --> RAW

    ORM --> TABLES
    RAW --> SP
    RAW --> VIEWS

    TABLES --> IDX
    TABLES --> TRIG
    TABLES --> SP
```

### Architectural Principle

**Presentation → Application → Data Access → Database**

Each layer has a clear responsibility. The dashboard does not directly manipulate database tables, while database-side objects such as **views, triggers, constraints, and stored procedures** keep important DBMS logic close to the data.

This separation also makes parallel team development easier by giving each contributor a defined ownership boundary.

---

## 🔁 Transaction Lifecycle

The live Flask route calls `perform_transfer()` in `app/utils/transaction_helpers.py`. That Python service performs the validations, fraud checks, account locking, balance updates and transaction/audit writes through SQLAlchemy.

```mermaid
sequenceDiagram
    autonumber
    participant U as Sender
    participant F as Flask App
    participant E as Python Transfer Service
    participant DB as SQLAlchemy Database
    participant FR as Fraud Engine

    U->>F: Enter receiver UPI + amount
    F->>E: perform_transfer(...)
    E->>DB: Resolve UPI IDs and account rows
    E->>DB: Validate account status and PIN
    E->>FR: Evaluate transfer rules
    FR-->>E: Allow / flag / block
    E->>DB: Lock account rows (where supported)
    E->>DB: Debit, credit and insert transaction

    alt All operations succeed
        E->>DB: Commit SQLAlchemy session
        DB-->>E: SUCCESS
        E-->>F: Payment successful
        F-->>U: Show confirmation
    else An operation fails
        E->>DB: Roll back the transfer
        DB-->>E: ERROR
        E-->>F: Failure result and reference
        F-->>U: Show failure message
    end
```

> **MySQL companion script:** `database/stored_procedures.sql` also contains `sp_transfer_money()`, a database-side implementation of the transfer rules. The current Flask route does not call that stored procedure; it uses the Python/SQLAlchemy implementation described above.

### ACID Guarantee

The intended invariant is:

> **A transfer either commits its debit, credit and transaction record together, or the balance changes are rolled back.**

The transfer service uses one SQLAlchemy session transaction for the balance updates and successful transaction record. On an exception it rolls back the transfer and attempts to persist a failed transaction record separately.

## 🗄️ Database Design

```mermaid
erDiagram
    USERS ||--o{ BANK_ACCOUNTS : owns
    USERS ||--o{ UPI_IDS : owns
    USERS ||--o{ BENEFICIARIES : creates
    USERS ||--o{ COMPLAINTS : raises

    BANK_ACCOUNTS ||--o{ UPI_IDS : linked_to

    UPI_IDS ||--o{ TRANSACTIONS : sends
    UPI_IDS ||--o{ TRANSACTIONS : receives

    TRANSACTIONS ||--o{ TRANSACTION_LOGS : generates
    TRANSACTIONS ||--o{ FRAUD_FLAGS : triggers
    TRANSACTIONS ||--o{ COMPLAINTS : concerns
```

### DBMS Concepts → Implementation

| Concept | Implementation |
|---|---|
| **Normalization / 3NF** | `users`, `bank_accounts`, `upi_ids`, `beneficiaries`, `transactions`, `transaction_logs` and supporting entities |
| **ACID Transactions** | `sp_transfer_money` wrapped in transaction control with `COMMIT` / `ROLLBACK` |
| **Stored Procedures** | `sp_transfer_money`, `sp_register_user`, `sp_link_bank`, `sp_dashboard_summary` |
| **Triggers** | Transaction audit, transaction status changes, balance validation, beneficiary events |
| **Views** | `vw_user_profile`, `vw_transaction_history`, `vw_daily_summary`, `vw_bank_balance_report` |
| **Indexes** | UPI address, phone, email, sender/receiver UPI, timestamp, status, account number |
| **Constraints** | Foreign keys, unique constraints, `CHECK (balance >= 0)`, `CHECK (amount > 0)` |
| **Joins** | Sender/receiver relationships through UPI IDs, accounts and users |
| **Aggregation** | `SUM`, `COUNT`, `AVG`, `GROUP BY` for reporting |
| **Concurrency Control** | Ordered account-row locking via `with_for_update()` where supported; incrementing `version` counter |
| **Fraud Detection** | Rules such as `high_value`, `rapid_fire`, `repeated_failures` writing to `fraud_flags` |
| **Auditability** | Transaction and status changes captured through database logging/triggers |

---

## 🧩 Database Objects

```text
upi_db
│
├── Tables
│   ├── users
│   ├── bank_accounts
│   ├── upi_ids
│   ├── beneficiaries
│   ├── transactions
│   ├── transaction_logs
│   ├── fraud_flags
│   └── complaints
│
├── Views
│   ├── vw_user_profile
│   ├── vw_transaction_history
│   ├── vw_daily_summary
│   └── vw_bank_balance_report
│
├── Triggers
│   ├── transaction insert audit
│   ├── transaction update audit
│   ├── balance validation
│   └── beneficiary audit
│
├── Stored Procedures
│   ├── sp_transfer_money
│   ├── sp_register_user
│   ├── sp_link_bank
│   └── sp_dashboard_summary
│
└── Indexes + Constraints
```

---

## 📊 By the Numbers

<div align="center">

| 👥 Demo Customers | 🛡️ Admin | 🏦 Bank Accounts | 💳 UPI IDs | 🤝 Beneficiaries | 🔁 Transactions |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **5** | **1** | **6** | **6** | **6** | **65** |

</div>

These are the current counts produced by `app/seed.py`: five demo customers, one admin user, six linked bank accounts, six UPI IDs, six beneficiary records and 65 simulated transaction rows. The transaction dates are generated relative to the time the seed runs.

An additional generated MySQL fixture, `database/seed_data_large.sql`, is documented in its header as containing 1,000 users and 10,000 transactions. That larger fixture is separate from the smaller runtime demo seed above; it is not loaded by `run.py`.

All identities, account details, balances and transfers in these fixtures are fictional demonstration data. They do not connect to banks or real UPI payment rails.

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Backend** | Flask 3 + Blueprints | Modular application layer |
| **ORM** | Flask-SQLAlchemy 3 + SQLAlchemy 2 | ORM models and database sessions |
| **Application database** | SQLite by default; MySQL can be selected with `DATABASE_URL` | Runtime persistence |
| **MySQL learning assets** | MySQL 8 SQL scripts in `database/` | Separate examples of schema objects, views, triggers and stored procedures |
| **Auth** | Flask-Login + Werkzeug hashing | Session management and password security |
| **Forms** | Flask-WTF + WTForms | CSRF-protected forms |
| **Rate Limiting** | Flask-Limiter | Brute-force protection |
| **Frontend** | Jinja2 + Bootstrap 5 + Chart.js | Responsive UI and analytics dashboards |
| **Testing** | pytest | Unit and integration tests |
| **Deployment** | Gunicorn + python-dotenv | Production-style application entrypoint |

> The Flask application uses SQLAlchemy models at runtime. The files under `database/` are companion MySQL scripts; `run.py` does not execute them automatically. The MySQL scripts target the `upi_db` database.

The project intentionally demonstrates both **application-layer ORM interaction** and **database-layer SQL objects**. The runtime path and the standalone SQL learning assets are documented separately so the implementation is not mistaken for a live bank integration or an automatic stored-procedure deployment.

## 📁 Repository Structure

```text
📦 upi-management-system
┣ 📂 app/
┃ ┣ 📜 __init__.py
┃ ┣ 📜 config.py
┃ ┣ 📂 models/
┃ ┃ ┣ 📜 user.py
┃ ┃ ┣ 📜 bank_account.py
┃ ┃ ┣ 📜 upi.py
┃ ┃ ┣ 📜 transaction.py
┃ ┃ ┗ 📜 beneficiary.py
┃ ┣ 📂 routes/
┃ ┃ ┣ 📜 auth.py
┃ ┃ ┣ 📜 dashboard.py
┃ ┃ ┣ 📜 account.py
┃ ┃ ┣ 📜 complaints.py
┃ ┃ ┗ 📜 transaction.py
┃ ┣ 📂 forms/
┃ ┣ 📂 templates/
┃ ┣ 📂 static/
┃ ┣ 📂 fraud/
┃ ┗ 📂 utils/
┣ 📂 database/
┃ ┣ 📜 schema.sql
┃ ┣ 📜 indexes.sql
┃ ┣ 📜 views.sql
┃ ┣ 📜 triggers.sql
┃ ┣ 📜 stored_procedures.sql
┃ ┗ 📜 seed_data.sql
┣ 📂 migrations/
┣ 📂 tests/
┣ 📂 assets/
┃ ┗ 🖼️ payflow-banner.png
┣ 📜 .env.example
┣ 📜 requirements.txt
┣ 📜 run.py
┗ 📜 README.md
```

---

## 📸 Screenshots / UI

> Add the strongest application screenshots here before final submission.

Recommended showcase sequence:

| # | Screenshot | What it demonstrates |
|---:|---|---|
| 01 | **Dashboard** | Balances, activity, charts and analytics |
| 02 | **Send Money** | Receiver validation + transfer workflow |
| 03 | **Transaction History** | Filtering, status and detailed logs |
| 04 | **Bank / UPI Management** | Linked accounts, UPI IDs and beneficiaries |
| 05 | **Reports** | Database-backed analytics |
| 06 | **Fraud / Complaints** | Exception and monitoring workflows |

---

## ⚙️ Getting Started

### Prerequisites

```bash
Python >= 3.10
Git
```

MySQL 8 is optional for exploring the companion SQL scripts. The Flask app uses SQLite by default.

### 1. Clone & Set Up the Environment

```bash
git clone https://github.com/Er-Ishan-Srivastav/PayFlow-UPI-Management-System.git
cd PayFlow-UPI-Management-System

python -m venv venv
```

**Windows**

```bash
venv\Scripts\activate
```

**macOS / Linux**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 2. Configure the Application

```bash
cp .env.example .env
```

Set `SECRET_KEY` to a long, random value before exposing the app outside your local machine.

- **SQLite quick start:** leave `DATABASE_URL` unset. The app defaults to a SQLite database at `/tmp/payflow-upi.db`; set `SQLITE_PATH` to choose another file path.
- **MySQL runtime:** set `DATABASE_URL` to a MySQL SQLAlchemy URL and provision a schema that matches the current SQLAlchemy models. The repository's companion SQL scripts target `upi_db`; they are not run automatically by Flask.

### 3. Run the Application

```bash
python run.py
```

At startup, `create_app()` creates any missing ORM tables and `run.py` seeds the demo data if the database is empty. The seed credentials are documented in the `app/seed.py` module; they are for local demonstration only and must be changed before any shared deployment.

Then open:

```text
http://127.0.0.1:8080
```

### 4. Explore the Companion MySQL Scripts (Optional)

The SQL files in `database/` are separate MySQL learning assets. They are not executed by `run.py` and are not required for the SQLite quick start. The schema script creates `upi_db`; the remaining scripts add indexes, views, triggers and stored procedures.

Run them in this order in a MySQL 8 environment:

```bash
mysql -u root -p < database/schema.sql
mysql -u root -p upi_db < database/indexes.sql
mysql -u root -p upi_db < database/views.sql
mysql -u root -p upi_db < database/triggers.sql
mysql -u root -p upi_db < database/stored_procedures.sql
```

Review the SQL scripts against the current SQLAlchemy models before using them as the live application's MySQL schema.

For static MySQL data, choose **one** fixture after the schema objects are created:

```bash
# Smaller hand-authored fixture
mysql -u root -p upi_db < database/seed_data.sql

# OR the generated large fixture (1,000 users / 10,000 transactions)
mysql -u root -p upi_db < database/seed_data_large.sql
```

The small SQL fixture explicitly contains placeholder password/PIN hashes; use `app/seed.py` when you need the Flask demo login credentials and real Werkzeug hashes. Do not run both fixtures as sequential seed steps.

## 🧪 Testing

Run the complete suite:

```bash
pytest tests/ -v
```

The testing strategy covers:

- Authentication success/failure
- Bank account workflows
- UPI creation and validation
- Successful transfers
- Failed transfers
- Insufficient-balance handling
- Transaction rollback
- Transaction logs
- Fraud rules
- Complaint workflows
- History filters and pagination
- Database-side objects
- Concurrency scenarios

---

## 👥 Team & Ownership

<div align="center">

`CDAC Kharghar` · `PGCP - BDA Minor Project` · `2026` · `Team of 7`

</div>

| Role | Member | Ownership | Focus |
|---|---|---|---|
| **#1 Database Lead** | Harsh Jadhav | `models/`, `schema.sql`, seed data, migrations, ERD | Schema, indexes, views |
| **#2 Auth & Core Backend** | Komal Londhe | App factory, config, auth blueprint, security | Login, rate-limiting, CSRF |
| **#3 Transaction Engine** | Hansal | Transaction routes + services | ACID, locking, send-money correctness |
| **#4 CRUD & Complaints** | Krunal Sahare | Account routes, UPI linking, complaints | Bank/UPI CRUD, complaint workflow |
| **#5 SQL Analytics** | Khushi Joshi | Analytics queries, views, reporting | Dashboard data feeds |
| **#6 Dashboard & Frontend** | Harshavardhan Dhole | Templates, static assets, Chart.js | UI + visualizations |
| **#7 Integration & QA** | Ishan Srivastav | Git workflow, fraud engine, tests, README | Integration, QA, end-to-end demo |

---

## 🔭 Where This Could Go Next

- [ ] Admin view over `fraud_flags` and `complaints` for triage
- [ ] QR-code UPI address sharing — cosmetic only, no real payment rail
- [ ] OTP-style second factor on login
- [ ] Dockerized one-command local setup
- [ ] CI pipeline for automated testing
- [ ] Performance benchmarking under concurrent transfers

---

## 📄 Citation

```bibtex
@project{payflow2026,
  title   = {PayFlow: A Simulated UPI Transaction System Demonstrating Core DBMS Concepts},
  author  = {Harsh Jadhav, Komal Londhe, Hansal, Krunal Sahare, Khushi Joshi, Harshavardhan Dhole, Ishan Srivastav},
  school  = {CDAC Kharghar, Navi Mumbai},
  year    = {2026},
  note    = {PGCP - BDA Minor Project}
}
```

---

<div align="center">

### 💳 PayFlow UPI

**Simulate. Transact. Learn. Build for Real.**

`UPI` · `Flask` · `MySQL` · `ACID Transactions` · `SQLAlchemy` · `Stored Procedures` · `Triggers` · `Views` · `Optimistic Concurrency` · `Fraud Detection` · `3NF`

<br>

*Built for learning. Designed like a real system.*

</div>
