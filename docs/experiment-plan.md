# First Field Experiment

## 1. Objective

Test whether the three-layer workflow can discover a broader and more reliable set of suitable winter-break jobs than a narrow, manual, single-platform search.

The real outcome is a useful shortlist that leads to valid employer conversations and a suitable job—not simply a large collection of posts.

## 2. Job-seeker profile

Current working profile:

- university student;
- winter-break full-time work;
- no specialist skills assumed;
- Mandarin and communication skills are strengths;
- accommodation required;
- Beijing, Tianjin, and surrounding cities are natural starting regions;
- more distant cities are eligible when compensation or the overall package makes relocation worthwhile;
- no fixed daily-income threshold: compare pay with working hours, accommodation, meals, deductions, and travel cost.

## 3. Initial search hypotheses

- hotels, resorts, and guesthouses;
- ski resorts and winter tourism;
- hot springs and holiday resorts;
- scenic areas and theme parks;
- restaurants and chain catering;
- retail and seasonal promotion;
- logistics, warehousing, and sorting;
- factories and short-term production roles;
- event operations and temporary reception.

These are starting hypotheses. Direction should change their priority as search and verification results accumulate.

## 4. First run workflow

1. **Create run:** store the current profile and search period.
2. **Seed tasks:** Direction creates bounded tasks across platforms, regions, industries, and query families.
3. **Discover:** multiple Discovery Workers use Playwright MCP, search and open results, extract each page, and persist it to SQLite.
4. **Deduplicate:** exact source and employer-name deduplication reduces repeated work.
5. **Rerank:** Verification's triage stage selects candidates by profile fit, information value, freshness, and investigation priority.
6. **Verify:** workers investigate small candidate batches and cross-check employer identity and job-condition claims.
7. **Report:** Verification stores evidence, reports, and residuals.
8. **Adjust:** Direction uses yield and residuals to create the next iteration.
9. **Shortlist:** produce a concise set of opportunities with original links, pay, hours, accommodation, employer identity, evidence, and unresolved questions.

## 5. Initial scale

A useful first scale target is up to around 1,000 source pages across the whole run.

The work is divided into bounded tasks rather than loaded into one context:

- Discovery: start around 20–30 pages per task.
- Verification: start around 1–3 employer entities or a small candidate batch per task.
- Direction: one planning task per iteration.

At 20–30 pages per Discovery task, 1,000 pages becomes roughly 34–50 tasks. The number of concurrently active workers is a runtime setting and can be increased after observing browser stability, model latency, and database write behavior.

If an early batch already yields enough strong candidates, allocate more effort to Verification rather than continuing to collect pages for the sake of reaching a count.

## 6. Evaluation

### Discovery

- queries and platforms attempted;
- pages captured and unique source count;
- duplicate rate;
- opportunity candidates extracted;
- profile-fit candidates;
- yield by platform, region, industry, role, and query family;
- worker time, browser calls, and model tokens where available.

### Verification

- candidates reranked and investigated;
- unique employer identities resolved;
- claims supported, contradicted, advertised-only, or unknown;
- independent sources per candidate;
- useful residuals generated;
- investigation time per candidate.

### Real-world result

- employers contacted;
- valid replies;
- interviews;
- offers;
- offers matching the profile;
- accepted offer;
- actual work and accommodation conditions;
- actual hours, deductions, and wage received.

### Baseline comparison

If comparing with manual search, record a fixed manual-search time budget, platforms, queries, and resulting candidates before the Agent run. Compare the breadth and quality of the candidate set, the time required, and the number of opportunities that survive verification.

## 7. Final output

A ranked shortlist containing:

- role and worksite;
- employer and recruiter identities;
- compensation and calculation basis;
- hours, shifts, and rest;
- accommodation and meals;
- deductions and required purchases;
- source links and capture dates;
- claim-level evidence and unresolved questions;
- suggested next contact action.
