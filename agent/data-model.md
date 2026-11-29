# SQLite Schema

This is the implementation-facing schema for the conceptual model in docs/data-model.md.

~~~sql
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

CREATE TABLE tasks (
  id              INTEGER PRIMARY KEY,
  run_id          INTEGER NOT NULL REFERENCES runs(id),
  iteration_id    INTEGER REFERENCES strategy_iterations(id),
  parent_task_id  INTEGER REFERENCES tasks(id),
  layer           TEXT NOT NULL CHECK (layer IN ('discovery','verification','direction')),
  task_type       TEXT NOT NULL,
  status          TEXT NOT NULL DEFAULT 'queued'
                  CHECK (status IN ('queued','leased','running','completed','failed','cancelled','superseded')),
  priority        INTEGER NOT NULL DEFAULT 0,
  input_json      TEXT NOT NULL,
  budget_json     TEXT NOT NULL,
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
CREATE INDEX idx_tasks_claim ON tasks(layer, status, priority DESC, id);
CREATE INDEX idx_tasks_lease ON tasks(status, lease_until);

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
  browser_calls    INTEGER,
  report_json      TEXT,
  error_summary    TEXT
);
CREATE INDEX idx_worker_runs_task ON worker_runs(task_id);

CREATE TABLE source_documents (
  id               INTEGER PRIMARY KEY,
  run_id           INTEGER NOT NULL REFERENCES runs(id),
  platform         TEXT NOT NULL,
  source_type      TEXT NOT NULL,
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
  UNIQUE(run_id, platform, platform_item_id)
);
CREATE INDEX idx_sources_platform_time ON source_documents(run_id, platform, published_at);
CREATE INDEX idx_sources_hash ON source_documents(run_id, content_hash);
CREATE INDEX idx_sources_url ON source_documents(run_id, canonical_url);

CREATE TABLE entities (
  id              INTEGER PRIMARY KEY,
  run_id          INTEGER NOT NULL REFERENCES runs(id),
  entity_type     TEXT NOT NULL,
  normalized_name TEXT NOT NULL,
  canonical_name  TEXT NOT NULL,
  legal_name      TEXT,
  identity_status TEXT NOT NULL DEFAULT 'unresolved',
  created_at      TEXT NOT NULL,
  UNIQUE(run_id, entity_type, normalized_name)
);
CREATE INDEX idx_entities_name ON entities(run_id, normalized_name);

CREATE TABLE entity_aliases (
  id                 INTEGER PRIMARY KEY,
  entity_id          INTEGER REFERENCES entities(id),
  run_id             INTEGER NOT NULL REFERENCES runs(id),
  observed_name      TEXT NOT NULL,
  normalized_name    TEXT NOT NULL,
  source_document_id INTEGER REFERENCES source_documents(id),
  resolution_status  TEXT NOT NULL DEFAULT 'unresolved',
  rationale          TEXT,
  created_at         TEXT NOT NULL
);
CREATE INDEX idx_alias_name ON entity_aliases(run_id, normalized_name);

CREATE TABLE opportunities (
  id                    INTEGER PRIMARY KEY,
  run_id                INTEGER NOT NULL REFERENCES runs(id),
  employer_entity_id    INTEGER REFERENCES entities(id),
  recruiter_entity_id   INTEGER REFERENCES entities(id),
  role_title            TEXT,
  role_category         TEXT,
  city                  TEXT,
  location_text         TEXT,
  salary_text           TEXT,
  salary_min            REAL,
  salary_max            REAL,
  currency              TEXT DEFAULT 'CNY',
  pay_basis             TEXT,
  work_period_text      TEXT,
  work_hours_text       TEXT,
  rest_text             TEXT,
  accommodation_status  TEXT,
  accommodation_text    TEXT,
  meals_text            TEXT,
  fee_text              TEXT,
  recruitment_contact   TEXT,
  freshness_at          TEXT,
  extraction_confidence REAL,
  triage_score          REAL,
  triage_status         TEXT DEFAULT 'pending',
  triage_reason         TEXT,
  created_at            TEXT NOT NULL,
  updated_at            TEXT NOT NULL
);
CREATE INDEX idx_opportunities_location_role ON opportunities(run_id, city, role_category);
CREATE INDEX idx_opportunities_employer ON opportunities(employer_entity_id);
CREATE INDEX idx_opportunities_triage ON opportunities(run_id, triage_status, triage_score DESC);

CREATE TABLE opportunity_sources (
  opportunity_id     INTEGER NOT NULL REFERENCES opportunities(id),
  source_document_id INTEGER NOT NULL REFERENCES source_documents(id),
  relation_type      TEXT NOT NULL DEFAULT 'advertisement',
  excerpt            TEXT,
  created_at         TEXT NOT NULL,
  PRIMARY KEY(opportunity_id, source_document_id)
);

CREATE TABLE claims (
  id               INTEGER PRIMARY KEY,
  run_id           INTEGER NOT NULL REFERENCES runs(id),
  subject_type     TEXT NOT NULL CHECK (subject_type IN ('opportunity','entity')),
  subject_id       INTEGER NOT NULL,
  claim_type       TEXT NOT NULL,
  claim_value      TEXT,
  normalized_value TEXT,
  status           TEXT NOT NULL DEFAULT 'unknown'
                   CHECK (status IN ('supported','advertised','contradicted','unknown','not_applicable')),
  updated_at       TEXT NOT NULL
);
CREATE INDEX idx_claims_subject ON claims(subject_type, subject_id, claim_type);

CREATE TABLE evidence (
  id                  INTEGER PRIMARY KEY,
  claim_id            INTEGER NOT NULL REFERENCES claims(id),
  source_document_id  INTEGER NOT NULL REFERENCES source_documents(id),
  stance              TEXT NOT NULL CHECK (stance IN ('supports','contradicts','context')),
  excerpt             TEXT,
  locator             TEXT,
  observed_at         TEXT NOT NULL,
  independence_key    TEXT,
  notes               TEXT
);
CREATE INDEX idx_evidence_claim ON evidence(claim_id);

CREATE TABLE worker_reports (
  id              INTEGER PRIMARY KEY,
  task_id          INTEGER NOT NULL REFERENCES tasks(id),
  worker_run_id    INTEGER REFERENCES worker_runs(id),
  layer            TEXT NOT NULL,
  summary          TEXT NOT NULL,
  payload_json     TEXT NOT NULL,
  created_at       TEXT NOT NULL
);
CREATE INDEX idx_reports_task ON worker_reports(task_id);

CREATE TABLE residuals (
  id                    INTEGER PRIMARY KEY,
  report_id              INTEGER REFERENCES worker_reports(id),
  run_id                 INTEGER NOT NULL REFERENCES runs(id),
  subject_type           TEXT NOT NULL,
  subject_id             INTEGER NOT NULL,
  claim_type             TEXT,
  question               TEXT NOT NULL,
  source_ids_json        TEXT NOT NULL,
  suggested_actions_json TEXT NOT NULL,
  priority               TEXT NOT NULL DEFAULT 'normal',
  status                 TEXT NOT NULL DEFAULT 'open',
  created_at             TEXT NOT NULL,
  resolved_at            TEXT
);
CREATE INDEX idx_residuals_status ON residuals(run_id, status, priority);
~~~

## Task claiming

Use a short write transaction to claim one eligible task. The transaction should:

1. select the highest-priority queued task for the requested layer;
2. update it to leased/running, set lease owner and expiry, and increment attempt count;
3. return the claimed task.

Use BEGIN IMMEDIATE or an equivalent atomic update pattern. Never hold the transaction open while a model or browser call runs.

Expired leases can be returned to the queue. A task that exhausts its retry budget becomes failed and retains its error summary.

## Persistence behavior

- Store each source document immediately after capture.
- Store extracted opportunities and source links as soon as extraction succeeds.
- Store verification evidence separately from the report that summarizes it.
- Store residuals as rows so Direction can query and schedule them.
- Store worker reports as compact JSON plus a readable summary.
- Large snapshots can be written to a run artifact directory; store the path and content hash in SQLite.
