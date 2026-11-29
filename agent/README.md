# Agent Implementation Guide

This directory is the implementation-facing specification for Codex, worker agents, and the runtime.

For the human-readable architecture, start with [System Architecture](../docs/architecture.md). The conceptual entities and relationships are in [Data Model](../docs/data-model.md).

## Reading order

1. [Worker Protocol](worker-protocol.md) — task envelopes, worker outputs, queues, and context budgets.
2. [SQLite Schema](data-model.md) — concrete tables, indexes, and task claiming.
3. [Discovery Prompt](prompts/discovery-worker.md).
4. [Verification Prompt](prompts/verification-worker.md).
5. [Direction Prompt](prompts/direction-agent.md).

## Implementation target

Build the smallest runtime that completes one full iteration:

1. create a run and profile snapshot;
2. create Discovery tasks;
3. claim tasks and start bounded Discovery Workers;
4. use Playwright MCP to search and inspect pages;
5. extract each page in the same worker and persist it immediately;
6. create candidate batches for Verification;
7. rerank and investigate candidates;
8. persist evidence, reports, and residuals;
9. start Direction with aggregate metrics and reports;
10. persist the next strategy iteration and its tasks.

## Runtime responsibilities

The coordinator is deterministic infrastructure. It:

- claims tasks from SQLite;
- enforces worker concurrency and task budgets;
- creates the worker execution context;
- records worker attempts;
- recovers expired leases;
- stores task completion or failure.

The coordinator does not invent search strategy. Direction owns planning decisions.

## Core implementation rules

- A worker receives one bounded task, not the entire run history.
- Workers read detailed records by ID and return compact structured reports.
- Discovery stores records incrementally instead of accumulating a large prompt.
- Verification performs candidate triage before deep research.
- Entity fuzzy matching happens only after a candidate enters Verification.
- Every Direction iteration records the metrics and reports that informed its decisions.
- The same task/report contracts should work whether workers are launched as Codex subagents or by a Python runtime.
