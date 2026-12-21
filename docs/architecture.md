# Target architecture

This is a design, not a deployment inventory. Start with one Python backend and explicit module boundaries rather than separate agent services.

```mermaid
flowchart TD
    UI[React on Azure Static Web Apps] -->|HTTPS| API[FastAPI on Azure App Service]
    API --> O[Python orchestrator]
    O --> Catalog[Authorized schema catalog]
    Catalog --> Business[(BusinessDB)]
    O --> Strategy[A, B or C]
    Strategy --> Models[Microsoft Foundry]
    Strategy --> Gate[Deterministic policy checks]
    Gate --> Reader[Read-only executor]
    Reader --> Business
    Reader --> API
    API --> App[(SQLogueDB)]
    API --> Metrics[Application Insights]
```

## Request lifecycle

1. The React/TypeScript client submits a question and selected strategy. FastAPI verifies the Entra ID token and authorizes the requested dataset before retrieving metadata.
2. The catalog exposes only permitted tables, columns, keys and relationships. The orchestrator supplies the same question and schema snapshot to each strategy under test.
3. A common strategy interface returns candidate T-SQL or a structured failure, plus per-call usage. C uses Microsoft Agent Framework for planning, generation and semantic review. Only the orchestrator can schedule another attempt.
4. Treat all candidates, including corrections, as untrusted. Parse T-SQL, require one supported read-only query and check every referenced object against the caller's permissions. Reject unsupported syntax and side effects. Fail closed on uncertainty. Enforce time and result limits independently of the model.
5. Execute only through a restricted BusinessDB identity. Return the SQL, capped results or a safe diagnostic. The UI will use TanStack Table and Apache ECharts for tables, KPIs and charts, with filters, saved dashboards and CSV export.

## Data boundaries

| Store | Responsibilities | Access |
| --- | --- | --- |
| BusinessDB | Versioned relational business dataset | Separate provisioning identity; runtime reads approved objects only. |
| SQLogueDB | Users, schema snapshots, history, dashboards, experiments and stage metrics | Application-controlled operations scoped to authorized users. Never a generated SQL target. |

Keep model credentials, database access and policy enforcement on the server. Prefer managed identities. Record correlation IDs, durations and failure categories in Application Insights, not raw prompts or rows. Define retention and deletion rules before persisting conversations. Use GitHub Actions for future checks and deployment.