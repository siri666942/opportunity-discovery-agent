# Worker Protocol

## 1. Purpose

Workers are intentionally small, bounded units of work. They do not share full conversation histories. They coordinate through SQLite task records, source/opportunity IDs, structured outputs, and concise reports.

The protocol should make it possible to replace a model, browser method, or orchestration approach without changing the meaning of stored results.

## 2. Common task envelope

A task should carry enough context to act independently, but not the entire project history.

```json
{
  "task_id": 103,
  "run_id": 1,
  "layer": "discovery",
  "task_type": "search_query_batch",
  "objective": "Find winter-break hotel jobs that provide staff accommodation",
  "constraints": {
    "work_period": "winter break, temporary full-time",
    "accommodation_required": true,
    "target_daily_income_rmb": [100, 200],
    "cities": ["open nationwide"],
    "experience": "no specialist experience required"
  },
  "search_plan": {
    "platforms": ["xiaohongshu", "boss", "public_web"],
    "queries": ["酒店寒假工包住", "酒店短期工员工宿舍", "度假村寒假招聘包吃住"],
    "max_items": 25
  },
  "budgets": {
    "max_documents": 25,
    "max_tool_calls": null,
    "max_context_tokens": null,
    "deadline_minutes": null
  },
  "output_contract": "discovery-worker-v1"
}
```

Unknown budget fields may remain null until measured. A worker must report when a budget was reached or when platform access prevented completion.

## 3. Discovery Worker

### Input

- one bounded search plan;
- current job-seeker constraints;
- allowed platform/source list;
- maximum documents or page budget;
- existing IDs or hashes to avoid duplicate capture where available.

### Work

1. Search the assigned platform/query set.
2. Open relevant results and capture permitted content.
3. Preserve the original URL, platform item ID, publication time (if available), capture time, and retrieval method.
4. Extract candidate job fields without upgrading recruiter claims into verified facts.
5. Store source and opportunity records.
6. Suggest new search terms only when grounded in observed language or patterns.

### Output

A short batch report containing:

- task and worker IDs;
- queries and sources attempted;
- items seen, captured, skipped, and failed;
- new source IDs and opportunity IDs;
- new employer names as observed;
- relevant/irrelevant counts;
- emerging terms, cities, industries, and roles;
- access or data-quality issues;
- suggested follow-up queries.

Discovery should not perform deep employer investigation unless the task explicitly asks for a small targeted check.

## 4. Verification Worker

### Input

- a bounded list of opportunity/entity IDs;
- linked source records and excerpts;
- verification checklist;
- investigation budget and permitted sources.

### Work

Investigate claims separately. At minimum consider:

1. employer/recruiter identity;
2. whether the job and current vacancy exist;
3. actual work location and role;
4. pay amount, basis, deductions, and payment schedule;
5. working hours, shifts, overtime, and rest;
6. accommodation availability, cost, location, room arrangement, and safety;
7. meals and other deductions;
8. deposits, training fees, uniforms, medical checks, insurance, and other upfront or recurring charges;
9. contract type and actual employing entity;
10. credible first-hand reports, complaints, and counter-evidence.

### Claim status vocabulary

Use a claim-level status, not one global employer score:

- `verified`: supported by sufficiently direct and independent evidence for the specific claim;
- `claimed`: stated by recruiter/employer but not independently corroborated;
- `contradicted`: credible evidence conflicts with the claim;
- `unknown`: evidence is absent or insufficient;
- `not_applicable`: claim does not apply.

A lack of negative search results must remain `unknown`, not `verified_safe`.

### Output

- claim-by-claim status;
- evidence IDs and short excerpts;
- entity-resolution decision and rationale;
- risk signals and severity rationale;
- unresolved questions / residuals;
- recommended direct questions for the recruiter;
- confidence limitations and search coverage.

## 5. Direction Agent

### Input

- job-seeker profile and hard constraints;
- aggregate run metrics;
- Discovery batch reports;
- Verification reports and residuals;
- previous strategy iteration and task outcomes.

### Work

1. Identify directions with high and low marginal yield.
2. Identify under-explored regions, sectors, and query vocabularies.
3. Convert unresolved verification residuals into specific follow-up tasks.
4. Allocate a new bounded batch of Discovery and Verification tasks.
5. Explain why the allocation changed.
6. Preserve some exploration budget for new directions.

### Output

A strategy decision document containing:

- current hypotheses about opportunity-rich directions;
- next queries/platforms/cities/industries/roles;
- task budgets and priorities;
- directions to reduce or stop, with rationale;
- residuals selected for follow-up;
- exploration vs exploitation allocation;
- stop conditions.

## 6. Context isolation and hand-off rules

- Never pass a worker's entire transcript to another worker by default.
- Store raw source material once; pass source IDs and short excerpts.
- Reports should be concise and structured. Large evidence packets are retrieved only by the worker that needs them.
- A worker should not read unrelated candidates “for context” unless the task requires comparison.
- Every material conclusion must link to a source ID or be explicitly labeled as inference.
- The upper layer may request a specific source record by ID; it should not receive all raw documents automatically.

## 7. Batch sizing

Initial hypotheses, to be measured rather than treated as constants:

- Discovery: approximately 20–30 posts/listings per task, adjusted for page size and tool-call cost.
- Verification: approximately 1–3 employer entities per task.
- Direction: one planning task per iteration, using aggregates and concise reports.

The true limit is not just item count. A short listing and a long first-person complaint can have very different context costs. Track approximate input tokens, output tokens, browser tool calls, and elapsed time when possible.

## 8. Failure and retry semantics

- Distinguish `no_results`, `access_blocked`, `rate_limited`, `login_required`, `parse_failed`, `tool_error`, and `worker_timeout`.
- Do not retry indefinitely. Use bounded attempts and backoff.
- A failed browser operation should not silently become an empty search result.
- If the same source was already captured, avoid duplicating it; record a new observation only if the content changed or freshness matters.
- A task that partially completed should report completed IDs and the remaining work.
