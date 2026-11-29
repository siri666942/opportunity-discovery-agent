# Architecture

## 1. Overview

The design is a **three-layer hierarchical multi-agent search process** backed by one SQLite database.

```mermaid
flowchart TB
    D[Direction layer\nstrategy / query planning]
    V[Verification layer\nemployer and opportunity checks]
    S[Discovery layer\nplatform search / browsing / extraction]
    DB[(SQLite\nsource records · opportunities · entities · tasks · reports)]

    D -->|bounded search tasks| S
    S -->|source IDs + extraction summaries| DB
    S -->|candidate IDs + batch report| V
    V -->|verification tasks / unresolved claims| DB
    V -->|verification report + residuals| D
    DB <--> S
    DB <--> V
    DB <--> D
```

The arrows describe logical work flow, not necessarily direct agent-to-agent messages. SQLite is the durable hand-off point. An agent should usually pass IDs and concise reports rather than raw page contents or its full conversation history.

## 2. Layer responsibilities

### L1 — Discovery

**Objective:** maximize the discovery of relevant, potentially suitable opportunities across a broad search space.

Responsibilities:

- Execute search tasks over approved platforms and public sources.
- Use browser automation to search, navigate, inspect, and capture pages.
- Extract a first-pass structured representation of each relevant listing or experience.
- Store the raw/normalized source record and its provenance.
- Create or update candidate opportunity records.
- Report counts, candidate IDs, coverage, errors, and promising query expansions.

A Discovery Worker may use Playwright MCP and perform extraction in the same model context. This is the preferred first implementation because the current operating mode is MCP-driven and page understanding may require adaptive interaction. **Do not introduce a separate extraction agent merely for architectural symmetry.**

If repeated browser actions become stable and tool/context overhead is measurable, the collection step may later move into deterministic Playwright code, while model-based extraction remains a separate step. MCP and code-driven Playwright can coexist by platform or task type.

Discovery does not need to resolve every employer alias. It should preserve the employer name exactly as presented and attach the source. Exact deduplication is fine; ambiguous identity resolution belongs in Verification.

### L2 — Verification

**Objective:** reduce uncertainty about selected employers and opportunities using independent, attributable evidence.

Responsibilities:

- Receive bounded batches of candidate opportunity/entity IDs.
- Search for independent corroboration or contradiction.
- Resolve employer identity only when evidence is sufficient.
- Check distinct claims separately: employer identity, job existence, pay, pay calculation, work hours, accommodation, meals, fees/deposits, contract, insurance/social security where relevant, and recruitment channel.
- Record evidence, confidence, contradictions, unknowns, and next actions.
- Return a concise report plus unresolved questions (“residuals”) to Direction.

A Verification Worker should normally investigate a small number of employers per task (initial working range: 1–3), not an unbounded list. The actual batch size should be tuned from context consumption and investigation quality.

### L3 — Direction

**Objective:** allocate the next search effort where it is most likely to produce additional qualified opportunities while preserving exploration of unknown areas.

Responsibilities:

- Maintain the job-seeker profile and hard constraints.
- Generate and revise search dimensions: city, industry, role, platform, seasonality, employer type, and query wording.
- Allocate task budgets to Discovery Workers.
- Read aggregate reports and unresolved questions rather than raw material by default.
- Identify high-yield, low-yield, under-explored, and high-risk directions.
- Turn verification residuals into targeted follow-up searches.
- Stop or redirect search when marginal yield falls or enough qualified opportunities exist.

Direction is not a static prompt expander. It should learn the vocabulary and structure of the opportunity space from what Discovery finds. For example, a discovered term such as “雪季工” or “员工公寓” can become a new query family.

## 3. Worker topology and queues

Each layer may have multiple workers. The first version does not need a separate message broker: SQLite can store task state and act as a lightweight queue.

Logical task types:

- `discover`: execute one bounded search plan;
- `verify`: investigate one bounded set of candidates;
- `plan`: produce the next search allocation from aggregate state and reports.

Workers claim tasks, execute them, persist outputs, and mark tasks complete or failed. A worker report is a durable record linked to the task and the IDs it processed.

The task queue should support:

- atomic claiming so two workers do not process the same task accidentally;
- lease expiry so a crashed worker does not hold a task forever;
- bounded retries and explicit terminal failure;
- attempt count and error summary;
- idempotent writes where practical;
- cancellation or superseding of stale tasks.

Exact scheduling and process orchestration are intentionally left open. A single Python process with multiple async workers may be sufficient for the first run; separate processes can be introduced if browser sessions or model calls require isolation.

## 4. Shared persistence

SQLite is the initial source of truth for:

- task queue and worker runs;
- raw source records and retrieval metadata;
- extracted opportunities;
- employer entities and aliases;
- claim-level evidence;
- verification reports and residuals;
- search iterations and strategy decisions.

Large page snapshots, screenshots, or attachments may be stored as files with a path and hash in SQLite rather than as large database blobs. Whether full page snapshots are retained depends on platform terms, storage cost, and whether the material is needed for reproducibility.

## 5. Context and information boundaries

- Discovery Worker: sees its assigned query/task and the pages it is currently processing. It writes source records and concise structured outputs.
- Verification Worker: sees a bounded candidate packet and can retrieve linked evidence. It does not inherit Discovery conversation history.
- Direction Agent: sees profile, aggregate metrics, worker reports, high-level candidate summaries, and residuals. It retrieves raw evidence only when a decision requires it.

The upper layer should receive **reports and references**, not a concatenation of all lower-layer transcripts.

## 6. Feedback loop

The control loop is:

1. Direction proposes search tasks.
2. Discovery returns source and opportunity yield.
3. Verification returns corroboration, contradictions, risk, and unknowns.
4. Direction updates priorities and creates the next task batch.

The “backpropagation” analogy is useful informally, but this is not literal gradient descent: search directions are mostly discrete choices and there is no differentiable objective. It is closer to iterative black-box optimization or a bandit-style allocation problem.

Direction should balance:

- **exploitation:** more searches in directions already producing qualified opportunities;
- **exploration:** reserve budget for new industries, regions, query terms, and sources so early noise does not prematurely narrow the search.

## 7. Initial architecture decisions

| Decision | Initial choice | Why | Revisit when |
|---|---|---|---|
| Logical layers | Discovery / Verification / Direction | Matches the task and feedback loop | A real run shows a responsibility is overloaded |
| Persistence | SQLite | Simple, inspectable, sufficient for a one-off experiment | Concurrent writes or scale become a measured bottleneck |
| Queue | SQLite task table | Avoid a separate broker for the first run | Multiple machines or high-throughput scheduling are required |
| Browser + extraction | Same Discovery Worker when using MCP | Avoid needless agent boundary and hand-off | Stable collection code or context overhead justifies separation |
| Entity resolution | Mostly Verification | Avoid premature or unsupported merges | Candidate volume makes pre-clustering necessary |
| Worker communication | IDs + structured reports | Controls context growth and preserves provenance | A richer artifact protocol is needed |
