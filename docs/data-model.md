# Conceptual Data Model

## 1. Core objects

The system distinguishes the material being searched, the job opportunity extracted from it, the organizations involved, and the evidence used to evaluate its claims.

### Run

A complete search experiment for one job-seeker profile. A run contains multiple Direction iterations and all tasks, sources, candidates, and reports generated during that experiment.

### Strategy iteration

One cycle of the Direction layer. It records the search dimensions selected, task budgets, expected results, and the metrics/reports used to make the decision.

### Task

A bounded unit of work assigned to a worker. Tasks belong to one of the three logical queues: Discovery, Verification, or Direction. A task stores its input, budget, state, lease, attempt count, and output references.

### Worker run

One execution attempt of a task. It records the worker identity, start/end time, status, model/tool usage where available, and the compact report produced by that attempt.

### Source document

A page, listing, social post, first-hand account, company page, or other retrieved material. It preserves where information came from, when it was published (if known), when it was captured, and the relevant content.

### Opportunity

A normalized job candidate extracted from one or more source documents. It contains the role, employer as observed, work location, pay description, work period, hours, accommodation, meals, fees, and other job conditions.

A source document and an opportunity are not the same object:

- one post can describe multiple jobs;
- one job can be reposted by multiple accounts or platforms;
- several source documents can add different facts about the same opportunity.

Therefore, the relationship between opportunities and source documents is many-to-many.

### Entity

An organization or named party involved in an opportunity. Useful entity types include legal employer, recruiter, labor-dispatch provider, contractor, brand, and worksite operator.

### Alias

A name as it appears in a source. Keep the observed name even after a possible canonical entity has been identified. An alias can remain unresolved until Verification has enough evidence to link it.

### Claim

A specific assertion about an opportunity or entity, such as “salary is 180 RMB/day”, “staff accommodation is provided”, or “the employing company is X”. Different values for the same claim type remain separate claims until reconciled.

### Evidence

A source-backed observation that supports, contradicts, or contextualizes a claim. Evidence links a claim to a source document and an excerpt or locator.

### Report

A compact output from a worker task. Discovery reports yield and candidate IDs; Verification reports claim-level findings and residuals; Direction reports the next search allocation.

### Residual

An unresolved question that can drive another search or verification task. It links the subject, evidence gap, suggested next action, and priority.

## 2. Main relationships

~~~mermaid
erDiagram
    RUN ||--o{ STRATEGY_ITERATION : contains
    RUN ||--o{ TASK : contains
    STRATEGY_ITERATION ||--o{ TASK : creates
    TASK ||--o{ WORKER_RUN : attempts
    TASK ||--o{ REPORT : produces
    RUN ||--o{ SOURCE_DOCUMENT : captures
    RUN ||--o{ OPPORTUNITY : discovers
    OPPORTUNITY }o--o{ SOURCE_DOCUMENT : supported_by
    ENTITY ||--o{ ENTITY_ALIAS : has
    OPPORTUNITY }o--o| ENTITY : employer
    OPPORTUNITY ||--o{ CLAIM : has
    ENTITY ||--o{ CLAIM : has
    CLAIM ||--o{ EVIDENCE : supported_by
    SOURCE_DOCUMENT ||--o{ EVIDENCE : provides
    REPORT ||--o{ RESIDUAL : identifies
~~~

## 3. Deduplication and entity resolution

Deduplication happens at two different levels.

**Exact deduplication during Discovery**

- platform + platform-native post/listing ID;
- canonical URL;
- content hash for identical captured content;
- normalized exact employer name within the current run.

This is cheap and deterministic. It prevents the same result from consuming worker budget repeatedly.

**Fuzzy matching during Verification**

Different spellings, abbreviations, subsidiaries, brands, agencies, and legal company names are not merged just because they look similar. Candidate matching is performed when an opportunity reaches Verification. The model compares names and supporting attributes, then records a link with its rationale or leaves the relationship unresolved.

This keeps early Discovery fast and reserves expensive identity reasoning for candidates worth investigating.

## 4. Claim-level evidence

Verification should not attach one global “verified” flag to an entire employer or job. Each material field is evaluated independently.

For example, one opportunity may have:

- employer identity: supported;
- vacancy still open: unknown;
- daily pay: advertised, not independently corroborated;
- accommodation: contradicted by a recent first-hand account;
- work hours: unknown.

A report summarizes these claims, but the database keeps the individual evidence links so that later workers can revisit or update one claim without losing the others.

## 5. What each layer reads and writes

| Layer | Reads | Writes |
|---|---|---|
| Discovery | profile snapshot, assigned search task, existing source IDs/hashes | source documents, opportunity candidates, source links, Discovery report |
| Verification | candidate IDs, linked sources, selected entity candidates, verification task | entity links, claims, evidence, Verification report, residuals |
| Direction | profile, iteration metrics, Discovery reports, Verification reports, residuals | next strategy iteration and new tasks |

The exact SQLite schema and task/report payloads are maintained in the implementation-facing [agent data model](../agent/data-model.md).
