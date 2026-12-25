# Repository Guidelines

## Project Structure & Module Organization
OpenFang is a Rust workspace centered in `crates/`:
- Core runtime/orchestration: `crates/openfang-runtime`, `crates/openfang-kernel`, `crates/openfang-api`, `crates/openfang-cli`
- Shared systems: `crates/openfang-types`, `crates/openfang-memory`, `crates/openfang-wire`, `crates/openfang-channels`
- Extensions: `crates/openfang-skills`, `crates/openfang-hands`, `crates/openfang-extensions`, `crates/openfang-migrate`, `crates/openfang-desktop`
- Agent templates: `agents/<agent-name>/agent.toml`
- SDKs/packages: `sdk/javascript`, `sdk/python`, `packages/whatsapp-gateway`
- Docs/assets/scripts: `docs/`, `public/assets/`, `scripts/`

## Build, Test, and Development Commands
Use workspace-level commands from the repository root:
```bash
cargo build --workspace
cargo test --workspace
cargo test -p openfang-kernel
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all
cargo run -p openfang-cli --bin openfang -- doctor
```
`build` compiles all crates, `test` runs all tests (or a single crate), `clippy` enforces zero warnings, `fmt` normalizes formatting, and `doctor` validates local setup.

## Coding Style & Naming Conventions
- Rust 2021 edition, rustfmt defaults (4-space indentation).
- Naming: `PascalCase` types, `snake_case` functions/modules, `SCREAMING_SNAKE_CASE` constants, `openfang-*` crate names.
- Prefer `?`/typed errors (`thiserror`) over `unwrap()` in library code.
- Add `///` docs for public types/functions.
- Reuse workspace dependencies in root `Cargo.toml` when adding crates.

## Testing Guidelines
- Add tests for every feature and bug fix.
- Integration tests live in `crates/<crate>/tests/*_test.rs`.
- Prefer isolated fixtures (`tempfile::TempDir`) and random port binding in network tests.
- Run before PR:
```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## Commit & Pull Request Guidelines
- Recent history favors short, lowercase summaries (for example: `bugfix batch`, `issue fixes`, `version bump`).
- For new work, prefer clear imperative messages with scope when possible (for example: `Fix session restore crash in kernel auth`).
- Keep PRs focused to one concern.
- PRs should include: what changed, why, verification commands run, and linked issue (if any).
- Include screenshots for UI changes and sample request/response for API behavior changes.
- CI must be green and at least one maintainer approval is required before merge.

## Security & Configuration Tips
- Start from `.env.example` and `openfang.toml.example`.
- Never commit API keys, tokens, or local secrets.
- Use environment variables for provider credentials during local/integration testing.
