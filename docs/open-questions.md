# Open Questions and Deliberate Blanks

This document records decisions that should remain open until a first end-to-end run provides evidence. Do not fill these blanks by adding infrastructure speculatively.

## Orchestration

- [ ] What actually launches workers: Codex subagents, a small Python orchestrator, manual task dispatch, or a combination?
- [ ] Are workers separate model sessions, separate Codex agents, or logical roles within one session?
- [ ] How are model/tool credentials and browser sessions made available without writing secrets to disk?
- [ ] What is the simplest reliable way to cancel, resume, and inspect a run?

## Browser and platform adapters

- [ ] Which platforms are usable through the current Playwright MCP setup?
- [ ] Which page interactions are stable enough to move from MCP-driven browsing to deterministic Playwright code?
- [ ] What content may be retained under each platform's terms and access controls?
- [ ] How should login-required pages, CAPTCHA, rate limits, and access-denied states be represented?
- [ ] Should comments be captured in full, sampled, or only captured when directly relevant?

## Extraction

- [ ] Which fields are mandatory for a useful candidate record?
- [ ] What is the right balance between raw text retention and structured extraction?
- [ ] Should salary normalization support hourly, daily, monthly, piece-rate, commission, and mixed compensation in the first version?
- [ ] How should conflicting values across posts be represented?

## SQLite and concurrency

- [ ] Final schema and migration mechanism.
- [ ] Exact worker claim/lease/retry implementation.
- [ ] Whether FTS5 is useful for searching captured text locally.
- [ ] Whether large artifacts live in the database or in a run-scoped file directory.
- [ ] Whether entities should be reusable across runs.

## Entity resolution

- [ ] Which identifiers are strong enough to auto-link two employer records?
- [ ] How should brand, branch, franchisee, recruiter, dispatch agency, contractor, and legal employer relationships be modeled?
- [ ] Should fuzzy name matching only generate review candidates, or may it create tentative links?
- [ ] What is the merge/unmerge procedure if a model makes a mistaken association?

## Verification

- [ ] How many independent sources are enough for each claim type?
- [ ] How should first-hand but anonymous worker reports be weighted?
- [ ] Which public registries and official channels are practical to query at scale?
- [ ] What confidence vocabulary and risk severity scale are useful without creating false precision?
- [ ] Which questions must always be confirmed directly with the employer?

## Direction and feedback

- [ ] What exploration budget should be reserved for new sectors/cities/terms?
- [ ] Should task allocation remain model-decided or move to a simple bandit/scoring policy after data collection?
- [ ] How should marginal yield account for worker time, model cost, platform limits, and verification effort?
- [ ] When should the system stop searching and move to human outreach?

## Evaluation

- [ ] What fixed manual-search baseline is feasible?
- [ ] How will human time, model time, browser time, and wall-clock time be recorded separately?
- [ ] How will stale listings and duplicated reposts affect metrics?
- [ ] What counts as a qualified opportunity, an offer, an accepted offer, and a successful employment outcome?
- [ ] How will post-arrival conditions and actual wage receipt be verified?

## Safety and privacy

- [ ] What is the minimum personal profile needed for matching?
- [ ] What data-retention period is appropriate for source text and comments?
- [ ] Which findings can be shared in a public repository without exposing the job seeker or making unsupported allegations?
- [ ] What is the escalation process if a recruiter requests money, documents, or unsafe travel?

## Current rule

When an implementation choice is not necessary to run the first experiment, leave it open. Prefer a small observable experiment over speculative infrastructure.
