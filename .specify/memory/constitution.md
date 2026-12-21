# SQLogue Constitution

## Core Principles

### I. Security by design

Treat model outputs as untrusted. Authorize the caller independently and enforce deterministic checks on every candidate before execution. Fail closed. Restrict the BusinessDB runtime identity to authorized reads. Never commit credentials or private data.

### II. Reproducible experiments

Record dataset, schema, model, parameters, prompts, code revision, budgets and run protocol. Use paired questions under comparable conditions. Disclose deviations and failed attempts so results can be audited.

### III. Independent execution boundaries

All strategies must use one contract, evaluator and SQL policy. Only the execution service may run generated queries. Isolate provider integrations and bound retries so changing a strategy cannot change access or scoring.

### IV. Observable costs and protected data

Correlate stage timings, calls, tokens, cost, validation outcomes, corrections and categorized failures per run. Apply spending limits. Keep secrets, raw prompts and rows out of telemetry; restrict and expire separately retained records.

### V. Demonstrable correctness

Require automated tests for core behavior, denied operations and failure paths. Compare execution results against reviewed references rather than SQL text. Document changes affecting benchmark comparability.

### VI. Maintainability

Use English, typed Python and strict TypeScript. Keep modules focused and justify new dependencies or service boundaries with a current requirement.

### VII. Specification first

Significant features require a reviewed specification with measurable acceptance criteria before implementation. Update it when behavior changes. Distinguish planned work from verified results.

## Review gates

Plans must address applicable principles and explain exclusions. Include required tests even when a generic template marks them optional. Before merge, review the diff, run relevant checks and record evidence against acceptance criteria.

## Governance

This constitution takes precedence over generic templates. The maintainer must review amendments, document impact and update affected specifications and guidance. Increment major for incompatible principles, minor for additions and patch for clarifications.

**Version**: 1.0.0 | **Ratified**: 2026-12-21 | **Last Amended**: 2026-12-21