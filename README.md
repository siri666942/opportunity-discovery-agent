# Opportunity Discovery Agent

> A small, evidence-oriented multi-agent workflow for discovering and validating real-world opportunities.

**Status:** design notes / first field experiment. This repository documents an implementation direction; it is not yet a production system.

## Why

Many people do not lack willingness to work; they lack access to broad, current, and trustworthy information. Job listings are fragmented across recruiting platforms, social media, company pages, local employment services, and first-hand worker accounts. A job seeker with limited time, experience, or bargaining power may not know which industries and cities to search, or how to verify what a listing promises.

This project tests whether a bounded multi-agent workflow can improve that information position through:

1. broad discovery across platforms, cities, industries, and query formulations;
2. independent verification of employers and opportunities using cross-source evidence;
3. feedback-driven adjustment of the next search direction.

The first field experiment is a cross-city winter-break job search for a university student. The initial constraints are configurable, not hard-coded into the architecture:

- full-time temporary work during winter break;
- accommodation is a hard requirement;
- no specialist skills assumed; communication and Mandarin are strengths;
- beijing,tianjin or cites around these are all ok,distant chances with higher payment is considerable too;
- safety, lawful employment, and transparent pay take priority over headline salary.

## Core architecture

The system has **three logical layers**. Each layer may have multiple bounded workers. SQLite is the shared persistence layer and the initial task queue.

- **Discovery:** search, browse, capture source material, and extract candidate opportunities.
- **Verification:** investigate selected employers and opportunities using cross-source evidence; record what is verified, claimed, contradicted, or still unknown.
- **Direction:** inspect aggregate results and unresolved questions, then create the next batch of search tasks (cities, industries, roles, platforms, and query variants).

Workers communicate through task records, source IDs, structured outputs, and short reports—not by copying entire conversation histories between agents.

See [Architecture](docs/architecture.md), [Worker Protocol](docs/worker-protocol.md), and [Data Model](docs/data-model.md).

## Important design principles

- **Do not confuse a listing with a fact.** “Accommodation provided” in an advert is a recruiter claim until independently confirmed.
- **Keep provenance.** Every material assertion in a report should point to a source record and, where possible, an exact excerpt.
- **Bound context.** Workers receive finite batches and token/tool budgets. Raw material stays in SQLite or files; summaries move between layers.
- **Separate discovery from identity resolution.** Discovery records the names as written. Verification resolves aliases only when evidence supports the link.
- **Unknown is a valid result.** Absence of complaints is not proof of safety; a missing field is not a negative finding.
- **Optimize for qualified opportunities, not page counts.** More scraped pages do not automatically mean better search.
- **Keep a human in the loop.** The system can research and recommend; the job seeker decides whether to contact, travel, sign, or accept.
- **Do not bypass platform controls.** Respect platform terms, access limits, authentication boundaries, and privacy. Do not evade CAPTCHAs, rate limits, or account restrictions.

## Initial scope

### In scope

- Publicly accessible job listings and public first-hand experiences.
- Multi-platform, multi-city, multi-industry search.
- Structured extraction of role, employer, location, pay, hours, accommodation, meals, contract type, fees, and source freshness.
- Employer/opportunity deduplication and evidence-linked verification.
- A small feedback loop that changes subsequent search tasks.
- A final shortlist with source links, confidence, unresolved questions, and contact checklist.

### Out of scope for the first experiment

- Building a public job marketplace or user-facing web application.
- Automatic applications, messaging, calls, payments, or contract signing.
- Circumventing platform access controls or collecting private data.
- A generalized long-running autonomous agent platform.
- Claiming legal conclusions from incomplete evidence.

## Suggested first-run deliverable

A concise report containing:

1. 5–10 candidate opportunities worth contacting;
2. the legal employer / recruiter identity as far as it can be established;
3. evidence for pay, accommodation, hours, and fees;
4. risk signals and unresolved questions;
5. original links and the date each source was checked;
6. a practical contact script and a pre-departure checklist.

A successful browser run is not the success criterion. The real outcome is a suitable offer, safe arrival, actual work, and wages received.

## Repository map

```text
.
├── README.md
├── docs/
│   ├── architecture.md
│   ├── data-model.md
│   ├── worker-protocol.md
│   ├── discovery-and-feedback.md
│   ├── verification-and-safety.md
│   ├── experiment-plan.md
│   └── open-questions.md
└── prompts/
    ├── discovery-worker.md
    ├── verification-worker.md
    └── direction-agent.md
```

## Current status

The architecture and contracts are intentionally more complete than the implementation. Exact platform adapters, final SQLite DDL, worker orchestration mechanics, concurrency limits, and scoring weights remain open until a small end-to-end run reveals the actual bottlenecks.
