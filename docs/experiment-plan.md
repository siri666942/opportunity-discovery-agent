# First Field Experiment Plan

## 1. Objective

Test whether a three-layer multi-agent search workflow can find a broader and more reliable set of suitable winter-break jobs for one real job seeker than a narrow, manual, single-platform search.

The project is not successful merely because it captures many listings. It should help the job seeker identify and pursue opportunities that are real, suitable, and safer to accept.

## 2. Initial job-seeker profile

Working profile, to be confirmed before execution:

- university student;
- winter-break full-time temporary work;
- open to cities nationwide;
- accommodation required because campus housing is unavailable during the break;
- target income around RMB 100–200/day;
- no specialist skills assumed;
- good Mandarin and communication skills;
- female, so accommodation privacy, gender arrangements, and late-shift transport require explicit checks.

Do not put the person's name, phone number, student ID, exact dormitory, or other identifying data into this repository.

## 3. Search hypotheses

Initial industry hypotheses:

- hotels, resorts, and guesthouses;
- ski resorts and winter tourism;
- hot springs and holiday resorts;
- scenic areas and theme parks;
- restaurants and chain catering;
- retail and seasonal promotion;
- logistics, warehousing, and sorting;
- factories and short-term production roles;
- event operations and temporary reception.

These are hypotheses, not pre-ranked conclusions. Direction should update them from measured yield and verification outcomes.

## 4. First run workflow

### Step A — Confirm profile

Confirm dates, minimum acceptable pay, accommodation requirements, acceptable work types, travel constraints, and safety boundaries with the job seeker.

### Step B — Seed search tasks

Create bounded tasks across platforms, industry families, and query families. Do not make one giant “search everything” task.

### Step C — Discovery

Use Playwright MCP initially where adaptive page interaction is useful. A Discovery Worker can search, browse, extract, and persist results in one context. Consider deterministic Playwright code only after a stable repeatable interaction path is identified.

### Step D — Batch extraction and persistence

Save source documents and structured opportunity records to SQLite. Keep source IDs, URLs, timestamps, and excerpts. Avoid passing raw documents to Direction.

### Step E — Candidate selection

Deduplicate exact records and group obvious candidates. Do not force ambiguous employer-name matches at this stage.

### Step F — Verification

Assign small batches of candidates to Verification Workers. Check employer identity, vacancy, pay, hours, accommodation, fees, contract, and worker reports separately.

### Step G — Direction update

Review marginal yield, risk, coverage gaps, and residuals. Generate the next round of searches, including new vocabulary discovered from the sources.

### Step H — Human outreach

The job seeker contacts the most promising employers, asks the standardized questions, and records replies. The agent may draft questions but should not impersonate the job seeker or send messages without explicit authorization.

### Step I — Outcome tracking

Record application, response, interview, offer, acceptance, arrival, actual work conditions, and first wage receipt. Distinguish reported offer from verified employment outcome.

## 5. Suggested first-run scale

These are initial operating hypotheses, not fixed requirements:

- capture up to roughly 1,000 relevant source records if the platform and time budget allow;
- process Discovery in bounded batches (e.g. 20–30 documents per worker task);
- select a manageable set of employers for deeper verification (e.g. around 20);
- produce a shortlist of approximately 5–10 opportunities for human contact.

If 300 records already yield enough high-quality candidates, stop broad collection and spend effort on verification. Do not optimize for the 1,000-record target at the expense of quality.

## 6. Evaluation

Record both process and real-world outcomes.

### Discovery metrics

- queries attempted;
- results seen and documents captured;
- unique documents and duplicate rate;
- candidate opportunities and unique employer candidates;
- hard-constraint match rate;
- marginal qualified yield by platform/query/industry/city;
- elapsed time, tool calls, and approximate model token usage where available.

### Verification metrics

- candidates investigated;
- claims verified, claimed, contradicted, or unknown;
- evidence sources per candidate;
- independent corroboration vs reposts;
- risk signals discovered;
- time per investigation;
- unresolved residuals.

### Real-world outcomes

- employer contacts made;
- valid replies;
- interviews;
- offers;
- offers matching hard constraints;
- accepted offer;
- arrival and actual accommodation conditions;
- actual hours and deductions;
- first wage received.

### Comparison baseline

If comparing with manual search, define the baseline before the Agent run: same job-seeker profile, a fixed time budget, and a recorded set of platforms/queries. Do not retrospectively compare Agent output with an unrecorded impression of what a person might have found.

One job seeker is a useful field pilot but not enough to establish general causal effectiveness for all job seekers. Report the result as a case study and document confounders.

## 7. Stop criteria

Pause broad discovery and move to human outreach when:

- there are enough candidates meeting hard constraints for meaningful comparison;
- the next search batches produce very few new qualified opportunities;
- unresolved questions require direct employer confirmation;
- platform restrictions prevent further responsible collection;
- a candidate presents a hard safety or legality concern.

## 8. Final deliverable

A ranked shortlist with:

- employer and legal entity status;
- role and exact worksite;
- pay and calculation basis;
- hours and rest;
- accommodation and meal conditions;
- fees/deductions;
- evidence and source links;
- claim statuses and risk notes;
- unresolved questions;
- contact script and next action.

The final outcome report should state what happened after contact, not just what the web pages said.
