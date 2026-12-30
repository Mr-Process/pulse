# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-29

### Added

- `ToolParam`, `ToolSpec` and `ToolCatalog` structs for `tools.json`.
- `validate_tools(text)` — checks schema_version 1, unique non-empty tool names,
  string-typed params and descriptions.
- Two tests for the validator, including a schema-violation case (seven tests total).
## [0.1.0] - 2026-12-29

### Added

- HTTP JSON client over `pkg/http` with a 30-second timeout.
- Two-tool dispatch (`echo`, `count`) and a `tools.json` schema.
- `run_agent` tool-call loop and a network-free `run_stub_loop` twin.
- Five tests, including a stubbed HTTP round trip.
- README with a captured screenshot, banner, mark and pass results.
- MIT license (NovaTerra Ventures LLC) and version metadata.

## 0.3.0 — 2026-12-30

- Library split: `package.blood` at the repo root is the library (no `main`), so it can be fetched as a dependency by package name.
- The CLI moved to `cli/`; `workspace.blood` members `[".", "cli"]`.
- Tests stay with the library.
