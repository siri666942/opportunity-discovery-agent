# Architecture Questions

This file tracks decisions that should be made from the first end-to-end run rather than guessed in advance.

## Runtime and worker execution

- Which Codex worker/subagent mechanism is simplest for starting and supervising parallel workers?
- Should the first runtime be one Python process with async workers, or multiple worker processes?
- How should browser sessions be assigned to workers?
- What concurrency can Playwright MCP and the target platforms sustain in practice?
- What is the smallest useful worker lifecycle: start, claim task, execute, persist, report, finish?

## Task sizing

- Is 20–30 pages per Discovery task the right initial batch size?
- Which budget is the effective limit: page count, input tokens, browser calls, or elapsed time?
- How many Verification candidates can one worker investigate without losing evidence quality?
- Should Direction plan after every completed batch or after a fixed number of worker reports?

## Data model

- Should opportunity extraction create one candidate per post or split multiple job mentions from one source?
- What normalization is required for salary, pay basis, shifts, and accommodation?
- When should exact employer-name deduplication occur?
- Which signals justify a fuzzy entity match during Verification?
- Should a claim be updated in place or retained as a time-stamped observation?

## Verification and reranking

- Which fields should determine candidate rerank priority?
- How should profile fit and information value be combined?
- How many independent sources are useful for different claim types?
- What is the smallest evidence packet Direction needs to make a search decision?
- Which unresolved claims should create a new search task versus a direct human question?

## Direction and feedback

- How much budget should be reserved for exploration of new cities, industries, and query terms?
- Which yield metric best predicts a useful final shortlist?
- Should task allocation remain model-decided or move to a simple scoring/bandit policy after the first run?
- What is the right stop condition for a search direction?

## Implementation order

1. SQLite schema and task claiming.
2. One Discovery Worker using Playwright MCP and inline extraction.
3. One Verification Worker with candidate triage and cross-source checks.
4. One Direction Agent that reads reports and creates the next iteration.
5. Bounded concurrency and batch scaling.
