# OpenFang + rustflow KNIME Replacement Design

## Architecture
1. OpenFang owns orchestration lifecycle: identity, authz, approvals, audit, scheduling.
2. rustflow runs as an in-process plugin runtime (default path; sidecar only as fallback).
3. A unified Workflow IR bridges:
   - OpenFang agent-step semantics
   - rustflow node/port DAG semantics

## Plugin Contract (MVP)
1. `list_nodes(profile)` -> node specs + config schema.
2. `validate(ir)` -> static validation + dependency checks.
3. `inspect(ir)` -> inferred schema, sample data, diagnostics.
4. `run(run_spec)` -> streaming events:
   - `state_changed`
   - `progress`
   - `materialized`
   - `error` (structured diagnostic)

## Runtime Profiles
1. `lite` (default): safe dataflow only.
2. `data`: extended connectors/operators.
3. `ai`: controlled AI/operator set.
4. `full`: all capabilities (restricted to approved environments).

## Security Model
1. High-risk nodes (`python`, `mcp`, external exec) are disabled by default.
2. Capability + approval gates enforced by OpenFang before execution.
3. Every run includes actor, policy decision, node lineage, and artifact references.

## Migration Design
1. KNIME importer maps supported patterns to unified IR.
2. Unsupported constructs produce explicit fallback diagnostics.
3. Dual-run comparator evaluates drift (schema/value/timing) and publishes reports.

## Release Scope
### R1 (12 weeks)
1. Plugin integration with `lite/data`.
2. Top 20 KNIME pattern parity.
3. Dual-run + diff reporting.
4. Production runbook and rollback.

### R2
1. Controlled `ai/full` profiles.
2. Better visual builder for loop/conditional/tool-agent composition.
3. Smarter migration and auto-fix guidance.

