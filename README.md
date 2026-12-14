# Tunihara-MedGuard — Predictive CNAM Chronic-Care Medication Guard

[![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django 6.0](https://img.shields.io/badge/Django-6.0-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![GraphQL](https://img.shields.io/badge/Strawberry-GraphQL-E10098?logo=graphql&logoColor=white)](https://strawberry.rocks/)
[![gRPC](https://img.shields.io/badge/gRPC-proto3-244C5A?logo=google&logoColor=white)](https://grpc.io/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Cyclic_Agent-1C3C3C)](https://langchain-ai.github.io/langgraph/)
[![FastMCP](https://img.shields.io/badge/MCP-FastMCP_1.30-6E56CF)](https://modelcontextprotocol.io/)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.20_%7C_Foundry-363636?logo=solidity&logoColor=white)](https://book.getfoundry.sh/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Command_Center-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Tests](https://img.shields.io/badge/Tests-173_Passing-2EA043)](#testing--validation)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Tunihara-MedGuard** is a multi-protocol, AI-agentic, and blockchain-anchored healthcare logistics platform engineered to prevent chronic-care medication stockouts across Tunisian **CNAM** (*Caisse Nationale d'Assurance Maladie*) polyclinics, regional hospitals, and basic health centers.

It combines **HMAC-authenticated gRPC dispensation telemetry**, **hybrid statistical + unsupervised ML surge and stockout detection**, a **stateful cyclic LangGraph + FastMCP agent** that plans quota-compliant inter-clinic stock transfers, **privacy-preserving salted SHA-256 commitments anchored on a Solidity smart contract**, a **real-time SSE + GraphQL Streamlit geospatial cockpit**, and **self-hosted n8n boundary workflows**.

---

## Table of Contents

- [Problem Statement & Objectives](#problem-statement--objectives)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Core Components & Data Flow](#core-components--data-flow)
- [ML Anomaly Detection Benchmark](#ml-anomaly-detection-benchmark)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API & Protocol Endpoints](#api--protocol-endpoints)
- [Testing & Validation](#testing--validation)
- [Security & Privacy Model](#security--privacy-model)
- [Contributors & Academic Context](#contributors--academic-context)
- [License](#license)

---

## Problem Statement & Objectives

Patients living with chronic conditions in Tunisia (diabetes, hypertension, cardiovascular disease, oncology, and chronic respiratory illness) rely on uninterrupted access to CNAM-subsidized medications across 24 governorates. In practice, regional healthcare networks face four recurring operational challenges:

1. **Delayed stockout visibility:** Regional hospitals and interior clinics often discover imminent shortages only after shelves are depleted, while neighboring facilities hold transferable surplus.
2. **Distinguishing true epidemiological surges from abuse:** Seasonal demand spikes (e.g., winter respiratory surges or Ramadan schedule shifts) look superficially similar to localized hoarding or cross-clinic duplicate prescriptions unless analyzed across clinics and rolling baselines.
3. **Quota & safety compliance in emergency transfers:** Inter-clinic reallocations must respect daily CNAM quota limits and preserve a safety buffer at donor clinics without relying on hallucination-prone free-form LLM arithmetic.
4. **Medical data confidentiality during audit:** National auditors require tamper-evident proof that emergency transfers complied with CNAM quotas, yet patient identities, diagnoses, and sensitive clinical details must never be exposed on-chain or over external notification webhooks.

**Tunihara-MedGuard** solves this end-to-end by streaming real-time clinic dispensations into an automated detection, quota-verified rebalancing, cryptographic commitment, and real-time operational monitoring pipeline.

---

## Key Features

- **Multi-Protocol Django 6 Core (`REST` + `GraphQL` + `gRPC` + `SSE`):**
  - Custom `StakeholderUser` RBAC with 4 roles (`CLINIC_PHARMACIST`, `REGIONAL_AUDITOR`, `NATIONAL_ADMIN`, `AGENT_SERVICE`) embedded directly in SimpleJWT claims (`role`, `governorate`, `clinic_code`, `wallet_address`).
  - **DRF REST API (`/api/v1/`)** with row-locked atomic dispensations, role-scoped querysets, transfer approvals, and Tunisian Darja/French pharmacist shortage intake (`/api/v1/darja-intent/`).
  - **Zero-N+1 Strawberry GraphQL (`/graphql/`)** powered by `DjangoOptimizerExtension`, resolving deep clinic → stock → anomaly → agent execution → transfer/receipt hierarchies in a constant SQL query count while hiding patient records.
  - **Real-Time Server-Sent Events (`/events/`)** over Daphne ASGI + Channels Redis, pushing post-commit event notifications with 15-second heartbeats.
- **High-Throughput gRPC Telemetry & Realistic Tunisian Simulator:**
  - Contract-first `proto3` `MedGuardService` (`StreamDispensation` client-streaming & `EvaluateClinicShortage` unary RPC) protected by constant-time `HMAC-SHA256` packet verification.
  - Reproducible 120-day multi-governorate simulator modeling diurnal clinic hours, Friday/Sunday schedules, winter flu surges, Ramadan shifts, and labeled ground-truth anomalies.
- **Hybrid ML Anomaly Detection & Forecasting (`F1 = 0.85`):**
  - Combines weekday-deseasonalized 14-day rolling Z-scores (with Poisson variance floor and robust outlier exclusion), `< 5-day` stock runway checks, rapid duplicate-dispensation detection, governorate-wide epidemic correlation, and a 7-feature `IsolationForest` second opinion.
- **Cyclic `LangGraph` Agent + `CNAMQuotaMCP` Server:**
  - Dedicated **FastMCP** server (`http://mcp:8001/mcp`, Streamable HTTP) exposing 3 resources, 3 deterministic allocation/quota tools, and 1 triage prompt backed directly by PostgreSQL.
  - 9-node **LangGraph** state machine persisted via `AsyncPostgresSaver`, featuring a cyclic **`policy_gate -> replan -> policy_gate`** self-correction loop that automatically caps proposed transfers at CNAM maximum quotas, plus resilient LLM fallback (`Groq` → `Ollama` → deterministic offline mode).
- **Privacy-Preserving Solidity Settlement (`MedGuardTransferLedger.sol`):**
  - Anchors 256-bit CSPRNG salted SHA-256 commitments on local **Foundry Anvil** via signed `Web3.py` transactions, enforcing `quantity <= maxQuota` and anti-replay guarantees on-chain with **zero cleartext medical or patient data**.
- **Geospatial Command Center & `n8n` Boundary Automation:**
  - 4-panel **Streamlit + Plotly** cockpit (`:8501`) with live SSE auto-refresh, governorate risk map, clinic runway charts, AI agent trace inspector, and direct EVM transaction receipt verifier.
  - Self-hosted **n8n** workflows (`:5678`) handling scheduled daily CNAM critical-stock audits and sanitized outbound critical/on-chain alerts (with gated Telegram bot delivery).

---

## System Architecture

```mermaid
flowchart TB
    subgraph L6["Layer 6 — Geospatial Command Center & Boundary Automation"]
        DASH["Streamlit + Plotly Cockpit (:8501)<br/>Map · Runways · Agent Trace · Chain Verifier"]
        N8N["Self-Hosted n8n (:5678)<br/>Inbound 06:00 Audit Cron · Outbound Alerts"]
    end

    subgraph L1["Layer 1 — Multi-Protocol Django 6 Core & RBAC Gateway (:8000)"]
        REST["DRF REST API (/api/v1/) & JWT (/api/auth/)"]
        GQL["Strawberry GraphQL (/graphql/)<br/>DjangoOptimizerExtension (Zero N+1)"]
        SSE["Daphne ASGI SSE (/events/)<br/>Post-Commit Redis Pub/Sub"]
        CEL["Celery Worker & Beat<br/>Hourly Critical-Stock Audit"]
    end

    subgraph L2["Layer 2 — Binary Telemetry & Simulation"]
        SIM["Tunisian Clinic Simulator<br/>Diurnal · Ramadan · Flu · Labeled Spikes"]
        GRPC["gRPC MedGuardService (:50051)<br/>proto3 · HMAC-SHA256 · select_for_update"]
    end

    subgraph L3["Layer 3 — Hybrid ML Anomaly & Forecast Engine"]
        ML["14d Seasonality Z-Score + Poisson Floor<br/>Runway (< 5d) + Duplicate Check + IsolationForest"]
    end

    subgraph L4["Layer 4 — Stateful Agentic Orchestration & MCP"]
        AG["LangGraph 9-Node Cyclic StateGraph<br/>AsyncPostgresSaver · Quota Self-Correction Loop"]
        SK["3 Modular Track 5 Skills<br/>SurgeForecaster · DuplicateRx · ZKProver"]
        MCP["CNAMQuotaMCP Server (:8001)<br/>FastMCP Streamable HTTP · 3 Resources · 3 Tools"]
    end

    subgraph L5["Layer 5 — Privacy Commitments & Smart Contract"]
        WEB3["Web3.py Settlement Client<br/>Salted SHA-256 Commitment + Calldata Sanitizer"]
        SOL["MedGuardTransferLedger.sol<br/>Foundry Anvil EVM (:8545, ChainID 31337)"]
    end

    DB[("PostgreSQL 16 (:5433->5432)<br/>11 Domain Models + LangGraph Checkpoints")]
    RED[("Redis 7 (:6379)<br/>Channels Layer + Celery Broker")]

    SIM -- "HTTP/2 Binary Stream" --> GRPC
    GRPC -- "Atomic ORM Writes" --> DB
    GRPC -- "Batch Keys Hook" --> ML
    REST -- "Post-Commit Signal" --> ML
    ML -- "CRITICAL Anomaly" --> AG
    REST -- "POST /darja-intent/" --> AG
    AG <--> MCP
    MCP --> DB
    AG --> SK
    AG -- "TransferOrder + Commitment C" --> WEB3
    WEB3 -- "Signed Tx anchorTransfer()" --> SOL
    WEB3 -- "OnChainZKReceipt" --> DB
    DB -- "post_save on_commit" --> RED
    CEL <--> RED
    RED --> SSE
    SSE -- "Live Event Push" --> DASH
    DASH -- "JWT GraphQL & REST" --> GQL
    DASH -- "eth_getTransactionReceipt" --> SOL
    N8N -- "X-N8N-Token POST /n8n/inbound/" --> REST
    DB -- "Sanitized Webhook" --> N8N
```

> For a deep dive into protocol trade-offs, mathematical formulations, LangGraph node routing, and cryptographic commitment design, see **[`docs/architecture.md`](docs/architecture.md)**.

### UML Domain & Sequence Models

| Domain Class Diagram (11 Models) | End-to-End Shortage → On-Chain Settlement Sequence |
| :---: | :---: |
| ![UML Class Diagram](docs/uml/class-diagram.png) | ![UML Sequence Diagram](docs/uml/sequence-diagram.png) |
| Source: [`docs/uml/class-diagram.md`](docs/uml/class-diagram.md) | Source: [`docs/uml/sequence-diagram.md`](docs/uml/sequence-diagram.md) |

---

## Technology Stack

| Category | Technologies & Libraries |
| :--- | :--- |
| **Core Backend & APIs** | Python 3.13, Django 6.0, Django REST Framework 3.18, SimpleJWT, `django-filter`, Strawberry GraphQL + `strawberry-graphql-django` |
| **Real-Time & Async** | Daphne 4.2 (ASGI), Django Channels + `channels-redis`, Celery 5.7 (Worker & Beat), Redis 7 |
| **Binary Telemetry** | gRPC (`grpcio` & `grpcio-tools` 1.85), Protocol Buffers (`proto3`), `HMAC-SHA256` |
| **Machine Learning** | Scikit-Learn 1.9 (`IsolationForest`), NumPy 2.5, Pandas 3.1 |
| **Agentic AI & MCP** | LangGraph 1.2 (`StateGraph`), `langgraph-checkpoint-postgres` (`AsyncPostgresSaver`), Official Python `mcp` SDK 1.30 (`FastMCP` Streamable HTTP), `langchain-groq`, `langchain-ollama`, Pydantic v2 |
| **Blockchain & Privacy** | Solidity `^0.8.20`, Foundry (`forge` & `anvil`), `web3.py` 8.0, `py-solc-x`, CSPRNG Salted SHA-256 Commitments |
| **Cockpit & Automation** | Streamlit 1.67, Plotly 7.1, `httpx` + `httpx-sse`, Self-Hosted `n8n` 2.48 |
| **Database & DevOps** | PostgreSQL 16 (`psycopg` 3.3), Docker & Docker Compose (10 services), `pytest` + `pytest-django`, Postman / Bruno |

---

## Core Components & Data Flow

1. **Telemetry Ingestion (`grpc_service/` & `protos/tunihara.proto`):** Clinics stream `DispensationPacket` messages containing clinic code, medication code, dispensed units, ISO timestamp, and HMAC-SHA256 signature (zero patient identifiers). Validated packets atomically decrement `MedicationStock` using `select_for_update()` and append `DispensationEvent` rows.
2. **Anomaly & Shortage Triage (`backend/tunisovereign_core/ml/` & `ml_anomaly.py`):** At the end of each gRPC stream (or REST dispensation commit), touched `(clinic, medication, day)` tuples are scored. When `CRITICAL` events are detected (`EPIDEMIC_SURGE`, `HOARDING`, `DUPLICATE_PRESCRIPTION`, or `STOCKOUT_RISK` with `< 5` days runway), `grpc_service/agent_bridge.py` selects the highest-priority shortage and invokes the LangGraph agent once per anomaly, returning `agent_thread_id` in `IngestAck`.
3. **MCP-Grounded Cyclic Planning (`mcp_server/cnam_quota_mcp.py` & `agent/graph.py`):** The agent queries `CNAMQuotaMCP` over HTTP for receiver stock, governorate quota policy, and donor clinics holding surplus above a 14-day safety buffer. If `compute_transfer_allocation` recommends more units than `max_quota_units` (`7 × daily_quota_limit`), `policy_gate` routes to `replan`, capping the transfer and re-verifying via `check_cnam_quota` before proceeding.
4. **Salted Commitment & On-Chain Anchoring (`agent/skills/medguard_skills.py` & `contracts/`):** `ZKPatientEligibilityProverSkill` computes a salted SHA-256 commitment over eligible pseudonymized CNAM patient hashes and transfer parameters. `contracts/ledger_client.py` strips all medical metadata, signs `MedGuardTransferLedger.anchorTransfer(...)` against Foundry Anvil, verifies the `TransferAnchored` receipt log, and stores `OnChainZKReceipt`.
5. **Live Broadcast & Visualization (`events.py`, `n8n_boundary.py`, `dashboard/`):** PostgreSQL `on_commit` hooks publish lightweight event IDs to `/events/` (triggering instant Streamlit UI updates) and dispatch sanitized JSON alerts to `n8n`.

---

## ML Anomaly Detection Benchmark

Reproducible evaluation generated via `python manage.py evaluate_detector` over a 120-day scenario (`12 clinics × 8 chronic medications = 9,504 evaluated clinic-days`, `68` ground-truth anomalies across winter flu and Ramadan seasonality, seed `42`):

| Detector Variant | Precision | Recall | F1-Score | TP | FP | FN |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Rolling 14-Day Z-Score Only ($Z > 3\sigma$) | 0.73 | 0.69 | **0.71** | 47 | 17 | 21 |
| Unsupervised `IsolationForest` (`contamination=0.01`) | 0.54 | 0.76 | **0.63** | 52 | 44 | 16 |
| **Full Hybrid MedGuard Detector (Production)** | **0.75** | **0.99** | **0.85** | **67** | **22** | **1** |

**Per-Category Breakdown (Full Hybrid Detector):**
- **Epidemic Surge (`EPIDEMIC_SURGE`):** Precision `1.00` · Recall `0.96` · **F1 `0.98`**
- **Duplicate Prescription (`DUPLICATE_PRESCRIPTION`):** Precision `0.88` · Recall `1.00` · **F1 `0.93`**
- **Stockout Risk (`STOCKOUT_RISK`, runway < 5 days):** Precision `0.77` · Recall `1.00` · **F1 `0.87`**
- **Localized Hoarding (`HOARDING`):** Precision `0.51` · Recall `1.00` · **F1 `0.68`**
- **Generalization Check (Unseen Random Seeds):** **F1 `0.85`** (seed `7`) and **F1 `0.83`** (seed `2027`).

<p align="center">
  <img src="docs/metrics/confusion_detecteur_complet.svg" alt="Hybrid Detector Confusion Matrix" width="620" />
</p>

Full evaluation report and sensitivity tables: **[`docs/metrics/ml_report.md`](docs/metrics/ml_report.md)** · Raw metrics: **[`docs/metrics/metrics.json`](docs/metrics/metrics.json)**.

---

## Project Structure

```text
tunihara-medguard/
├── agent/                              # Layer 4: Stateful LangGraph agent & modular skills
│   ├── graph.py                        # 9-node cyclic StateGraph + AsyncPostgresSaver checkpointer
│   ├── llm.py                          # Groq / Ollama / deterministic offline LLM provider selector
│   ├── mcp_client.py                   # Streamable-HTTP & in-memory FastMCP client wrapper
│   ├── skills/                         # BaseAgentSkill + Surge, DuplicateRx & Salted ZK Prover skills
│   └── tests/                          # Cyclic replanning, Postgres checkpoint & Darja intent tests
├── backend/
│   ├── tunisovereign_core/             # Layer 1 & 3: Django 6 multi-protocol core & ML engine
│   │   ├── models.py                   # 11 CNAM models, TextChoices, indexes & CheckConstraints
│   │   ├── security.py                 # Custom SimpleJWT claims & 3 role-based permission classes
│   │   ├── api_rest.py                 # DRF ViewSets, atomic dispensation, approvals & Darja webhook
│   │   ├── schema_graphql.py           # Strawberry GraphQL schema + DjangoOptimizerExtension
│   │   ├── events.py                   # Post-commit Redis publisher & ASGI SSE consumer (/events/)
│   │   ├── tasks.py                    # Celery periodic critical-stock audit (< 5-day runway)
│   │   ├── ml_anomaly.py               # ORM feature loader, cached IsolationForest & gRPC batch hook
│   │   ├── ml/                         # Feature engineering, hybrid classifier & P/R/F1 harness
│   │   ├── n8n_boundary.py             # Token-guarded inbound audit & sanitized outbound webhooks
│   │   ├── management/commands/        # seed_medguard, detect_anomalies, evaluate_detector
│   │   └── tests/                      # REST, GraphQL anti-N+1, SSE/Celery, RBAC, Web3 & n8n tests
│   ├── tests_grpc/                     # gRPC HMAC ingestion & full gRPC -> ML -> LangGraph chain tests
│   └── tests_ml/                       # Scenario reproducibility, detector thresholds & F1 tests
├── config/                             # Django 6 settings, Daphne ASGI router, Celery app & URLs
├── contracts/                          # Layer 5: Solidity smart contract & Web3 settlement client
│   ├── MedGuardTransferLedger.sol      # Quota-enforcing, replay-protected transfer commitment ledger
│   ├── abi/MedGuardTransferLedger.json # Compiled contract ABI & bytecode artifact
│   ├── deploy_anvil.py                 # Deterministic deployment script for Foundry Anvil
│   ├── ledger_client.py                # Canonical salted SHA-256 commitment & Web3 transaction client
│   └── test/MedGuardTransferLedger.t.sol # Foundry Solidity test suite
├── dashboard/
│   └── streamlit_command_center.py     # Layer 6: 4-panel Streamlit + Plotly cockpit with live SSE
├── docs/
│   ├── architecture.md                 # Architectural deep dive, protocol matrices & design rationale
│   ├── metrics/                        # ML evaluation report, JSON metrics & confusion matrix SVGs
│   ├── postman/                        # Postman / Bruno REST API collection
│   └── uml/                            # Mermaid & PNG UML Class and Sequence diagrams
├── grpc_service/                       # Layer 2: Multi-threaded proto3 MedGuardService & agent bridge
├── mcp_server/                         # Layer 4: CNAMQuotaMCP FastMCP server (Streamable HTTP :8001)
├── protos/tunihara.proto               # Contract-first Protocol Buffers (proto3) schema
├── scripts/gen_proto.py                # Cross-platform gRPC Python stub generator
├── simulator/                          # Reproducible 120-day Tunisian clinic simulator & minimal client
├── workflows/                          # Ready-to-import n8n inbound audit & outbound alert workflows
├── .env.example                        # Safe environment template (no real secrets)
├── docker-compose.yml                  # Complete 10-service containerized orchestration
├── Dockerfile                          # Python 3.13 slim image shared across app microservices
├── foundry.toml                        # Foundry compiler & Solidity test configuration
├── requirements.in / requirements.txt  # Direct and locked Python 3.13 dependencies
└── manage.py / pytest.ini
```

---

## Getting Started

### Prerequisites

- **Docker** (v24+) and **Docker Compose** v2 (recommended — runs all 10 services out of the box)
- *(Optional, for host-only execution)* Python 3.13+, PostgreSQL 16, Redis 7, and [Foundry](https://book.getfoundry.sh/) (`anvil`, `forge`)
- *(Optional, for live LLM rationales)* A free [Groq API key](https://console.groq.com/) or local [Ollama](https://ollama.com/) (`qwen3:8b`). Setting `LLM_PROVIDER=none` runs the entire stack offline using deterministic fallback rules.

### 1. Environment Configuration

Copy `.env.example` to `.env` and replace every `change-me` placeholder with strong random strings:

```bash
cp .env.example .env
```

Key variables in `.env`:

| Variable | Purpose |
| :--- | :--- |
| `DJANGO_SECRET_KEY` | Django cryptographic signing key |
| `POSTGRES_PASSWORD` | PostgreSQL password (`db` container exposed on host port `5433` to avoid local `5432` conflicts) |
| `DEMO_USER_PASSWORD` | Password assigned to the 4 seeded demo accounts |
| `CNAM_ID_PEPPER` | Secret pepper for one-way `SHA-256` pseudonymization of patient CNAM identifiers |
| `GRPC_HMAC_SECRET` | Shared secret used to sign and verify `DispensationPacket` gRPC streams |
| `N8N_INBOUND_TOKEN` | Token authenticating `n8n` scheduled audit calls to `/api/v1/n8n/inbound/` |
| `LLM_PROVIDER` | `groq` (default, uses `GROQ_API_KEY`), `ollama`, or `none` (offline deterministic mode) |
| `AGENT_PRIVATE_KEY` | Pre-configured with Foundry Anvil's public local test account `#0` *(local Chain ID `31337` only)* |

### 2. Launch the Complete 10-Service Stack

```bash
docker compose up -d --build
```

Verify running services:

| Service | Host Endpoint | Role |
| :--- | :--- | :--- |
| `web` | `http://localhost:8000` | Django 6 / Daphne ASGI: REST (`/api/v1/`), JWT (`/api/auth/`), GraphQL (`/graphql/`), SSE (`/events/`), Admin (`/admin/`) |
| `dashboard` | `http://localhost:8501` | Interactive Streamlit + Plotly Geospatial Command Center |
| `mcp` | `http://localhost:8001/mcp` | `CNAMQuotaMCP` FastMCP server (Streamable HTTP) |
| `grpc` | `localhost:50051` | Binary `proto3` `MedGuardService` telemetry ingestion server |
| `anvil-blockchain` | `http://localhost:8545` | Local Foundry Anvil EVM node (`Chain ID: 31337`, 2s block time) |
| `n8n-boundary` | `http://localhost:5678` | Self-hosted `n8n` workflow editor & webhook engine |
| `db` | `localhost:5433` | PostgreSQL 16 (`5432` inside Docker network) |
| `redis` | `localhost:6379` | Channels SSE pub/sub layer & Celery broker |
| `celery-worker` / `celery-beat` | *(background)* | Asynchronous ML evaluation & hourly critical-stock audit |

### 3. Seed Demo Data & Deploy Smart Contract on Anvil

Seed the reproducible CNAM network (**12 clinics**, **8 chronic medications**, **96 stocks**, **60 pseudonymized patients**, and **4 role-specific demo accounts**):

```bash
docker compose exec web python manage.py seed_medguard
```

Deploy `MedGuardTransferLedger.sol` onto the running Anvil node (writes `CONTRACT_ADDRESS` to `.env`):

```bash
docker compose exec web python -m contracts.deploy_anvil --write-env
```

### 4. Explore the Cockpit & Trigger End-to-End Live Telemetry

1. Open **`http://localhost:8501`** and sign in using one of the seeded accounts (password = `DEMO_USER_PASSWORD` from `.env`):
   - `admin_national` (`NATIONAL_ADMIN`) — Full national access + transfer order approvals
   - `auditeur_sfax` (`REGIONAL_AUDITOR`) — Full regional audit view (map, stocks, ML anomalies, agent traces, on-chain receipts)
   - `pharmacien_tunis` (`CLINIC_PHARMACIST`, clinic `TUN-CNAM-01`) — Clinic stock view & dispensation / Darja shortage reporting (regional audit panels restricted by RBAC)
   - `agent_service` (`AGENT_SERVICE`) — Service account for automated audit queries
2. Stream realistic multi-day dispensations and labeled shortage/surge anomalies over gRPC (watch the Streamlit cockpit update live via SSE as critical anomalies trigger the LangGraph agent and anchor transfers on Anvil):

```bash
docker compose exec grpc python -m simulator.realistic_simulator --from-db --clinics KAS-HR-01,GAF-HR-01 --days 25 --end-today
```

Or run a quick 1,000-packet HMAC ingestion & tampered-signature rejection check:

```bash
docker compose exec grpc python -m simulator.minimal_client --from-db --count 1000 --bad 4
```

---

## API & Protocol Endpoints

Import the ready-to-use Postman / Bruno collection from **[`docs/postman/tunihara-medguard.postman_collection.json`](docs/postman/tunihara-medguard.postman_collection.json)**.

| Protocol | Endpoint / RPC | Access Policy | Description |
| :--- | :--- | :--- | :--- |
| **REST Auth** | `POST /api/auth/register/` | Public | Registers a `CLINIC_PHARMACIST` (privileged roles cannot be self-assigned) |
| **REST Auth** | `POST /api/auth/login/` · `refresh/` · `GET me/` | Public / JWT | Issues SimpleJWT tokens carrying custom RBAC, governorate, clinic & wallet claims |
| **REST v1** | `GET/POST /api/v1/clinics/` · `medications/` · `stocks/` | Read: Auth · Write: National Admin | Reference catalog & inventory (`?critical=true` filters `< 5` days runway) |
| **REST v1** | `GET/POST /api/v1/dispensations/` | Pharmacist / Auditor | Append-only (`DELETE -> 405`), row-locked stock decrement + post-commit ML check |
| **REST v1** | `GET /api/v1/anomalies/` · `agent-executions/` · `zk-receipts/` | Auditor / Admin / Agent | Read-only audit feeds filterable by severity, governorate, trigger & verification status |
| **REST v1** | `POST /api/v1/transfer-orders/{id}/approve/` | National Admin | Transitions a `PROPOSED` inter-clinic transfer order to `APPROVED` (`409` on replay) |
| **REST v1** | `POST /api/v1/darja-intent/` | Clinic Pharmacist | Parses Tunisian Darja/French shortage message and executes the LangGraph transfer loop |
| **REST v1** | `POST /api/v1/n8n/inbound/` | `X-N8N-Token` | Constant-time token-verified endpoint for `n8n` scheduled critical-stock audits |
| **GraphQL** | `POST /graphql/` | JWT + Field RBAC | Nested read-only queries (`clinics`, `clinic`, `medications`, `anomalies`) with zero N+1 SQL |
| **SSE** | `GET /events/` | Open (ID-only) | Live `text/event-stream` emitting `anomaly`, `agent`, and `receipt` creation events |
| **gRPC** | `MedGuardService/StreamDispensation` (`:50051`) | `HMAC-SHA256` | Client-streaming binary ingestion returning `IngestAck` + triggered `agent_thread_id` |
| **gRPC** | `MedGuardService/EvaluateClinicShortage` (`:50051`) | Unary RPC | Returns real-time stock level, 14-day runway, and shortage severity |

---

## Testing & Validation

The repository includes **173 automated tests** (**169 Python/Django integration & unit tests** + **4 Solidity Foundry smart-contract tests**) covering RBAC permissions, REST status codes, GraphQL constant-query-count (anti-N+1) guarantees, ASGI SSE streaming, gRPC HMAC rejection, ML anomaly thresholds & F1 evaluation, FastMCP tools, cyclic LangGraph quota self-correction & PostgreSQL checkpointing, live Anvil Web3 calldata privacy checks, and `n8n` workflow graph integrity.

### Run the Full Python Test Suite (`169 tests`)

```bash
docker compose exec web python scripts/gen_proto.py
docker compose exec web pytest -q
```

### Run Solidity Smart Contract Tests via Foundry (`4 tests`)

```bash
docker run --rm --entrypoint forge -v "${PWD}:/app" -w /app ghcr.io/foundry-rs/foundry:latest test -vv
```

### Regenerate the ML Evaluation Report & Confusion Matrices

```bash
docker compose exec web python manage.py evaluate_detector
```

---

## Security & Privacy Model

- **Zero Secrets in Version Control:** Every secret, password, token, and API key is loaded exclusively from environment variables (`.env`, excluded via `.gitignore`).
- **Patient Pseudonymization:** Raw CNAM patient numbers are never persisted; only peppered hashes (`SHA-256(CNAM_ID_PEPPER || raw_id)`) exist in PostgreSQL, and `Patient` / `Prescription` models are completely omitted from GraphQL.
- **Zero Medical Cleartext On-Chain or on Webhooks:** Both `contracts/ledger_client.py` and `backend/tunisovereign_core/n8n_boundary.py` strip medication codes, patient hashes, diagnoses, and cryptographic salts before emitting transactions or webhook payloads—enforced by automated calldata and payload assertions.
- **Constant-Time Authentication:** Both gRPC telemetry signatures (`GRPC_HMAC_SECRET`) and `n8n` inbound tokens (`N8N_INBOUND_TOKEN`) use `hmac.compare_digest` to prevent timing side-channels.

---

## Contributors & Academic Context

Developed as the **Track 05 (Tunihara-MedGuard)** Capstone Engineering Project for the course ***AI Engineering and Software Architecture in the Era of AI and AI Agents*** (3rd Year Licence in Business Intelligence & Business Information Systems, Academic Year 2026–2027) at the **Higher Institute of Management of Tunis (ISG Tunis) — University of Tunis**.

### Engineering Team

- **Nedhir Souissi** ([@souissi-nedhir](https://github.com/souissi-nedhir)) — UML Domain & Sequence Architecture, Solidity `MedGuardTransferLedger.sol` Smart Contract & Foundry Suite, Web3.py Salted SHA-256 Commitment Client, and `n8n` Boundary Workflows & Django Integration
- **Yassine Hsairi** — Strawberry GraphQL Schema & Zero-N+1 Optimizer, Django Channels ASGI SSE (`/events/`) & Celery Periodic Audits, Streamlit + Plotly Geospatial Command Center, and Docker Compose Orchestration
- **Lobna Habachi** — Contract-First `proto3` gRPC Ingestion Service (`HMAC-SHA256`), Reproducible Tunisian Multi-Governorate Simulator, Hybrid ML Anomaly Detection & Forecasting Engine, Precision/Recall/F1 Evaluation Harness, and gRPC-to-Agent Bridge
- **Abderrahmen Ben Naya** — `CNAMQuotaMCP` FastMCP Server (Streamable HTTP), Modular Track 5 Agent Skills (`BaseAgentSkill`), and Stateful Cyclic `LangGraph` Agent (`AsyncPostgresSaver` & Groq/Ollama Fallback)

**Academic Supervisor & Starter Architecture Author:** Prof. Chaouki Bayoudhi (*ISG Tunis, University of Tunis*).

---

## License

Released under the [MIT License](LICENSE).
