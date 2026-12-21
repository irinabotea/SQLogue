# Comparative evaluation protocol

**Primary outcome:** execution accuracy for A (one call), B (self-reflection) and C (planning, generation and validation). No improvement is assumed.

## Prepare the benchmark

- Build 100–150 questions with stable IDs, reviewed reference T-SQL, expected results and ordering rules. Keep development examples separate from held-out evaluation. Do not expose references to agents.
- Assign complexity before testing: simple filters or sorting; joins and grouping; multiple joins, subqueries or CTEs; advanced windows or nested business logic. Record individual constructs as well as the highest applicable tier.
- Freeze the database snapshot, schema context, model deployment/version, sampling settings, role prompts, code revision and budget policy. Record public dataset familiarity as a possible source of bias.

## Run paired trials

Pilot on development questions to choose and record the repeat count, timeout, retry caps and spending ceiling before testing. For each question and repetition, run all variants in randomized order with fresh context. Keep the execution environment and cache policy consistent. Retain failures; do not selectively rerun incorrect answers.

Run a second B/C comparison under the same per-question inference spending ceiling, counting every call and correction. Report actual spend and budget exhaustion separately. Never pool the two protocols.

## Score results

Compare typed values and column positions. Preserve duplicates; ignore row order unless requested. Resolve ties explicitly in ordered references. Match nulls only to nulls, compare exact decimals exactly and declare floating-point tolerances per case before running. A truncated or failed response cannot pass. Check references for accidental matches such as empty results.

| Measure | Calculation |
| --- | --- |
| Execution accuracy | Correct final results / all scheduled trials, overall and by complexity. |
| Reliability | Completed, executable results / scheduled trials, including incorrect results. Classify other outcomes by stage and cause. |
| Latency | Median and p95 from API receipt to final response, including retries; separate failed trials. |
| Inference cost | Sum input and output usage at recorded model rates across calls; report tokens and currency per trial. |
| SQL performance | Duration, CPU and logical reads where available; mark unavailable measurements as missing. |
| Correction success | Initially incorrect trials ending correct / initially incorrect trials in B or C. Report no eligible trials as N/A. |

Score initial candidates offline through the same safety gate, outside measured request latency. Never send evaluation feedback to agents. Report paired accuracy differences with uncertainty resampled by question, not by individual repetition. Show latency and cost alongside gains and regressions. Publish only sanitized, versioned summaries.