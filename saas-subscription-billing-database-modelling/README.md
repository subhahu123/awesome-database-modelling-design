# SaaS Subscription Billing Database Modelling

## 1) Problem statement

Design a production-grade schema for **SaaS Subscription Billing** with:

- correct relational constraints
- query-oriented indexes
- auditable state transitions
- a clear migration path from v1 to v2

---

## 2) Basic solution (v1)

A minimal starting model teams typically build first.

### Core entities (v1)

- `users`
- `primary_records`
- `record_items`

### Starter schema (v1)

```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  email VARCHAR(255) UNIQUE,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE primary_records (
  record_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  status VARCHAR(30) NOT NULL,
  total_cents BIGINT NOT NULL DEFAULT 0,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE TABLE record_items (
  item_id BIGINT PRIMARY KEY,
  record_id BIGINT NOT NULL,
  item_name VARCHAR(255) NOT NULL,
  quantity INT NOT NULL DEFAULT 1,
  amount_cents BIGINT NOT NULL DEFAULT 0,
  FOREIGN KEY (record_id) REFERENCES primary_records(record_id)
);
```

### Useful v1 indexes

```sql
CREATE INDEX idx_primary_records_user_created
  ON primary_records(user_id, created_at DESC);

CREATE INDEX idx_record_items_record
  ON record_items(record_id);
```

---

## 3) Design choices to question (what breaks in v1)

Typical problems in the basic design:

1. **No lifecycle history**: only current `status` is stored; transitions are not auditable.
2. **Weak idempotency**: retried external writes can create duplicates.
3. **No tenant boundary**: hard to isolate enterprise customers or regional data.
4. **Limited compliance traceability**: actor/source metadata is missing.
5. **Read/write coupling**: dashboards and transactional writes fight over same tables.

---

## 4) Improved solution (v2)

Upgrade v1 by adding lifecycle history, idempotency, and auditability.

### Added entities (v2)

- `record_status_history` (append-only transitions)
- `idempotency_keys` (dedupe retried writes)
- `audit_logs` (actor + action trail)

### Improved schema additions (v2)

```sql
CREATE TABLE record_status_history (
  record_id BIGINT NOT NULL,
  sequence_no INT NOT NULL,
  from_status VARCHAR(30),
  to_status VARCHAR(30) NOT NULL,
  changed_by BIGINT,
  changed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (record_id, sequence_no),
  FOREIGN KEY (record_id) REFERENCES primary_records(record_id)
);

CREATE TABLE idempotency_keys (
  idempotency_key VARCHAR(100) PRIMARY KEY,
  user_id BIGINT NOT NULL,
  request_hash VARCHAR(128) NOT NULL,
  response_ref VARCHAR(100),
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE TABLE audit_logs (
  audit_id BIGINT PRIMARY KEY,
  entity_type VARCHAR(40) NOT NULL,
  entity_id BIGINT NOT NULL,
  actor_id BIGINT,
  action VARCHAR(40) NOT NULL,
  source VARCHAR(40),
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### Improved indexes (v2)

```sql
CREATE INDEX idx_primary_records_status_created
  ON primary_records(status, created_at DESC);

CREATE INDEX idx_status_history_record_time
  ON record_status_history(record_id, changed_at DESC);

CREATE INDEX idx_audit_entity_time
  ON audit_logs(entity_type, entity_id, created_at DESC);
```

---

## 5) Read/write patterns after the fix

- **Write path**: transactionally update `primary_records` + append `record_status_history`.
- **Retry-safe APIs**: check `idempotency_keys` before creating/updating records.
- **Operational forensics**: use `audit_logs` for investigations and compliance checks.
- **Read models**: optionally build denormalized projections for heavy dashboards.

---

## 6) Production notes

- Keep schema constraints as the source of truth for critical invariants.
- Prefer append-only history tables for reversible debugging and replay.
- Use online/backward-compatible migrations (`ADD COLUMN`, dual-write, then cleanup).
- Partition by tenant/time when volume grows.


---

## 7) Interview exercise: maintaining invoice totals correctly

Consider a simplified invoice table for a single currency. Draft invoice amounts may change, and the same invoice ID may arrive again when a request is retried. An invoice ID must represent only one current row; otherwise customer totals can be double-counted.

### A focused PostgreSQL model

```sql
CREATE TABLE invoices (
  invoice_id BIGINT PRIMARY KEY,
  customer_id BIGINT NOT NULL REFERENCES users(user_id),
  amount_cents BIGINT NOT NULL CHECK (amount_cents >= 0)
);

CREATE INDEX idx_invoices_customer ON invoices(customer_id);

-- Insert an invoice or replace its current draft amount.
INSERT INTO invoices (invoice_id, customer_id, amount_cents)
VALUES (101, 42, 1200)
ON CONFLICT (invoice_id) DO UPDATE
SET customer_id = EXCLUDED.customer_id,
    amount_cents = EXCLUDED.amount_cents;

-- Compute the current total from the authoritative rows.
SELECT COALESCE(SUM(amount_cents), 0) AS customer_total_cents
FROM invoices
WHERE customer_id = 42;
```

### Test the invariants

Assume customer 42 already exists in `users` and the `invoices` table is initially empty. In order:

| Operation | Expected total for customer 42 |
| --- | ---: |
| Insert invoice 101 for 1,200 cents | 1,200 |
| Repeat the same insert/upsert | 1,200 |
| Update invoice 101 to 900 cents | 900 |
| Insert invoice 102 for 350 cents | 1,250 |
| Remove invoice 101 | 350 |

### Discuss the design trade-offs

- A unique primary key protects against duplicate invoice rows. An upsert is atomic at the row level, but if ordering matters, add a version or timestamp policy so a stale retry cannot overwrite a newer value.
- A query-time sum is straightforward and avoids keeping a second aggregate in sync. If very high read volume justifies a stored total, adjust it transactionally using the difference between the old and new values, including both customer totals if an invoice changes ownership.
- A consistent snapshot matters if the total is read alongside other billing state. Choose the database transaction isolation level appropriate for that read.
- Real billing systems often prohibit editing finalized invoices; corrections may instead be credit notes or immutable ledger entries. This exercise concerns editable draft invoices, not accounting policy.

**Hands-on follow-up:** implement the invoice operations in code before adding a database. See [Invoice Table Module on LLDCoding](https://www.lldcoding.com/problems/r2-pattern-table-module) for an interactive practice exercise. LLDCoding is maintained by this repository's owner.
