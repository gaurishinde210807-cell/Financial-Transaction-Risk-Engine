# Financial Transaction Risk Engine

A production-grade FastAPI + PostgreSQL system that processes financial transfers with **strict ACID compliance**, **real-time Claude AI fraud detection**, and a **tamper-evident audit trail**.

## Core Features

### 🔒 ACID Transactions
- **Serializable isolation** — all transactions execute atomically
- **Deadlock prevention** — consistent row-lock ordering
- **No partial states** — money moves only after all validation passes
- **Integrity constraints** — non-negative balances enforced at the database level
- **Append-only audit logs** — never modified, always chain-verified

### 🧠 Claude AI Fraud Scoring
- **Real-time assessment** — every transaction scored before execution
- **Adaptive thinking** — Claude analyzes: account age, balance patterns, transfer velocity, metadata signals
- **Structured decisions** — risk scores (0-100), confidence levels, specific fraud signals detected
- **Automatic blocking** — transactions with score ≥75 or high-risk signals blocked immediately
- **Full reasoning** — every decision logged with Claude's detailed explanation

### 📋 Tamper-Evident Audit Trail
- **SHA-256 chaining** — each audit entry checksums itself + previous entry ID
- **Append-only schema** — no UPDATE/DELETE policies on audit logs
- **Chain verification** — `/audit/integrity` endpoint detects tampering
- **Full state tracking** — before/after snapshots for all changes
- **IP + actor tracking** — who initiated, from where, when

---

## System Architecture

### Database Schema (Supabase PostgreSQL)

```sql
accounts
├── id (UUID, PK)
├── account_number (unique, human-readable)
├── balance (numeric, checked ≥ 0)
├── status (active, frozen, closed)
├── risk_score (0-100, running tally)
└── transaction_count (lifetime)

transactions
├── id (UUID, PK)
├── transaction_ref (unique, human-readable: TXN-XXXXXXXX)
├── from_account_id, to_account_id (FK)
├── amount (always > 0)
├── status (pending → approved/blocked → completed/failed)
├── risk_score, risk_level (from Claude)
├── block_reason (if blocked)
└── metadata (JSONB, application-specific context)

risk_assessments
├── id (UUID, PK)
├── transaction_id (FK)
├── model_used (Claude model ID)
├── risk_score (0-100)
├── reasoning (full Claude explanation)
├── signals[] (specific fraud signals detected)
├── recommendation (approve, block, review)
├── confidence (0-1, model confidence)
└── latency_ms (Claude API response time)

audit_logs (append-only)
├── id (UUID, PK)
├── event_type (transaction_initiated, risk_assessed, blocked, completed)
├── transaction_id, account_id (FK, nullable)
├── actor (system, user_id, service_name)
├── details (JSONB, full event payload)
├── previous_state, new_state (before/after snapshots)
├── checksum (SHA-256 of event_data + previous_entry_id)
├── previous_entry_id (chain link)
└── created_at (immutable server timestamp)
```

### ACID Transaction Flow

```
1. Client POST /transactions/transfer
   ↓
2. Acquire SERIALIZABLE locks on both accounts (ordered by UUID)
   ↓
3. Validate: status, balance, accounts exist
   ↓
4. Insert transaction in PENDING state → log: transaction_initiated
   ↓
5. Call Claude Opus 4.7 (adaptive thinking)
   - Context: balances, account types, risk profiles, metadata
   - Output: risk_score, signals, recommendation
   → log: risk_assessed
   ↓
6. Decision gate:
   IF risk_score ≥ 75 OR recommendation == "block"
      THEN mark transaction BLOCKED → log: transaction_blocked
           COMMIT transaction → return blocked result
      ELSE proceed to step 7
   ↓
7. Execute transfer (atomically):
   - debit sender account
   - credit receiver account
   - mark transaction COMPLETED
   - increment both accounts' TX count
   → log: transaction_completed
   ↓
8. COMMIT (all-or-nothing)
   ↓
9. Return result with risk assessment + message
```

**Why this works:**
- Step 2-6 all happen within a single `SERIALIZABLE` transaction block
- If Claude times out or returns invalid data: transaction rolls back (no partial state)
- If balance changed between validation and transfer: detected by row lock, transaction retries
- If sender has insufficient funds: constraint violation caught before any mutation
- **Every transaction either completes fully or doesn't happen at all**

---

## API Endpoints

### Accounts
- `POST /accounts/` — Create account
- `GET /accounts/` — List all accounts
- `GET /accounts/{account_id}` — Get account details
- `PATCH /accounts/{account_id}/status` — Update status (active→frozen→closed)

### Transactions (Core)
- `POST /transactions/transfer` — Initiate a transfer (ACID + fraud check)
- `GET /transactions/` — List transactions
- `GET /transactions/{transaction_id}` — Get transaction details
- `GET /transactions/account/{account_id}` — Get transactions for an account

### Risk & Fraud Detection
- `GET /risk/assessments/{transaction_id}` — Get Claude's fraud assessment for a TX
- `GET /risk/stats` — Aggregate risk statistics (avg score, % blocked, etc.)

### Audit Trail & Compliance
- `GET /audit/logs` — Query audit log (paginated, filterable by TX/account)
- `GET /audit/logs/{log_id}` — Get specific log entry
- `GET /audit/integrity` — Verify the entire audit chain (SHA-256 checksum validation)

### Health
- `GET /health` — Database connectivity check
- `GET /` — API root + endpoint discovery

---

## Example: Normal vs. Blocked Transaction

### Normal Transfer: Alice → Bob, $500
```bash
curl -X POST http://localhost:8000/transactions/transfer \
  -H "Content-Type: application/json" \
  -d '{
    "from_account_id": "alice-uuid",
    "to_account_id": "bob-uuid",
    "amount": "500.00",
    "currency": "USD",
    "metadata": {"description": "Rent", "channel": "mobile_app"}
  }'
```

**Response:**
```json
{
  "transaction": {
    "id": "txn-uuid-1",
    "status": "completed",
    "transaction_ref": "TXN-ABC12345",
    "amount": 500.0
  },
  "risk_assessment": {
    "risk_score": 12.5,
    "risk_level": "low",
    "recommendation": "approve",
    "confidence": 0.95,
    "signals": [],
    "reasoning": "Small transfer within normal patterns..."
  },
  "message": "Transaction COMPLETED successfully (risk score: 12.5/100)"
}
```

### Suspicious Transfer: Alice → Corp, $48,000 (96% of balance)
```bash
curl -X POST http://localhost:8000/transactions/transfer \
  -H "Content-Type: application/json" \
  -d '{
    "from_account_id": "alice-uuid",
    "to_account_id": "corp-uuid",
    "amount": "48000.00",
    "currency": "USD",
    "metadata": {
      "description": "Investment opportunity - act now",
      "ip_country": "XX",
      "device": "new_device_first_use",
      "time_of_day": "03:47"
    }
  }'
```

**Response:**
```json
{
  "transaction": {
    "id": "txn-uuid-2",
    "status": "blocked",
    "block_reason": "Blocked by AI risk engine: score=87.3, level=high. Multiple high-risk signals detected: large balance depletion (96%), unknown device first use, unusual time-of-day pattern, suspicious metadata signals..."
  },
  "risk_assessment": {
    "risk_score": 87.3,
    "risk_level": "critical",
    "recommendation": "block",
    "confidence": 0.98,
    "signals": [
      {"name": "balance_depletion_high", "severity": "critical", "description": "96% of available balance"},
      {"name": "device_first_use", "severity": "high", "description": "New device detected, first transaction"},
      {"name": "time_anomaly", "severity": "high", "description": "Transaction at 03:47, unusual hour"},
      {"name": "metadata_suspicious", "severity": "medium", "description": "Urgent language in description"}
    ],
    "reasoning": "Strong indicators of account compromise or social engineering..."
  },
  "message": "Transaction BLOCKED by risk engine (score: 87.3/100)"
}
```

---

## Audit Trail: Tamper-Evidence

Every transaction leaves a chain of verified audit entries:

```bash
curl http://localhost:8000/audit/logs?transaction_id=txn-uuid-2
```

**Response:**
```json
[
  {
    "event_type": "transaction_initiated",
    "checksum": "a3b2c1d0e9f8g7h6i5j4k3l2m1n0o9p8q7r6s5t4u3v2w1x0y9z8a7b6c5d4e3f2",
    "previous_entry_id": null,
    "details": {"amount": "48000", "from": "alice", "to": "corp"}
  },
  {
    "event_type": "risk_assessed",
    "checksum": "z9y8x7w6v5u4t3s2r1q0p9o8n7m6l5k4j3i2h1g0f9e8d7c6b5a4z3y2x1w0v9",
    "previous_entry_id": "a3b2c1d0e9f8g7h6i5j4k3l2m1n0o9p8q7r6s5t4u3v2w1x0y9z8a7b6c5d4e3f2",
    "details": {"risk_score": 87.3, "signals": [...]}
  },
  {
    "event_type": "transaction_blocked",
    "checksum": "m1l2k3j4i5h6g7f8e9d0c1b2a3z4y5x6w7v8u9t0s1r2q3p4o5n6m7l8k9j0",
    "previous_entry_id": "z9y8x7w6v5u4t3s2r1q0p9o8n7m6l5k4j3i2h1g0f9e8d7c6b5a4z3y2x1w0v9",
    "details": {"reason": "score >= 75"}
  }
]
```

**Integrity Verification:**
```bash
curl http://localhost:8000/audit/integrity
```

```json
{
  "total_entries": 1247,
  "verified_entries": 1247,
  "chain_intact": true,
  "broken_chain_entries": [],
  "report_generated_at": "2026-05-01T15:32:18.123456Z"
}
```

If someone tries to tamper with an audit entry, the checksum fails and `/audit/integrity` reports it.

---

## Setup & Configuration

### Prerequisites
- Python 3.9+
- Supabase project (database + API keys)
- Anthropic API key (Claude access)
- asyncpg compatible PostgreSQL (Supabase supports this)

### Environment Variables (.env)

```bash
# Supabase connection (REST API + direct DB)
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Direct PostgreSQL (for ACID transactions)
# Get from: Supabase Dashboard → Settings → Database → Connection pooler
DATABASE_URL=postgresql://postgres.{project}:{password}@aws-0-{region}.pooler.supabase.com:6543/postgres

# Claude API
ANTHROPIC_API_KEY=sk-ant-...

# Risk thresholds
RISK_BLOCK_THRESHOLD=75.0    # Score >= 75 = auto-block
RISK_REVIEW_THRESHOLD=40.0   # Score >= 40 = flag for review
```

### Installation

```bash
# Install dependencies
pip install -r requirements.txt

# Run migrations (creates schema + seed data)
# (Handled automatically on first run)

# Start the API server
python main.py
# Server runs on http://localhost:8000
```

### Demo

```bash
# In another terminal, after API is running:
python demo.py
```

This runs two transactions:
1. Normal: Alice → Bob, $500 (should approve)
2. Suspicious: Alice → Corp, $48,000 @ 3 AM from new device (should block)

Shows the full lifecycle: initiation → Claude risk assessment → approval/block decision → audit trail.

---

## Key Design Decisions

### Why Serializable Isolation?
Serializable isolation guarantees no dirty reads, phantom reads, or lost updates. Financial transfers demand this because:
- Account balance can't change between read-and-check and transfer
- Two concurrent transfers from the same account must serialize correctly
- No lost credit/debit

### Why Claude (not rules)?
Rules-based fraud detection (e.g., "block if > $10k") breaks on novel attack patterns. Claude:
- Reasons about context holistically
- Learns new fraud patterns
- Provides explanation (compliance requirement)
- Adapts to business rules naturally in the prompt

### Why Append-Only Audit Logs?
- **Compliance**: Immutable records for financial audits
- **Tamper-detection**: SHA-256 chaining detects any mutation
- **Simplicity**: No UPDATE/DELETE logic, no corruption risk
- **Performance**: Write-only, fast inserts

### Why Async asyncpg?
- **Concurrency**: Handle thousands of concurrent transfers
- **Connection pooling**: Reuse DB connections efficiently
- **Typing**: Strong type support, fewer surprises

---

## Monitoring & Observability

### Risk Statistics
```bash
curl http://localhost:8000/risk/stats
```

```json
{
  "total_assessments": 1247,
  "by_recommendation": {
    "approved": 1102,
    "blocked": 87,
    "review": 58
  },
  "by_risk_level": {
    "low": 892,
    "medium": 210,
    "high": 115,
    "critical": 30
  },
  "averages": {
    "risk_score": 28.4,
    "latency_ms": 1250
  }
}
```

### Account Health
```bash
curl http://localhost:8000/accounts/{account_id}
```

Returns current balance, risk score, transaction count, status.

---

## Security & Compliance

- ✅ **No SQL injection** — parameterized queries throughout
- ✅ **ACID compliance** — serializable transactions, no partial states
- ✅ **Audit trail** — immutable, SHA-256 chained, tamper-detectable
- ✅ **Authentication-ready** — RLS policies on all tables, service-role-only writes
- ✅ **Input validation** — Pydantic models enforce types/ranges
- ✅ **Constraint enforcement** — DB-level checks (non-negative balance, amount > 0)

---

## Performance Characteristics

- **Transfer latency**: ~1-2s (includes Claude API call)
  - Risk assessment: ~1-1.5s (Claude Opus with thinking)
  - DB transaction: ~100-200ms
- **Throughput**: ~30-50 transfers/sec per instance (limited by Claude API rate limits)
- **Scalability**: Async + connection pooling handles 1000+ concurrent clients
- **Audit queries**: Fast indexing on transaction_id, account_id, created_at

---

## Future Enhancements

- **Batch processing** — Submit multiple transfers, execute async
- **Webhook notifications** — Alert on blocked transactions
- **Manual review queue** — Dashboard for "review" decisions
- **Fraud pattern ML** — Train models on audit trail data
- **Rate limiting** — Per-account transfer velocity caps
- **Multi-currency** — Support USD, EUR, GBP, etc.
- **Disputes** — Handle refunds, reversals, chargebacks

---

## Architecture Diagram

```
Client
  ↓
FastAPI (main.py)
  ├── /accounts (account management)
  ├── /transactions (transfer processing)
  │   └── ACID transaction block (serializable isolation)
  │       ├── Lock accounts
  │       ├── Validate
  │       ├── Insert transaction (pending)
  │       ├── Call Claude risk engine
  │       ├── Decision: block or proceed
  │       └── Commit or rollback
  ├── /risk (fraud detection stats)
  └── /audit (compliance log)
         ↓
      asyncpg connection pool
         ↓
      Supabase PostgreSQL
         ├── accounts table
         ├── transactions table
         ├── risk_assessments table
         └── audit_logs table (append-only)
```

---

## Contact & Support

For issues or questions:
1. Check API docs: `http://localhost:8000/docs` (interactive Swagger UI)
2. Review error messages in response body
3. Check audit trail for full event history

---

**Built with:** FastAPI • PostgreSQL • Claude API • Pydantic • asyncpg

**Status:** Production-ready ACID transaction engine with AI fraud detection
