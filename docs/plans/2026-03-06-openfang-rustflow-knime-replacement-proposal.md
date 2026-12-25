# OpenFang + rustflow KNIME Replacement Proposal

## Summary
Replace KNIME with a unified platform where OpenFang is the control plane and rustflow is the dataflow execution plugin. This targets stronger AI workflow orchestration without losing DAG-based data engineering capability.

## Problem
1. KNIME is strong in dataflow but weaker in AI-native workflow orchestration.
2. Sidecar-style integration increases operational friction (debugging, lifecycle, observability).
3. Existing teams need both low-code DAG productivity and policy-governed agent workflows.

## Goals
1. Reach functional parity for priority KNIME pipelines (top 20 node patterns).
2. Provide a better AI workflow authoring and runtime experience than KNIME.
3. Operate with enterprise-grade security, approvals, audit, and rollback.

## Success Metrics
1. Migration coverage >= 70% for target KNIME workflows.
2. Dual-run consistency >= 95% (schema + value checks).
3. P0 security incidents = 0.
4. AI workflow authoring time reduced by >= 40% against KNIME baseline.

## Non-Goals
1. Full parity with all long-tail KNIME nodes in MVP.
2. Full visual or internal compatibility with KNIME formats.
3. Immediate KNIME shutdown before dual-run stabilization.

## Users
1. Data analysts requiring reusable visual DAGs.
2. AI workflow builders requiring agent/tool loops and approvals.
3. Platform ops/security requiring policy controls and full traceability.

## Scope
MVP focuses on plugin architecture, top-node parity, migration utility, dual-run validation, and production guardrails.

