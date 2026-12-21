# SQLogue

**Design and Performance Evaluation of Single-Agent and Multi-Agent Architectures for Natural Language-to-SQL Generation**

Master's project · Botea Maria-Irina · Databases and Software Technologies (BDTS), IFR

**Status: specification stage.** This repository contains project documentation, not a runnable application. No Azure subscription or model credentials are needed to review it.

SQLogue will let people ask business questions in natural language, inspect the generated T-SQL and explore results as tables, charts or dashboards. For example: “Which product categories grew fastest last quarter compared with the previous quarter?”

## Research question

Does dividing SQL generation across specialized agents improve execution accuracy and reliability, especially on complex questions, enough to justify the additional latency and inference cost?

| Variant | Model responsibilities |
| --- | --- |
| A — Single agent | Generate once. |
| B — Self-reflection | Generate, review and optionally correct within a fixed budget. |
| C — Multi-agent | Plan, generate and validate with distinct roles and bounded retries. |

All three use the same data, schema context and deterministic execution controls. See the [research protocol](docs/research.md) and [system architecture](docs/architecture.md).

## Getting started

Open the Git root in VS Code with GitHub Copilot. For specification work on Windows, use Git, Python 3.11+, uv and PowerShell 7+ (`pwsh`). Install the [Specify CLI](https://github.github.io/spec-kit/installation.html) with `uv tool install specify-cli==1.5.1` and check `specify version`. The repository includes the Copilot integration; do not repeat initialization on each clone.

Use a feature branch and Conventional Commits. Review the [constitution](.specify/memory/constitution.md) before starting. In Copilot Chat, specify the outcome, clarify requirements, plan, generate tasks, analyze consistency, implement and verify convergence. Review each step before proceeding.

## Roadmap

1. Establish a repeatable [BusinessDB dataset](specs/001-businessdb-foundation/spec.md) and design SQLogueDB.
2. Build the FastAPI schema catalog, authorization and read-only SQL service with automated tests and CI.
3. Connect Microsoft Foundry and implement measurement before comparing A, B and C.
4. Build the React conversation and BI experience, then integrate Entra ID before shared access.
5. Run the controlled evaluation and publish sanitized results. Deploy to Azure with monitoring and cost limits.

Semantic schema retrieval is a later experiment, not part of the initial comparison.