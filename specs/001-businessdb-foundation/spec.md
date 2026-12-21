# Feature Specification: BusinessDB foundation

**Feature Branch**: `001-businessdb-foundation` | **Created**: 2026-12-21 | **Status**: Draft for review

**Goal:** Give every Text-to-SQL strategy the same reproducible business dataset with enough relational depth to distinguish simple lookups from analytical queries.

## User Scenarios & Testing

### User Story 1 - Reproduce a snapshot (Priority: P1)

As a researcher, I need to reconstruct the same dataset independently so changes in results cannot be attributed to changing data.

**Independent test:** Provision two empty targets using the same approved release and compare their manifests.

1. **Given** an approved source, **when** both preparations finish, **then** the schema, relationships, per-table row counts and canonical content fingerprints match the reviewed manifest.
2. **Given** an unrecognized or incomplete source, **when** validation runs, **then** the snapshot is marked unusable and a diagnostic identifies the failing check.

### User Story 2 - Design reference questions (Priority: P2)

As a benchmark author, I need documented relationships and business definitions so I can write questions with unambiguous answers.

**Independent test:** On a verified snapshot, reproduce reviewed answers for a product lookup, customer orders, monthly sales by category and a within-category product ranking. Use fixed dates, explicit tie rules and a documented sales measure.

1. **Given** the data dictionary, **when** a reviewer follows the documented join paths, **then** every relationship resolves and each example has a nonempty expected result.
2. **Given** an orphaned required reference, **when** integrity is checked, **then** the affected relationship is reported and the snapshot is rejected.

### User Story 3 - Preserve the benchmark (Priority: P3)

As an operator, I need runtime access to preserve the baseline so repeated trials remain comparable. Read-only access is a release gate regardless of story order.

**Independent test:** Given the runtime identity, when reading approved objects and requesting changes or access outside the approved scope, then reads succeed, all prohibited operations are denied and the snapshot remains unchanged.

### Edge Cases

- An existing target must not be overwritten implicitly. Failed preparation must preserve the last approved snapshot.
- Optional missing relationships are valid only where documented. Duplicate primary keys are never valid.
- A source revision under the same release name requires a new manifest and review, not silent replacement.

## Requirements

### Functional Requirements

- **FR-001**: Record the official source, release, retrieval date, fingerprint, applicable terms, attribution and permitted uses before import. Block use if rights are unclear. Do not redistribute source data in Git.
- **FR-002**: Support repeatable preparation of the full approved snapshot for Azure SQL Database. Document any compatibility adjustments and verify that business values and relationships remain unchanged.
- **FR-003**: Publish a versioned dictionary of approved tables, columns, types, nullability, keys, join paths, indexes, units and measures. Distinguish order totals from line amounts to prevent double counting.
- **FR-004**: Verify schema, content, uniqueness and referential integrity before marking a snapshot ready. Report expected and observed values without exposing individual records.
- **FR-005**: Separate provisioning permissions from runtime reads. Exclude personal contact fields and unrelated schemas from benchmark access. No generated query may target SQLogueDB.
- **FR-006**: Provide four reviewed smoke cases with reference T-SQL and expected results covering filtering, joins, grouped aggregation and window ranking. Keep them outside the held-out benchmark.

### Key Entities

- **Snapshot**: immutable dataset version with provenance, readiness and verification evidence.
- **Customer and sales order**: one customer can place multiple orders; each order contains line items referencing products.
- **Product and category**: products may belong to a subcategory within a category. Document uncategorized products explicitly.
- **Reference case**: question, complexity, snapshot ID, reference query, comparison rules and expected result.

## Success Criteria

### Measurable Outcomes

- **SC-001**: Two independent clean preparations match the approved manifest for 100% of included tables.
- **SC-002**: Zero duplicate primary keys or orphaned required references. Each deliberately invalid test fixture fails validation.
- **SC-003**: All four reference cases return the reviewed results on both targets.
- **SC-004**: All approved runtime read tests pass; all write, schema-change and out-of-scope access tests are denied.

## Assumptions

Proposed baseline: Microsoft's full [AdventureWorks 2022 OLTP sample](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure), not LT or DW. Use the original scale without sampling. Confirm the edition, usage terms and Azure compatibility before implementation. Public sample familiarity limits generalization; author independent held-out questions.

This feature excludes model calls, application storage, dashboards and the full benchmark. Follow the [research protocol](../../docs/research.md). See the [review checklist](checklists/requirements.md).