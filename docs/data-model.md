# Data Model (SQLite)

## 1. Design goals

SQLite should be the durable shared state for the experiment, not merely a final export target. It stores source provenance, candidate opportunities, employer entities, tasks, worker outputs, and verification evidence.

Principles:

- Preserve the original source text or a policy-compliant capture before relying on extracted fields.
- Keep source documents, opportunity claims, and employer entities as separate concepts.
- Never overwrite a previous observation silently; retain observation time and source version where practical.
- Treat uncertain entity matches as candidate links, not automatic merges.
- Keep the schema small enough to change after the first run.

## 2. Suggested entities

### `runs`
One end-to-end search experiment, with profile snapshot, start/end time, and status.

### `tasks`
Queue records for Discovery, Verification, and Direction work. A task has a type, input payload, status, priority, lease, attempt count, and parent task/iteration where relevant.

### `worker_runs`
One execution attempt by one worker. Stores worker role, task ID, start/end, status, model/tool metadata (if available), token or cost estimate (if available), and a short report.

### `source_documents`
One captured public page/post/listing/review. Stores platform, canonical URL, platform-native ID if available, title, author display name only when needed, publication time, capture time, raw text, content hash, and retrieval notes. Avoid storing unnecessary personal data.

### `opportunities`
A normalized job opportunity extracted from one or more source documents. Stores role, city/region, employer name as observed, salary text and normalized range if possible, pay basis, work period, hours, accommodation, meals, fees, recruitment contact reference, freshness, and extraction confidence.

### `entities`
A candidate employer/recruiter/legal entity. It may initially be created from an observed name without asserting that it is a verified legal entity.

### `entity_aliases`
Observed names, abbreviations, branch names, recruiter labels, and other aliases associated with an entity. Each alias link should record its resolution status and supporting evidence. Similar names alone are insufficient to merge legal entities.

### `evidence`
A source-backed item supporting, contradicting, or leaving uncertain a specific claim. It should identify the subject, claim type, source document, excerpt/locator, observed time, and evidence interpretation.

### `verification_reports`
A bounded investigation result for one or more candidates/entities. Includes claim statuses, confidence rationale, unresolved questions, risk signals, and a concise report.

### `strategy_iterations`
One Direction decision cycle: input metrics, chosen search dimensions, budget allocation, rationale, and resulting task IDs.

## 3. Minimal conceptual schema

The following is a starting point, not a frozen migration. Field types and constraints should be adjusted after the first implementation pass.

```sql
PRAGMA foreign_keys = ON;
PRAGMA journal_mode = WAL;

CREATE TABLE runs (
  id              INTEGER PRIMARY KEY,
  name            TEXT NOT NULL,
  profile_json    TEXT NOT NULL,
  status          TEXT NOT NULL DEFAULT 'active',
  created_at      TEXT NOT NULL,
  finished_at     TEXT
);

CREATE TABLE tasks (
  id              INTEGER PRIMARY KEY,
  run_id          INTEGER NOT NULL REFERENCES runs(id),
  parent_task_id  INTEGER REFERENCES tasks(id),
  layer           TEXT NOT NULL CHECK (layer IN ('discovery','verification','direction')),
  task_type       TEXT NOT NULL,
  status          TEXT NOT NULL DEFAULT 'queued',
  priority        INTEGER NOT NULL DEFAULT 0,
  input_json      TEXT NOT NULL,
  output_json     TEXT,
  attempt_count   INTEGER NOT NULL DEFAULT 0,
  max_attempts    INTEGER NOT NULL DEFAULT 2,
  lease_owner     TEXT,
  lease_until     TEXT,
  created_at      TEXT NOT NULL,
  started_at      TEXT,
  finished_at     TEXT,
  error_summary   TEXT
);
CREATE INDEX idx_tasks_claim ON tasks(status, priority DESC, id);

CREATE TABLE worker_runs (
  id              INTEGER PRIMARY KEY,
  task_id          INTEGER NOT NULL REFERENCES tasks(id),
  worker_id        TEXT NOT NULL,
  status           TEXT NOT NULL,
  model_name       TEXT,
  started_at       TEXT NOT NULL,
  finished_at      TEXT,
  input_tokens     INTEGER,
  output_tokens    INTEGER,
  report_json      TEXT,
  error_summary    TEXT
);

CREATE TABLE source_documents (
  id               INTEGER PRIMARY KEY,
  run_id           INTEGER NOT NULL REFERENCES runs(id),
  platform         TEXT NOT NULL,
  platform_item_id TEXT,
  canonical_url    TEXT NOT NULL,
  title            TEXT,
  published_at     TEXT,
  captured_at      TEXT NOT NULL,
  author_label     TEXT,
  raw_text         TEXT,
  content_hash     TEXT,
  capture_method   TEXT,
  retrieval_status TEXT NOT NULL DEFAULT 'captured',
  UNIQUE(platform, platform_item_id)
);
CREATE INDEX idx_sources_platform_time ON source_documents(platform, published_at);
CREATE INDEX idx_sources_hash ON source_documents(content_hash);

CREATE TABLE entities (
  id                        INTEGER PRIMARY KEY,
  run_id                    INTEGER NOT NULL REFERENCES runs(id),
  entity_type               TEXT NOT NULL DEFAULT 'employer',
  canonical_name            TEXT NOT NULL,
  legal_name                TEXT,
  unified_social_credit_code TEXT,
  identity_status           TEXT NOT NULL DEFAULT 'unresolved',
  created_at                TEXT NOT NULL
);

CREATE TABLE entity_aliases (
  id                 INTEGER PRIMARY KEY,
  entity_id          INTEGER NOT NULL REFERENCES entities(id),
  observed_name      TEXT NOT NULL,
  source_document_id INTEGER REFERENCES source_documents(id),
  resolution_status  TEXT NOT NULL DEFAULT 'candidate',
  rationale          TEXT
);

CREATE TABLE opportunities (
  id                    INTEGER PRIMARY KEY,
  run_id                INTEGER NOT NULL REFERENCES runs(id),
  entity_id             INTEGER REFERENCES entities(id),
  source_document_id    INTEGER NOT NULL REFERENCES source_documents(id),
  role_title            TEXT,
  city                  TEXT,
  location_text         TEXT,
  salary_text           TEXT,
  salary_min            REAL,
  salary_max            REAL,
  pay_basis             TEXT,
  work_hours_text       TEXT,
  accommodation_status  TEXT,
  accommodation_text    TEXT,
  meals_text            TEXT,
  fee_text              TEXT,
  work_period_text      TEXT,
  recruitment_status    TEXT NOT NULL DEFAULT 'unknown',
  extraction_confidence TEXT,
  created_at            TEXT NOT NULL
);
CREATE INDEX idx_opportunities_city_role ON opportunities(city, role_title);
CREATE INDEX idx_opportunities_entity ON opportunities(entity_id);

CREATE TABLE evidence (
  id                  INTEGER PRIMARY KEY,
  run_id              INTEGER NOT NULL REFERENCES runs(id),
  subject_type        TEXT NOT NULL,
  subject_id          INTEGER NOT NULL,
  claim_type          TEXT NOT NULL,
  stance              TEXT NOT NULL CHECK (stance IN ('supports','contradicts','context','unknown')),
  source_document_id  INTEGER REFERENCES source_documents(id),
  excerpt             TEXT,
  locator             TEXT,
  observed_at         TEXT NOT NULL,
  source_independence TEXT,
  notes               TEXT
);
CREATE INDEX idx_evidence_subject ON evidence(subject_type, subject_id, claim_type);

CREATE TABLE verification_reports (
  id             INTEGER PRIMARY KEY,
  run_id         INTEGER NOT NULL REFERENCES runs(id),
  task_id        INTEGER REFERENCES tasks(id),
  subject_type   TEXT NOT NULL,
  subject_id     INTEGER NOT NULL,
  report_json    TEXT NOT NULL,
  residual_json TEXT,
  created_at     TEXT NOT NULL
);

CREATE TABLE strategy_iterations (
  id                  INTEGER PRIMARY KEY,
  run_id              INTEGER NOT NULL REFERENCES runs(id),
  iteration_no        INTEGER NOT NULL,
  input_metrics_json  TEXT NOT NULL,
  decision_json       TEXT NOT NULL,
  rationale           TEXT,
  created_at          TEXT NOT NULL,
  UNIQUE(run_id, iteration_no)
);
```

## 4. Important modeling notes

### Raw documents vs opportunities

A single post may mention multiple jobs; multiple posts may refer to the same job. The first version may create one opportunity per clear listing mention and deduplicate later. Do not assume a one-to-one relationship forever. If this becomes material, introduce a join table such as `opportunity_sources`.

### Entity identity

Keep `observed_name` exactly as captured. A company name, store brand, franchise branch, labor agency, and legal employer may be different entities. Store links and roles explicitly rather than collapsing them into one string.

### Claims and evidence

A claim such as “free accommodation” should be evaluated separately from “employer is a registered company.” A report should never use one overall “verified” flag to imply every dimension is verified.

### Queue safety

For concurrent workers, task claiming should use a short transaction (for example `BEGIN IMMEDIATE`) that selects and updates one eligible task atomically. Use leases and expiry recovery. Keep write transactions short; do not hold a SQLite transaction open while a model or browser call runs.

### Large artifacts

Store compact text and structured fields in SQLite. If full HTML, screenshots, or attachments are large, save them in a run-scoped artifact directory and store relative path, hash, and capture metadata in the database. Confirm platform terms before retaining page snapshots or comments.

## 5. Intentionally undecided

- Whether `opportunities` should be split into `job_postings` and normalized `opportunities`.
- Whether evidence should reference individual claims through a dedicated `claims` table.
- How to represent multiple shifts, pay components, and accommodation conditions.
- Whether to store raw comments or only selected relevant excerpts.
- Whether to add FTS5 for local search over captured text.
- Exact identity-resolution status vocabulary and merge/unmerge workflow.
- Whether one run can reuse entities from previous runs or should start with run-scoped entities.
