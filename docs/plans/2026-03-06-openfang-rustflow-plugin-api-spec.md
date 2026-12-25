# OpenFang rustflow Plugin API Spec (Draft v0.1)

## 1. Purpose
Define a stable in-process contract so OpenFang can execute rustflow dataflow graphs as a workflow step runtime, with policy gates, structured diagnostics, and observable run events.

## 2. Versioning and Negotiation
- API version format: `major.minor` (example: `0.1`).
- Rule:
  - Major mismatch -> reject plugin load.
  - Minor mismatch -> allow if plugin minor >= required minor.
- Handshake response must include:
  - `plugin_name`
  - `plugin_version`
  - `api_version`
  - `supported_profiles`
  - `capabilities`

## 3. Rust Trait Contract (Control Plane -> Execution Plane)
```rust
pub trait DataflowPlugin: Send + Sync {
    fn handshake(&self) -> PluginHandshake;

    fn list_nodes(&self, req: ListNodesRequest) -> Result<ListNodesResponse, PluginError>;

    fn validate(&self, req: ValidateRequest) -> Result<ValidateResponse, PluginError>;

    fn inspect(&self, req: InspectRequest) -> Result<InspectResponse, PluginError>;

    fn run(&self, req: RunRequest) -> Result<Box<dyn RunEventStream>, PluginError>;

    fn cancel(&self, run_id: &str) -> Result<(), PluginError>;
}
```

## 4. Core Data Models

### 4.1 Profile and Capability
```json
{
  "profile": "lite|data|ai|full",
  "capabilities": ["csv", "parquet", "sql", "python", "mcp", "external_exec"]
}
```

### 4.2 Node Discovery
`list_nodes` returns `node_specs[]`:
```json
{
  "id": "io.csv.read",
  "display_name": "Read CSV",
  "category": "io",
  "inputs": [],
  "outputs": [{"name": "table", "dtype": "tabular"}],
  "config_schema": {"type": "object", "properties": {"path": {"type": "string"}}, "required": ["path"]},
  "risk_level": "low",
  "required_capabilities": ["csv"]
}
```

### 4.3 Validate
Input: `workflow_ir`, `profile`, `policy_context`.
Output:
```json
{
  "ok": false,
  "errors": [{"code": "E_NODE_UNSUPPORTED", "node_id": "x1", "message": "node type not available in profile"}],
  "warnings": [{"code": "W_SCHEMA_INFERRED", "node_id": "x2", "message": "schema inferred from sample"}],
  "normalized_ir": {"...": "..."}
}
```

### 4.4 Inspect
Output includes static diagnostics without executing full run:
```json
{
  "node_diagnostics": [{"node_id": "x1", "estimated_rows": 120000, "output_schema": [{"name": "id", "type": "int64"}]}],
  "lineage_preview": [{"from": "x1", "to": "x3"}],
  "cost_hint": {"cpu": "medium", "memory": "high"}
}
```

## 5. Run Protocol

### 5.1 Run Request
```json
{
  "run_id": "uuid",
  "tenant_id": "tenant-a",
  "actor": {"type": "agent|user|system", "id": "..."},
  "profile": "data",
  "workflow_ir": {"...": "..."},
  "inputs": {"dataset_ref": "artifact://..."},
  "policy_context": {"approval_ticket": "APR-123", "allowed_capabilities": ["csv", "sql"]},
  "runtime_limits": {"timeout_ms": 1800000, "max_memory_mb": 2048}
}
```

### 5.2 Event Stream Types
All events include common envelope:
```json
{"run_id":"uuid","ts":"2026-03-06T12:00:00Z","seq":12,"event":"...","payload":{}}
```

Supported `event` values:
1. `state_changed`
```json
{"event":"state_changed","payload":{"from":"pending","to":"running"}}
```
2. `progress`
```json
{"event":"progress","payload":{"node_id":"x3","percent":42,"message":"processing chunk 21/50"}}
```
3. `materialized`
```json
{"event":"materialized","payload":{"node_id":"x7","artifact_ref":"artifact://run/uuid/x7/output.parquet","schema":[{"name":"id","type":"int64"}]}}
```
4. `diagnostic`
```json
{"event":"diagnostic","payload":{"level":"warn","code":"W_CAST_LOSSY","node_id":"x9","message":"float to int cast may truncate"}}
```
5. `error`
```json
{"event":"error","payload":{"code":"E_RUNTIME_TIMEOUT","node_id":"x5","retryable":true,"message":"node execution timed out"}}
```
6. `state_changed` (terminal)
```json
{"event":"state_changed","payload":{"from":"running","to":"completed"}}
```

## 6. Error Taxonomy (Minimum)
- `E_PLUGIN_INCOMPATIBLE`
- `E_PROFILE_DENIED`
- `E_CAPABILITY_DENIED`
- `E_NODE_UNSUPPORTED`
- `E_CONFIG_INVALID`
- `E_IR_INVALID`
- `E_RUNTIME_TIMEOUT`
- `E_RUNTIME_OOM`
- `E_RUNTIME_PANIC`
- `E_IO_FAILURE`

Rules:
- every error has stable `code` and human `message`.
- `retryable` must be provided for runtime errors.
- OpenFang maps plugin error to workflow step failure reason + audit action.

## 7. Security and Policy Hooks
- OpenFang enforces approvals/capabilities **before** calling `run`.
- Plugin must re-check requested capabilities against run context and reject denied operations.
- In-process panic handling requirement: panic in plugin run must surface as `E_RUNTIME_PANIC` and not crash OpenFang process.
- Artifact references must be opaque IDs; no raw host path in API payloads.

## 8. Observability Requirements
- Correlation IDs: `run_id`, `workflow_run_id`, `node_id`, `trace_id`.
- Metrics:
  - run duration
  - node duration
  - records processed
  - bytes read/written
  - failure count by error code
- Logs must be structured JSON in plugin-facing adapter.

## 9. Compatibility with OpenFang Workflow Semantics
- Dataflow execution appears as one or more OpenFang workflow steps.
- Plugin terminal states map to OpenFang `WorkflowRunState`:
  - `completed` -> `Completed`
  - `failed|cancelled` -> `Failed`
- `materialized` artifacts can be bound to step output variables for downstream agent prompts.

## 10. Open Items (for v0.2)
1. Exact Workflow IR JSON schema (field-level canonical map).
2. Artifact storage API and retention policy.
3. Resource isolation strategy (thread pool, memory guard, sandbox boundary).
4. Backpressure and max event rate policy.
