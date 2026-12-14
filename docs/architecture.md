# System Architecture & Engineering Reference — Tunihara-MedGuard

This document details the architectural trade-offs, multi-protocol design, hybrid anomaly detection mathematics, stateful agentic orchestration, and cryptographic privacy boundaries implemented in **Tunihara-MedGuard**.

---

## 1. Six-Layer Architectural Overview

Tunihara-MedGuard separates high-throughput clinic telemetry, statistical/ML anomaly detection, deterministic policy enforcement, LLM-assisted reasoning, cryptographic settlement, and boundary alerting into six explicit layers:

| Layer | Responsibility | Key Modules | Runtime Service(s) |
| :--- | :--- | :--- | :--- |
| **Layer 1 — Multi-Protocol Core & RBAC** | 11 PostgreSQL domain models, custom JWT claims, REST CRUD/dispensation, zero-N+1 GraphQL read graph, post-commit Redis SSE streaming, periodic Celery audits | `backend/tunisovereign_core/models.py`, `security.py`, `api_rest.py`, `schema_graphql.py`, `events.py`, `tasks.py`, `config/asgi.py` | `web` (`:8000`), `db` (`:5433->5432`), `redis` (`:6379`), `celery-worker`, `celery-beat` |
| **Layer 2 — Binary Telemetry & Simulation** | Contract-first `proto3` client-streaming dispensation ingestion, constant-time HMAC-SHA256 verification, row-locked stock updates, realistic Tunisian seasonal simulator | `protos/tunihara.proto`, `grpc_service/`, `simulator/` | `grpc` (`:50051`) |
| **Layer 3 — Hybrid ML Anomaly & Forecast Engine** | Daily clinic-medication feature pipeline, weekly seasonality normalization, 14-day rolling Z-score with Poisson variance floor, `< 5 days` runway detection, 7-feature `IsolationForest` second opinion, P/R/F1 harness | `backend/tunisovereign_core/ml/`, `ml_anomaly.py`, `ml_tasks.py` | In-process post-batch (`grpc`), post-commit (`web`), and background (`celery-worker`) |
| **Layer 4 — Stateful Agentic Loop & FastMCP** | Authoritative CNAM stock/quota lookup over Streamable-HTTP MCP, 3 modular domain skills, 9-node cyclic `LangGraph` `StateGraph` with PostgreSQL checkpointing and CNAM quota self-correction | `mcp_server/cnam_quota_mcp.py`, `agent/graph.py`, `agent/mcp_client.py`, `agent/llm.py`, `agent/skills/` | `mcp` (`:8001`), invoked by `web` and `grpc` |
| **Layer 5 — Privacy Commitments & Smart Contract** | Canonical 256-bit CSPRNG salted SHA-256 transfer commitments, signed EVM transactions via `Web3.py`, on-chain quota (`quantity <= maxQuota`) and anti-replay enforcement | `contracts/MedGuardTransferLedger.sol`, `contracts/ledger_client.py`, `contracts/deploy_anvil.py` | `anvil-blockchain` (`:8545`, Chain ID `31337`) |
| **Layer 6 — Geospatial Cockpit & Boundary Workflows** | Live SSE-driven Streamlit + Plotly command center with direct Web3 chain verification; self-hosted `n8n` cron inbound audits and sanitized outbound critical/on-chain alerts | `dashboard/streamlit_command_center.py`, `backend/tunisovereign_core/n8n_boundary.py`, `workflows/` | `dashboard` (`:8501`), `n8n-boundary` (`:5678`) |

---

## 2. Multi-Protocol Communication Matrix

Rather than forcing every interaction through JSON REST endpoints, each protocol is matched to its operational workload:

| Criterion | REST (`/api/auth/`, `/api/v1/`) | GraphQL (`/graphql/`) | gRPC (`MedGuardService :50051`) | Server-Sent Events (`/events/`) |
| :--- | :--- | :--- | :--- | :--- |
| **Wire Format & Transport** | JSON over HTTP/1.1 | JSON query/response over HTTP/1.1 | Binary Protocol Buffers (`proto3`) over HTTP/2 | Long-lived `text/event-stream` over ASGI (Daphne + Channels Redis) |
| **Primary Workload** | Auth lifecycle, transactional writes (dispensations, transfer approvals), Darja pharmacist intent, n8n inbound webhook | Deeply nested read-only views for the geospatial cockpit (`clinics -> stocks -> medication` and `anomalies -> agentExecutions -> zkReceipt / transferOrder`) | High-volume clinic dispensation batches (`StreamDispensation` client-streaming) and low-latency shortage checks (`EvaluateClinicShortage`) | Push notifications (`{"type": "anomaly" \| "agent" \| "receipt", "id": <pk>}`) to connected dashboards |
| **N+1 / Payload Control** | Fixed serializer payloads; requires ~5 round-trips to assemble full governorate hierarchy | Single nested request; `DjangoOptimizerExtension` compiles `select_related` + `prefetch_related` into a **constant SQL query count** independent of row volume | Single HTTP/2 stream carries thousands of compact binary packets with one aggregated `IngestAck` | Minimal ID-only wakeups + 15s `: ping` heartbeats; zero polling load on PostgreSQL |
| **Security & Privacy** | SimpleJWT Bearer RBAC (`IsClinicPharmacist`, `IsRegionalAuditor`, `IsNationalAdmin`) + `X-N8N-Token` HMAC check | Same JWT authentication (`JWTGraphQLView`); `Patient` and `Prescription` models intentionally excluded; nested `anomalies` silently masked (`[]`) for pharmacists | Per-packet `HMAC-SHA256` over `clinic_code\|medication_code\|units_dispensed\|iso_timestamp` verified via `hmac.compare_digest` | Emits only event type and primary key (zero medical or business data); client fetches details via JWT-protected GraphQL/REST |

---

## 3. Core Python Engine vs. `n8n` Boundary Choreography

A strict architectural boundary governs what runs inside Python microservices versus `n8n`:

- **Internal Core (Python / Django / gRPC / LangGraph / FastMCP / Web3.py):** Owns all domain invariants, transactional stock locks (`select_for_update()`), statistical/ML scoring, cyclic agent state transitions, PostgreSQL checkpoints, cryptographic salt generation, and EVM private-key transaction signing. None of these depend on `n8n` availability.
- **System Boundary (`n8n`):** Restricted strictly to external scheduling and notification fan-out:
  1. **Inbound Cron Trigger (`workflows/medguard_inbound_scheduled_audit.json`):** Fires daily at `06:00 Africa/Tunis` (or manually) against `POST /api/v1/n8n/inbound/` with `X-N8N-Token`, logging a `SCHEDULED_AUDIT` summary of critical stocks.
  2. **Outbound Escalation (`workflows/medguard_outbound_alerts.json`):** Triggered asynchronously after PostgreSQL `transaction.on_commit` when a `CRITICAL` `AnomalyAndForecastEvent` or verified `OnChainZKReceipt` is created. Payloads are sanitized in `n8n_boundary.py` (no patient hash, diagnosis, medication name/code, or salt), and webhook timeouts (`3s`) are caught so an offline `n8n` container never blocks database commits.

---

## 4. gRPC Telemetry Ingestion & Concurrency Model

- **Contract (`protos/tunihara.proto`):** Package `medguard.v1` exposes `StreamDispensation(stream DispensationPacket) returns (IngestAck)` and `EvaluateClinicShortage(ClinicShortageRequest) returns (ClinicShortageResponse)`.
- **Fail-Closed Startup & Constant-Time Auth:** `grpc_service/hmac_utils.py` refuses to boot if `GRPC_HMAC_SECRET` is unset. Every packet signature is checked with `hmac.compare_digest`.
- **Granular Non-Blocking Validation:** Invalid packets (`bad_signature`, `invalid_quantity`, `bad_timestamp`, `unknown_clinic`, `unknown_medication`, `unknown_stock`) increment `rejected_count` and populate `IngestAck.message` (e.g., `bad_signature=4`) without aborting valid packets in the same stream.
- **Row-Level Stock Safety:** `DjangoRepository.record_dispensation` wraps each accepted packet in `transaction.atomic()` with `MedicationStock.objects.select_for_update()`. If a clinic dispenses more than recorded on-hand stock during a physical surge, the real dispensed volume is recorded while `quantity_on_hand` and `stock_after` clamp cleanly at `0`.
- **Batch-Level ML & Agent Hook:** Instead of re-running ML per packet (e.g., 1,000 times for 1,000 packets), `StreamDispensation` collects the deduplicated `(clinic_code, medication_code, utc_day)` keys touched by the stream and invokes `ml_anomaly.grpc_batch_hook(keys)` once at stream completion.

---

## 5. Hybrid ML Anomaly Detection & Forecasting Engine

### Feature Engineering (`backend/tunisovereign_core/ml/features.py`)

Analysis operates on `(clinic_code, medication_code, day)` aggregates across a 35-day rolling window:

1. **Weekly Seasonality Deseasonalization:** Once ≥ 28 days of history exist, daily volumes are normalized by empirical weekday indices (accounting for Monday chronic refill peaks vs. Friday afternoon and Sunday lulls in Tunisia) so routine Mondays do not trigger false alarms.
2. **Leak-Free 14-Day Baseline:** Day $t$ is excluded from its own 14-day rolling mean $\mu_{14}$ and standard deviation $\sigma_{14}$.
3. **Poisson Variance Floor:** Effective dispersion is floored at $\sigma_{\text{eff}} = \max(\sigma_{14}, \sqrt{\mu_{14}}, 1.0)$ so low-variance windows do not explode $Z$-scores on minor fluctuations.
4. **Robust Baseline Exclusion:** Prior days flagged above $3\sigma$ are excluded from subsequent rolling baselines so multi-day epidemic surges do not mask themselves on day 2+.
5. **Stock Runway & Duplicate Prescriptions:** End-of-day stock divided by 14-day pace yields `runway_days` (`CRITICAL` below 5 days); ≥ 3 identical dispensation pairs within 2 minutes flag `DUPLICATE_PRESCRIPTION`.

### Classification Priority & Unsupervised Second Opinion (`detector.py`)

- **Severity Bands:** `LOW` ($Z \le 1.8\sigma$), `MEDIUM` ($1.8\sigma < Z \le 3.0\sigma$, recorded for surveillance without triggering transfers), and `CRITICAL` ($Z > 3.0\sigma$ or $\text{runway} < 5\text{ days}$).
- **Root-Cause Disambiguation:** Co-occurring surges across ≥ 2 clinics in the same governorate classify as `EPIDEMIC_SURGE`; single-clinic rapid duplicate pairs classify as `DUPLICATE_PRESCRIPTION`; isolated single-clinic $> 3\sigma$ spikes classify as `HOARDING`; sub-5-day inventory classifies as `STOCKOUT_RISK`.
- **IsolationForest Second Opinion:** A 200-tree `IsolationForest` (`contamination=0.01`) trained on 7 engineered daily features provides an unsupervised anomaly score stored on every `AnomalyAndForecastEvent`.
- **Verified Benchmark (`docs/metrics/ml_report.md`):** On the 120-day, 12-clinic × 8-medication reproducible benchmark (`9,504` evaluated clinic-medication-days, `68` true anomalies), the production hybrid detector achieves **Precision = 0.75, Recall = 0.99, F1 = 0.85** (vs. `0.71` for Z-score alone and `0.63` for standalone IsolationForest), maintaining **F1 = 0.85** and **0.83** on held-out seeds `7` and `2027`.

---

## 6. Stateful `LangGraph` Agent, `CNAMQuotaMCP` & Self-Correction Loop

### Authoritative Numbers via MCP (`mcp_server/cnam_quota_mcp.py`)

To prevent LLM numerical hallucination in healthcare logistics, **all stock figures, surplus rankings, transfer quantities, and quota checks originate from `CNAMQuotaMCP`** over Streamable HTTP (`http://mcp:8001/mcp`):

- **Resources:** `cnam://governorate/{governorate}/quota-policy`, `cnam://clinic/{clinic_code}/stock`, `cnam://medicines/critical-shortages`
- **Tools:**
  - `find_inter_clinic_surplus`: Ranks donor clinics (same governorate first, then descending surplus above a mandatory **14-day donor safety buffer**).
  - `compute_transfer_allocation`: Computes units required to restore the receiving clinic to a **14-day target runway** within donor surplus, intentionally returning the unclipped recommendation alongside `max_quota_units` (`7 × daily_quota_limit`).
  - `check_cnam_quota`: Deterministically verifies `units <= max_quota`.
- **Prompt:** `shortage_triage(clinic_code, medication_code)`

### Cyclic State Machine (`agent/graph.py`)

```mermaid
flowchart LR
    START((START)) --> intake["intake<br/>(Anomaly or Darja NLP)"]
    intake --> mcp_ctx["mcp_context<br/>(Read stock & quota policy)"]
    mcp_ctx --> ml_ver["ml_verification<br/>(Surge & Duplicate Skills)"]
    ml_ver --> plan["plan_transfer<br/>(MCP surplus + LLM/rule donor pick)"]
    plan --> gate{"policy_gate<br/>(MCP check_cnam_quota)"}
    gate -- "within_quota == false<br/>(replans < 3)" --> replan["replan<br/>(Cap units = max_quota)"]
    replan --> gate
    gate -- "within_quota == true" --> zk["zk_prover<br/>(Salted SHA-256 witness)"]
    zk --> chain["smart_contract<br/>(Web3 anchorTransfer)"]
    chain --> fin["finalize<br/>(Save AgentLoopExecution)"]
    intake -. "early exit" .-> fin
    mcp_ctx -. "not stocked" .-> fin
    ml_ver -. "NO_ACTION" .-> fin
    plan -. "NO_DONOR" .-> fin
    zk -. "no eligible patient" .-> fin
    fin --> END((END))
```

- **PostgreSQL Checkpointing:** Every graph transition is persisted via `AsyncPostgresSaver`, allowing inspection and state recovery by `thread_id`.
- **Resilient LLM Fallback:** `agent/llm.py` supports Groq (`LLM_PROVIDER=groq`), local Ollama (`LLM_PROVIDER=ollama`), or deterministic offline execution (`LLM_PROVIDER=none`). Even if Groq is rate-limited mid-run, donor selection validates returned clinic codes against MCP candidates and falls back cleanly to deterministic ranking.

---

## 7. Cryptographic Privacy Commitments & On-Chain Settlement

### Honest Cryptographic Scope

Tunihara-MedGuard implements a **hiding and binding salted SHA-256 commitment scheme** paired with **on-chain public invariant enforcement** (not a zk-SNARK/zk-STARK circuit):

1. **Off-Chain Witness Construction:** Given eligible pseudonymized CNAM patient hashes (`SHA-256(CNAM_ID_PEPPER || raw_cnam_id)`), medication code, approved quantity, CNAM quota, and a fresh CSPRNG hex salt (`secrets.token_hex`), Python computes a 32-byte commitment $C = \text{SHA-256}(\text{witness} \parallel \text{salt})$.
2. **Strict Data Minimization:** Raw CNAM IDs are never stored in PostgreSQL; patient hashes, chronic diagnoses, medication codes, and cryptographic salts **never leave off-chain Python memory**—verified by automated calldata inspection tests in `test_ledger_client.py`.
3. **On-Chain Enforcement (`contracts/MedGuardTransferLedger.sol`):** `anchorTransfer(bytes32 _zkCommitmentHash, string _governorate, string _agentThreadId, uint256 _quantity, uint256 _maxQuota)` enforces:
   - `_zkCommitmentHash != bytes32(0)`
   - `_quantity > 0`
   - `_quantity <= _maxQuota` (rejects quota breaches at the EVM level)
   - `transfers[_zkCommitmentHash].timestamp == 0` (prevents commitment replay)
4. **Independent Auditability:** Any CNAM auditor can paste a `tx_hash` into Panel 4 of the Streamlit Command Center (`http://localhost:8501`) to query the live EVM node (`anvil-blockchain:8545`), confirm block inclusion and `TransferAnchored` event logs, and cross-check block numbers against PostgreSQL without trusting the application database.
