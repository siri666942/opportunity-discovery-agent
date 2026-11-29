# Opportunity Discovery Agent

A multi-agent system for discovering, ranking, and verifying real-world job opportunities across platforms and cities.

## Project objective

Use large-scale information discovery and cross-source verification to improve the opportunity set available to an ordinary job seeker.

The first experiment is a winter-break full-time job search. The system should search broadly, turn scattered posts and listings into structured candidates, investigate the strongest candidates, and continuously adjust where it searches next.

## Current search profile

- University student; no specialist skill requirement.
- Winter-break full-time work.
- Beijing, Tianjin, and surrounding cities are natural starting regions.
- More distant cities are also candidates when compensation or the overall package makes relocation worthwhile.
- Accommodation is required.
- Mandarin and communication skills are strengths.
- No fixed daily-income threshold: compare the complete package, including pay, hours, accommodation, meals, deductions, and travel cost.

These are experiment inputs. The architecture accepts a different profile without changing the system.

## Architecture at a glance

The system has three agent layers:

1. **Discovery** — searches platforms, browses results, extracts listings and first-hand reports, and writes structured records.
2. **Verification** — reranks candidates, investigates employer identity and job conditions, cross-checks claims, and records evidence.
3. **Direction** — reads aggregate yield and verification reports, then changes search terms, cities, industries, roles, platforms, and task budgets.

A thin runtime coordinates worker pools and task execution. SQLite stores tasks, sources, opportunities, entities, evidence, reports, and strategy iterations. Playwright MCP is a tool used by Discovery Workers; browsing and first-pass extraction happen in the same worker.

The main loop is:

**Direction → Discovery → SQLite → Verification → reports and residuals → Direction**

See [System Architecture](docs/architecture.md) for the complete flow.

## Repository layout

- [docs/](docs/) — human-readable system architecture, data relationships, search strategy, verification model, and experiment design.
- [agent/](agent/) — implementation-facing contracts, SQLite schema, worker protocols, and prompts for Codex and runtime agents.

## First end-to-end run

1. Create a run with a job-seeker profile.
2. Direction generates bounded search tasks.
3. Discovery Workers search and process a bounded number of pages per task.
4. Every captured source and extracted opportunity is persisted immediately.
5. Verification selects and reranks candidates, then investigates a bounded batch.
6. Verification writes claim-level evidence and unresolved questions.
7. Direction reads reports and residuals, then creates the next search iteration.
8. Produce a shortlist with source links, actual job conditions, and remaining questions.

The first scale target can be around 1,000 source pages across many tasks. That is a run-level target, not a single-agent context: each worker receives a small batch and returns IDs plus a compact report.

## Current status

The architecture is being defined before implementation. The first implementation should prove the complete loop with a small number of workers and then increase task volume and concurrency.
