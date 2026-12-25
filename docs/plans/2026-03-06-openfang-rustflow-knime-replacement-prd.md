# PRD: OpenFang + rustflow Full Replacement for KNIME

## 1. Document Info
- Date: 2026-03-06
- Owner: Product + Platform Engineering
- Status: Draft v1
- Method: OpenSpec/OpenSX style (`proposal` + `design` + `tasks`)

## 2. Problem Statement
Current KNIME workflows are strong for dataflow but weak for AI-native orchestration (agentic planning, tool autonomy, policy-first approvals, unified audit). Sidecar-based integration is also hard to operate and debug at scale.

Goal: replace KNIME with a unified platform where:
1. OpenFang is the control plane (agents, approval, audit, scheduling, policy).
2. rustflow is the dataflow execution plugin (DAG, operators, DataFusion/Arrow runtime).
3. Users keep low-code data workflow productivity while gaining first-class AI workflow capability.

## 3. Product Goals (OpenSX Proposal)
1. Functional parity for priority KNIME pipelines (top 20 node patterns).
2. Better AI workflow UX than KNIME (agent + tool + approval + memory in one flow).
3. Stable enterprise operations (security defaults, auditability, rollback, SLOs).

Success metrics:
- Migration coverage >= 70% of target KNIME workflows.
- Dual-run output consistency >= 95%.
- P0 security incidents = 0.
- AI workflow authoring time reduced by >= 40% vs KNIME baseline.

## 4. Non-Goals
1. Day-1 parity for all long-tail KNIME nodes.
2. Full visual compatibility with KNIME internals.
3. Immediate decommission of KNIME without dual-run window.

## 5. Target Users
1. Data analysts: need visual DAG and reusable templates.
2. AI workflow builders: need agentic loops, tool calling, approvals.
3. Platform ops/security: need policy controls, audit trail, deterministic rollback.

## 6. Product Requirements (OpenSX Design)
### 6.1 Core Architecture
1. OpenFang orchestrates workflow lifecycle, identity, authz, approvals, audit.
2. rustflow runs as in-process plugin runtime (not sidecar by default).
3. A unified Workflow IR maps:
   - OpenFang step/agent semantics
   - rustflow node/port DAG semantics

### 6.2 Plugin Contract (MVP)
1. `list_nodes(profile)` -> node specs + config schema.
2. `validate(ir)` -> static validation + dependency checks.
3. `inspect(ir)` -> inferred schema/sample/diagnostics.
4. `run(run_spec)` -> streaming events:
   - `state_changed`
   - `progress`
   - `materialized`
   - `error` (structured diagnostic)

### 6.3 Security and Runtime Policies
1. Default profile is `lite` (safe dataflow only).
2. High-risk nodes (`python`, `mcp`, external exec) are opt-in by capability.
3. Policy gates and approval hooks are enforced by OpenFang before run.
4. Full traceability: run id, actor, node lineage, artifacts, approvals.

### 6.4 Migration
1. KNIME importer translates supported patterns to unified IR.
2. Unsupported nodes generate explicit fallback diagnostics.
3. Dual-run comparator reports drift (schema/value/timing).

## 7. Scope by Release
### R1 (MVP, 12 weeks)
1. rustflow plugin integration with `lite/data` profiles.
2. Top 20 node pattern parity.
3. Dual-run and diff reporting.
4. Production guardrails and audit.

### R2
1. `ai/full` profiles with controlled Python/MCP.
2. Better visual builder for loops/conditional/agent tools.
3. Advanced migration assistant and auto-fix suggestions.

## 8. Delivery Plan (OpenSX Tasks)
1. Week 1-2: dependency/profile trimming in rustflow, legal/security baseline.
2. Week 3-4: plugin SDK + OpenFang adapter + event protocol.
3. Week 5-6: node parity sprint (top 20).
4. Week 7-8: KNIME importer + validator + fallback diagnostics.
5. Week 9-10: dual-run infra + consistency dashboard.
6. Week 11-12: phased cutover (AI-heavy first, ETL second, reporting last).

## 9. Risks and Mitigations
1. Dependency bloat and build cost.
   - Mitigation: feature profiles (`lite/data/ai/full`) and optional deps.
2. Security regressions from Python/MCP.
   - Mitigation: disabled by default, capability + approval gate.
3. Migration accuracy risk.
   - Mitigation: dual-run, drift thresholds, explicit fallback path.

## 10. Go/No-Go Gates
1. All MVP security checks pass.
2. Coverage and consistency metrics hit targets.
3. Runbook, rollback, and on-call playbooks are approved.
4. Pilot business unit signs off after 2-4 weeks of stable operation.

