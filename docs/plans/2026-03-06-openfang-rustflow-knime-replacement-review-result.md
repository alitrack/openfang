# Review Result: OpenFang + rustflow KNIME Replacement Docs

## Review Scope
1. `2026-03-06-openfang-rustflow-knime-replacement-proposal.md`
2. `2026-03-06-openfang-rustflow-knime-replacement-design.md`
3. `2026-03-06-openfang-rustflow-knime-replacement-tasks.md`
4. `2026-03-06-openfang-rustflow-knime-replacement-prd.md`

## Outcome
- Decision: **Approve with changes**
- Rationale: direction is correct, scope is realistic, but key implementation contracts are still underspecified for handoff to engineering.

## Checklist Evaluation

### A. Scope and Intent
- Pass: problem, goals, non-goals, MVP/R2 split are clear and measurable.
- Gap: productivity metric baseline source is not explicitly defined.

### B. Architecture Soundness
- Pass: control plane (OpenFang) vs execution plane (rustflow) ownership is clear.
- Pass: plugin contract includes discover/validate/inspect/run lifecycle.
- Gap: unified IR mapping is directional only; missing canonical field-level mapping and compatibility rules.

### C. Security and Compliance
- Pass: high-risk capabilities default-off is explicit.
- Pass: capability + approval gate before execution is explicit.
- Pass: legal/security checks are present in early phase.
- Gap: no concrete failure-containment boundary for in-process plugin crashes.

### D. Migration and Quality Gates
- Pass: supported/unsupported importer behavior is defined.
- Pass: dual-run drift dimensions and go/no-go thresholds are clear.
- Gap: acceptance authority (who signs off) is mentioned but not assigned.

### E. Task Plan Quality
- Pass: critical path and 12-week sequence are coherent.
- Gap: outputs are still milestone-level; PR-level scope and test evidence shape were not yet specified.

### F. Open Questions (Must Resolve Before Build)
1. In-process isolation model: panic containment, memory limits, cancellation semantics.
2. Artifact storage contract: schema, retention, and access control.
3. Ownership split: OpenFang core vs rustflow maintainers for plugin interface and runtime profiles.
4. Pilot scope and sign-off authority: business owner + SRE + security gatekeepers.

## Required Changes (Actionable)
1. Add a dedicated plugin API spec (trait, JSON schemas, event payload contract, error taxonomy).
2. Add PR-by-PR implementation breakdown for Phase 1 with verification commands.
3. Add a short governance section naming owners and approval chain for go/no-go.
4. Add metric instrumentation definitions (baseline window, sample size, drift tolerance profile).

## Reviewer Notes Template
- Owner:
- Date:
- Approved by:
- Blocking issues:
- Follow-up ticket links:
