# OpenFang + rustflow KNIME Replacement Tasks

## Phase Plan (12 Weeks)

### Week 1-2: Baseline and Runtime Trimming
1. Define rustflow profiles (`lite/data/ai/full`) and optional dependency boundaries.
2. Produce baseline metrics: build time, binary size, startup latency, test pass rate.
3. Complete legal/security checklist (licenses, dependency policy, high-risk node inventory).

### Week 3-4: Plugin SDK + Adapter
1. Implement plugin contract (`list_nodes/validate/inspect/run`).
2. Add OpenFang adapter layer for rustflow plugin invocation.
3. Implement event streaming bridge and structured error mapping.

### Week 5-6: Node Parity Sprint
1. Implement parity for top 20 KNIME patterns.
2. Add integration tests per pattern against expected outputs.
3. Document unsupported patterns and fallback behavior.

### Week 7-8: Migration Tooling
1. Build KNIME-to-IR importer for supported patterns.
2. Add migration validator and diagnostics output.
3. Implement “unsupported node” report for manual remediation.

### Week 9-10: Dual-Run and Drift Reporting
1. Run KNIME and new platform in parallel on pilot pipelines.
2. Add comparator for schema, values, and timing drift.
3. Publish dashboard + weekly acceptance report.

### Week 11-12: Cutover
1. Stage cutover by business domain (AI-heavy first, ETL next, reporting last).
2. Execute rollback drills and on-call readiness checks.
3. Final go/no-go review.

## Acceptance Gates
1. Migration coverage >= 70%.
2. Dual-run consistency >= 95%.
3. No P0 security issues.
4. Approved runbook and rollback procedures.

