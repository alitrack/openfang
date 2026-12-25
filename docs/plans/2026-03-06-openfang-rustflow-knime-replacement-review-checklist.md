# Review Checklist: OpenFang + rustflow KNIME Replacement

Use this checklist to review:
1. `proposal.md`
2. `design.md`
3. `tasks.md`

## A. Scope and Intent
- [ ] Problem statement is specific and testable.
- [ ] Goals are measurable (coverage, consistency, security, productivity).
- [ ] Non-goals are explicit to prevent scope creep.
- [ ] MVP scope and R2 scope are clearly separated.

## B. Architecture Soundness
- [ ] Control-plane vs execution-plane ownership is unambiguous.
- [ ] Plugin contract covers discovery, validation, inspection, execution.
- [ ] Unified IR mapping is defined and does not conflict with existing OpenFang workflow semantics.
- [ ] Event model includes progress, state, materialization, and structured errors.

## C. Security and Compliance
- [ ] High-risk capabilities (`python`, `mcp`, external exec) are disabled by default.
- [ ] Capability and approval gates are specified before runtime execution.
- [ ] Audit requirements include actor, decision, lineage, artifact traceability.
- [ ] Legal/license checks are listed as pre-cutover blockers.

## D. Migration and Quality Gates
- [ ] KNIME importer behavior is defined for both supported and unsupported patterns.
- [ ] Dual-run strategy includes schema/value/timing drift checks.
- [ ] Go/No-Go thresholds are clear and objective.
- [ ] Rollback/runbook requirements are explicitly included.

## E. Task Plan Quality
- [ ] Week-by-week plan is executable and dependency-aware.
- [ ] Each phase has concrete outputs (artifacts, reports, tests, dashboards).
- [ ] Critical path is visible (profile trimming -> plugin SDK -> parity -> migration -> dual-run -> cutover).
- [ ] No phase requires hidden assumptions not stated in docs.

## F. Open Questions (Reviewer Must Resolve)
- [ ] In-process plugin isolation boundaries (thread/memory/failure containment).
- [ ] Artifact store standard and retention policy.
- [ ] Final ownership split between OpenFang core team and rustflow maintainers.
- [ ] Pilot business domain and acceptance sign-off authority.

## Review Outcome
- [ ] Approve
- [ ] Approve with changes
- [ ] Request major revision

Reviewer notes:

