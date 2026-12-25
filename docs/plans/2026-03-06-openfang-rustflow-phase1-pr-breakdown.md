# OpenFang + rustflow Phase-1 PR Breakdown (Execution Draft)

> For implementation execution, treat this as the source-of-truth sequence for MVP bootstrapping.

## Scope
- Phase-1 = foundation work for Week 1-4:
  - runtime trimming and profiles
  - plugin contract and adapter skeleton
  - validation/event bridge baseline

## PR-01: rustflow Profile and Dependency Baseline

**Goal**
Establish `lite/data/ai/full` feature profiles and baseline metrics for size/perf/security.

**Target Repos / Areas**
- `../rustflow/Cargo.toml`
- `../rustflow/src/nodes/**`
- `../rustflow/README.md`

**Changes**
1. Add cargo feature matrix for profiles.
2. Gate high-risk modules (`python`, `mcp`, external exec) behind opt-in features.
3. Add profile matrix doc and default profile = `lite`.
4. Capture baseline metrics script (build time, binary size, startup).

**Verification**
```bash
cd /mnt/d/wsl2/rustflow
cargo check --no-default-features
cargo check --features profile-lite
cargo check --features profile-data
cargo test --features profile-lite
```

**Exit Criteria**
- Profile builds pass.
- `lite` excludes high-risk nodes by default.
- Baseline report committed.

## PR-02: Plugin Contract Crate in OpenFang

**Goal**
Create a stable plugin interface crate for dataflow runtimes.

**Target Areas**
- `crates/openfang-types/` (shared API types) or new `crates/openfang-dataflow-plugin/`
- `docs/plans/2026-03-06-openfang-rustflow-plugin-api-spec.md`

**Changes**
1. Define handshake/list/validate/inspect/run/cancel types.
2. Define event envelope and error code enum.
3. Add serde tests for schema compatibility.

**Verification**
```bash
cd /mnt/d/wsl2/openfang/src
cargo test -p openfang-types
cargo clippy -p openfang-types --all-targets -- -D warnings
```

**Exit Criteria**
- Public API compiles and is documented.
- Event and error models have golden serialization tests.

## PR-03: OpenFang rustflow Adapter Skeleton

**Goal**
Wire OpenFang workflow runtime to call rustflow plugin contract (no full parity yet).

**Target Areas**
- `crates/openfang-kernel/src/workflow.rs`
- `crates/openfang-runtime/src/` (new adapter module)
- `crates/openfang-api/src/routes.rs` (optional run endpoint extension)

**Changes**
1. Add adapter trait/object wiring into workflow execution path.
2. Support `validate` + `run` call-through for dataflow step type.
3. Convert plugin terminal states/errors into OpenFang workflow run state.

**Verification**
```bash
cd /mnt/d/wsl2/openfang/src
cargo test -p openfang-kernel workflow
cargo test -p openfang-api
cargo check --workspace
```

**Exit Criteria**
- End-to-end skeleton run works for at least one minimal DAG case.
- Failure path produces structured workflow error.

## PR-04: Event Streaming and Audit Bridge

**Goal**
Persist plugin run events into OpenFang audit/log pipeline.

**Target Areas**
- `crates/openfang-runtime/src/audit.rs`
- `crates/openfang-kernel/src/event_bus.rs`
- `crates/openfang-api/src/ws.rs` (if exposing live stream)

**Changes**
1. Map `state_changed/progress/materialized/error` into OpenFang event bus.
2. Add correlation IDs (`run_id`, `workflow_run_id`, `node_id`).
3. Add event-rate guard and truncation policy for noisy runs.

**Verification**
```bash
cd /mnt/d/wsl2/openfang/src
cargo test -p openfang-kernel
cargo test -p openfang-runtime
```

**Exit Criteria**
- Events visible in logs/audit with correct correlation IDs.
- Event spam protection tested.

## PR-05: Safety Gates and Policy Enforcement

**Goal**
Enforce capability and approval checks before plugin execution.

**Target Areas**
- `crates/openfang-kernel/src/approval.rs`
- `crates/openfang-runtime/src/tool_policy.rs`
- `crates/openfang-runtime/src/provider_health.rs` (if policy health surfaced)

**Changes**
1. Add capability gate check (`python`, `mcp`, `external_exec`).
2. Require explicit approval context for non-lite profiles.
3. Add deny-path diagnostics with stable error codes.

**Verification**
```bash
cd /mnt/d/wsl2/openfang/src
cargo test -p openfang-kernel approval
cargo test -p openfang-runtime
```

**Exit Criteria**
- Disallowed capabilities are rejected before run.
- Approval audit records include actor + policy decision.

## Dependency Order
1. PR-01 -> PR-02 -> PR-03 -> PR-04 -> PR-05
2. PR-03 can start on stubs once PR-02 type signatures are stable.
3. No migration/importer work should start before PR-05 lands.

## Risks to Track per PR
- License compatibility for rustflow transitive dependencies.
- In-process failure containment (panic, OOM, deadlock).
- API churn across plugin contract versions.

## Review Gate per PR
- Design deltas updated in `docs/plans/`.
- Verification command output captured in PR description.
- At least one reviewer from OpenFang core + one from rustflow maintainers.
