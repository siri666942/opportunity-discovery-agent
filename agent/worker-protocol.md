# Worker Protocol

## 1. Task envelope

Every worker receives a bounded task. The payload contains the objective, profile snapshot, search or investigation scope, input record IDs, and explicit budgets.

~~~json
{
  "task_id": 103,
  "run_id": 1,
  "iteration_id": 2,
  "layer": "discovery",
  "task_type": "search_query_batch",
  "parent_task_id": null,
  "objective": "Find winter-break jobs with staff accommodation",
  "profile": {
    "work_period": "winter break, full-time temporary",
    "regions": ["Beijing", "Tianjin", "surrounding cities"],
    "relocation": "consider farther cities when the overall package justifies it",
    "accommodation_required": true,
    "skills": ["Mandarin", "communication"],
    "specialist_skills_required": false
  },
  "search_scope": {
    "platform": "xiaohongshu",
    "queries": ["酒店寒假工包住", "酒店短期工员工宿舍"],
    "industry": ["hotel", "resort"],
    "role": ["front desk", "service"],
    "location": ["Beijing", "Tianjin", "nearby"]
  },
  "input_refs": {
    "source_ids": [],
    "opportunity_ids": [],
    "entity_ids": [],
    "residual_ids": []
  },
  "budget": {
    "max_items": 25,
    "max_input_tokens": 12000,
    "max_output_tokens": 2500,
    "max_browser_calls": 100,
    "timeout_seconds": 1800
  }
}
~~~

Budget values are initial defaults and should be configurable per task. Item count and token budget both matter.

## 2. Discovery Worker

### Input

- one platform/query/location/industry task;
- profile snapshot;
- item, token, browser-call, and time budgets;
- source IDs or hashes already captured.

### Execution

1. Search the assigned query set.
2. Open relevant results using Playwright MCP.
3. Read and extract each page in the same worker context.
4. Persist the source document immediately.
5. Extract one or more opportunity candidates from the source.
6. Persist opportunity records and source links.
7. Continue until the task budget is reached.
8. Return a compact report containing IDs and aggregate results.

### Output contract

~~~json
{
  "task_id": 103,
  "status": "completed",
  "metrics": {
    "queries_attempted": 2,
    "results_seen": 40,
    "documents_captured": 23,
    "duplicates_skipped": 5,
    "opportunities_extracted": 17
  },
  "source_ids": [101, 102, 103],
  "opportunity_ids": [201, 202, 203],
  "observed_employer_names": ["Example Hotel", "Example Service Co."],
  "new_terms": ["员工公寓", "雪季工"],
  "next_search_suggestions": ["Example Hotel 招聘 员工宿舍"],
  "errors": []
}
~~~

A failed page, a blocked page, an irrelevant result, and an empty search are different outcomes. Report them separately.

## 3. Verification Worker

Verification has a triage stage and an investigation stage.

### Triage input

- a bounded set of opportunity IDs;
- profile snapshot;
- compact source summaries;
- rerank budget.

### Triage output

~~~json
{
  "selected_opportunity_ids": [201, 203],
  "deferred_opportunity_ids": [202],
  "rankings": [
    {
      "opportunity_id": 201,
      "priority": "high",
      "fit_reason": "Accommodation and role are clearly described; location fits the profile",
      "information_value": "Employer identity and pay calculation can likely be checked"
    }
  ]
}
~~~

### Investigation input

- selected opportunity/entity IDs;
- linked source IDs;
- claim checklist;
- source-search and token budgets.

### Investigation output

~~~json
{
  "task_id": 204,
  "status": "completed",
  "entity_links": [
    {
      "observed_name": "Example Hotel",
      "entity_id": 31,
      "resolution": "linked",
      "rationale": "Official site and recruitment notice identify the same legal operator"
    }
  ],
  "claims": [
    {
      "subject_type": "opportunity",
      "subject_id": 201,
      "claim_type": "accommodation",
      "status": "supported",
      "evidence_ids": [501, 502],
      "summary": "Two independent sources describe staff accommodation"
    }
  ],
  "residual_ids": [701],
  "report": "Candidate 201 has a corroborated accommodation claim; pay calculation remains unresolved."
}
~~~

Claim statuses:

- supported: sufficient evidence supports the specific claim;
- advertised: the claim appears in a recruiter/employer listing but has no independent support yet;
- contradicted: credible evidence conflicts with the claim;
- unknown: available evidence is insufficient;
- not_applicable: the claim does not apply.

## 4. Direction Agent

### Input

- profile snapshot;
- current strategy iteration;
- aggregate search metrics;
- Discovery reports;
- Verification reports;
- residuals;
- existing task coverage.

### Output contract

~~~json
{
  "iteration_no": 3,
  "summary": "Hotel and resort searches produced the strongest accommodation matches; logistics results were mostly missing dormitory details.",
  "actions": [
    {
      "action": "expand",
      "dimension": "industry",
      "value": "ski resorts",
      "reason": "Several relevant seasonal roles appeared in the previous batch"
    },
    {
      "action": "deepen",
      "dimension": "residual",
      "value": 701,
      "reason": "Accommodation location is a decisive unknown"
    },
    {
      "action": "explore",
      "dimension": "location",
      "value": "Hebei and Northeast China",
      "reason": "Seasonal demand may produce a better total package"
    }
  ],
  "tasks_created": [
    {
      "layer": "discovery",
      "task_type": "search_query_batch",
      "search_scope": {
        "platform": "boss",
        "queries": ["滑雪场 寒假工 包住", "度假村 雪季工 员工宿舍"]
      },
      "budget": {
        "max_items": 25,
        "max_input_tokens": 12000
      }
    }
  ],
  "tasks_reduced": [],
  "residuals_selected": [701]
}
~~~

Direction should create actual task records from this plan. It should not only return prose.

## 5. Residual contract

A residual is a compact unresolved question that can generate a targeted task.

~~~json
{
  "residual_id": 701,
  "subject_type": "opportunity",
  "subject_id": 201,
  "claim_type": "accommodation",
  "question": "Where is the staff accommodation and how many people share a room?",
  "source_ids_checked": [101, 109],
  "why_it_matters": "Accommodation is a hard requirement in the current profile",
  "suggested_actions": [
    "Search the employer name with 员工宿舍 and 公寓",
    "Check first-hand worker posts for the same worksite"
  ],
  "priority": "high",
  "status": "open"
}
~~~

## 6. Task state machine

~~~text
queued
  |
  v
leased -> running -> completed
  |          |
  |          +----> failed
  |
  +---- lease expires ----> queued
~~~

A task may also be cancelled or superseded by a later Direction iteration.

The coordinator claims tasks atomically, assigns a lease, and increments the attempt count. Expired leases are eligible for recovery. Model/browser work runs outside SQLite transactions.

## 7. Context and batch boundaries

Initial working limits:

- Discovery: 20–30 pages per task.
- Verification: 1–3 employer entities or a similarly small candidate batch.
- Direction: aggregate metrics and compact reports for one iteration.

Every worker reads full source material only when needed. Cross-layer hand-offs use IDs, structured payloads, and short reports. A worker never receives all 1,000 captured pages as one prompt.

The coordinator should record item counts, token usage when available, browser calls, elapsed time, and task outcome. Batch sizes can then be adjusted using actual context and throughput measurements.
