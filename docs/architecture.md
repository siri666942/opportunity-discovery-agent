# System Architecture

## 1. System shape

The system is a three-layer hierarchical multi-agent workflow. Each layer has its own logical task queue and a pool of workers. All queues and shared results live in one SQLite database.

~~~mermaid
flowchart TB
    U[Job-seeker profile] --> DQ

    subgraph L3[Direction layer]
      DQ[(Direction task queue)]
      DW1[Direction Worker 1]
      DW2[Direction Worker 2]
      DWN[Direction Worker N]
      DQ --> DW1
      DQ --> DW2
      DQ --> DWN
    end

    subgraph L1[Discovery layer]
      SQ[(Discovery task queue)]
      SW1[Discovery Worker 1]
      SW2[Discovery Worker 2]
      SWN[Discovery Worker N]
      SQ --> SW1
      SQ --> SW2
      SQ --> SWN
    end

    subgraph L2[Verification layer]
      VQ[(Verification task queue)]
      VW1[Verification Worker 1]
      VW2[Verification Worker 2]
      VWN[Verification Worker N]
      VQ --> VW1
      VQ --> VW2
      VQ --> VWN
    end

    DB[(SQLite shared state)]

    SW1 -->|source records and candidates| DB
    SW2 -->|source records and candidates| DB
    SWN -->|source records and candidates| DB
    DB -->|candidate batches| VQ
    VW1 -->|evidence and reports| DB
    VW2 -->|evidence and reports| DB
    VWN -->|evidence and reports| DB
    DB -->|metrics, reports, residuals| DQ
    DW1 -->|strategy report and next tasks| DB
    DW2 -->|strategy report and next tasks| DB
    DWN -->|strategy report and next tasks| DB
    DB -->|new search tasks| SQ
~~~

The drawing separates three kinds of work:

- **Planning:** decide where and what to search.
- **Discovery:** find and extract candidate information.
- **Verification:** decide which candidates deserve deeper attention and test their claims against other sources.

The runtime is a thin execution coordinator. It claims tasks, starts workers, enforces concurrency and budgets, records outcomes, and retries failed tasks. It does not decide search strategy; that is the Direction layer's job.

## 2. The three layers

### L1 — Discovery

Discovery turns search instructions into source records and candidate opportunities.

A Discovery Worker receives a bounded task containing a platform, query set, geographic or industry scope, profile snapshot, and processing budget. It then:

1. searches the assigned platform;
2. opens relevant results;
3. reads the page or post;
4. extracts job and employer fields;
5. stores the source and extracted candidate in SQLite;
6. returns source IDs, opportunity IDs, counts, and newly discovered search vocabulary.

**Playwright MCP and extraction belong to the same Discovery Worker in the first implementation.** Playwright is the worker's browser tool, not another agent. The same context that navigates a result reads it and extracts its fields. This avoids passing page content through an unnecessary second agent.

The worker writes each processed item to SQLite as it goes. It does not accumulate hundreds of pages in its prompt and then pass the whole collection upward.

Discovery performs inexpensive normalization and exact deduplication. It preserves employer names as observed. Fuzzy employer matching is deferred until a candidate is important enough to enter Verification.

### L2 — Verification

Verification turns candidate records into evidence-backed assessments.

It has two internal stages:

**A. Candidate triage / rerank**

A higher-capability model reviews compact candidate summaries and ranks them using:

- match to the current job-seeker profile;
- completeness of pay, hours, location, and accommodation information;
- freshness and specificity of the listing;
- whether the candidate adds a new employer, role, city, or source;
- uncertainty or contradictions that make further investigation valuable.

Only candidates with sufficient relevance or information value enter deeper verification. This is also where ambiguous employer names can be compared and tentatively linked.

**B. Cross-source investigation**

Verification Workers receive small batches of selected opportunity and entity IDs. They search for independent material about the employer and the specific job, compare claims across sources, and store evidence at claim level.

Typical claim groups include employer identity, current vacancy, actual role, worksite, compensation, hours, accommodation, meals, deductions, contract, and recruitment channel.

The output is not a single unexplained score. It is a structured report showing which claims are supported, only advertised, contradicted, or still unknown, with evidence references and unresolved questions.

### L3 — Direction

Direction controls the search process.

It receives:

- Discovery yield reports;
- aggregate counts and rankings from SQLite;
- Verification reports;
- unresolved questions and evidence gaps;
- the current job-seeker profile;
- the previous search plan and its outcomes.

It decides:

- which cities and regions to search;
- which industries and roles to expand or reduce;
- which platforms and query families to use;
- which newly discovered terms should become queries;
- which unresolved questions deserve targeted follow-up;
- how many tasks and how much budget to allocate to each direction.

Direction does not read all raw posts by default. It reasons over reports, aggregates, IDs, and short evidence excerpts, then fetches individual records only when a decision requires them.

## 3. Queues, workers, and runtime

There are three logical queues:

| Queue | Task examples | Worker output |
|---|---|---|
| Discovery | platform + query + region + page budget | source IDs, opportunity IDs, yield report |
| Verification | candidate IDs + investigation checklist | rerank, entity links, claim evidence, residuals |
| Direction | latest metrics + reports + residuals | next iteration plan and new tasks |

They can be implemented as one SQLite tasks table with a layer/type field. The queues are logical partitions, not three separate infrastructure products.

The runtime coordinator is deliberately simple:

1. find an eligible queued task;
2. claim it atomically and assign a lease;
3. lease the required browser session when the task needs Playwright;
4. start a worker with the task payload;
5. let the worker persist records and report its result;
6. mark the task complete, failed, or retryable;
7. release the browser session and start another task when a worker slot is available.

A worker lease allows a task to be recovered if a process exits unexpectedly. Model and browser calls happen outside database transactions; transactions are kept short. SQLite has one active writer at a time, so worker writes should be small, transactional, and retryable. A dedicated serialized writer can be added if measured write contention warrants it.

The first implementation can use a single Python runtime with bounded async workers. The worker runtime can be changed later without changing the task and report contracts.

## 4. Worker granularity and context control

The run may process around 1,000 pages, but no worker should receive all 1,000 pages.

Initial working batch sizes:

- Discovery: around 20–30 posts or listings per task.
- Verification: around 1–3 employer entities or a small candidate batch per task.
- Direction: one planning task per iteration, based on aggregates and reports.

These are starting values. The actual limit should consider both item count and token volume. Each task should carry explicit limits such as maximum items, input tokens, output tokens, browser calls, and elapsed time.

For example, 1,000 pages at 20–30 pages per Discovery task becomes roughly 34–50 independent tasks. The queue distributes them across the available worker pool. Each worker persists records incrementally and returns compact references rather than raw page dumps.

## 5. Shared state and information flow

SQLite is the shared source of truth. The database stores:

- run profiles and strategy iterations;
- tasks and worker attempts;
- source documents;
- normalized opportunity records;
- employer/recruiter entities and observed aliases;
- claims and supporting or contradicting evidence;
- worker reports;
- residuals generated by Verification.

The key information path is:

1. Discovery writes a source document.
2. Discovery extracts one or more opportunity candidates from that source.
3. The candidate is linked to its source by ID.
4. Verification selects candidates and gathers additional source documents.
5. Verification creates claim records and links evidence to those claims.
6. Verification writes a report and any residuals.
7. Direction reads aggregate metrics and reports to plan the next iteration.

Raw documents remain in the database or artifact store. Agents pass IDs and compact summaries between tasks.

## 6. Feedback loop and residuals

The feedback loop is the defining behavior of the system:

1. Direction proposes a search space and allocates tasks.
2. Discovery measures what each direction produces.
3. Verification measures which candidates survive reranking and which claims can be corroborated.
4. Verification turns unresolved questions into residuals.
5. Direction uses yield and residuals to alter the next search plan.

A residual is a small, actionable evidence-gap document, not a copy of the source material. It contains a subject ID, unresolved question, why it matters, suggested query or investigation, and priority.

Examples:

- An advert says accommodation is provided, but its location and room arrangement are unknown.
- Two employer names may refer to the same operator, but the relationship has not been established.
- A listing gives a daily amount but does not explain the pay calculation or deductions.
- A first-hand post mentions a recruitment fee, but the employer identity is still unclear.

This is the project's practical form of “backpropagation”: lower layers return measured yield and unresolved evidence gaps; the Direction layer changes the next search tasks.

## 7. Browser and model boundary

In the first version:

- the Discovery Worker is the agent;
- Playwright MCP is its browser tool;
- extraction is performed by that same worker after each page is opened;
- SQLite is where extracted records are persisted;
- the worker report contains IDs and aggregate results.

There is no separate browser agent and no separate extraction agent in the initial design. Each active Discovery Worker uses an assigned Playwright browser context/session. The coordinator owns session allocation and prevents two workers from accidentally sharing one mutable browser context. If multiple logged-in sessions are available, they can be leased to parallel workers as a runtime resource.

If browser navigation later becomes stable and repetitive, browser execution can be moved into deterministic Playwright code while keeping the same Discovery task and output contract. That is an implementation substitution, not a change to the three-layer architecture.

## 8. Current architecture decisions

| Concern | Decision |
|---|---|
| Agent layers | Discovery, Verification, Direction |
| Worker topology | Multiple bounded workers per layer |
| Task queues | Three logical queues represented in SQLite |
| Runtime | Thin coordinator for claiming, dispatch, leases, and retries |
| Browser | Playwright MCP used directly by Discovery Workers |
| Extraction | Same Discovery Worker as browser navigation |
| Exact deduplication | Discovery + SQLite |
| Fuzzy entity resolution | Verification, after candidate triage |
| Candidate reranking | First stage inside Verification |
| Shared context | IDs, structured outputs, reports, and residual documents |
| Feedback | Verification and Discovery reports update Direction's next plan |
| Initial storage | One SQLite database in WAL mode |
