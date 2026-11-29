# Architecture

StrideCtl is a control-plane CLI for coordinating native AI coding CLIs through a common interface.

## Design principle

**StrideCtl coordinates native AI tools; it does not impersonate or replace them.**

The architecture separates orchestration from provider-owned authentication and execution. Backend-specific behavior is isolated behind adapters, while StrideCtl provides shared workspace, session, supervision, permission, and telemetry capabilities.

## Main components

| Component | Responsibility |
|---|---|
| CLI / Core | User-facing commands and orchestration |
| Backend adapters | Backend discovery and normalized execution interfaces |
| Native AI CLIs | Provider authentication and AI execution |
| Runtime | Process discovery, execution lifecycle, and sessions |
| Supervisor | Admission, concurrency, shutdown, and permission enforcement |
| Team integration | Separate control-plane authentication and synchronization |
| Telemetry | Runtime health and usage aggregation |

## Adapter boundary

Adapters normalize backend-specific operations such as discovery, execution preparation, streaming, termination, and error reporting. The core should depend on the adapter contract rather than parsing provider-specific terminal output wherever a structured interface is available.

## Identity and authentication

Native provider authentication remains with each native CLI. StrideCtl must not impersonate provider applications or replace provider sign-in. Any StrideCtl team/control-plane authentication is a separate concern.

## Execution boundary

Execution is explicit and supervised. The runtime is responsible for bounded execution, cancellation, session integrity, recovery, and permission checks. StrideCtl should not silently start background agents or daemons as a side effect of ordinary discovery.

## Extensibility

New backends should be added through adapters that satisfy the shared contract. Backend-specific capabilities and limitations should remain visible rather than being hidden behind misleading feature parity.

## Source map

Relevant implementation areas include src/adapters/, src/runtime/, src/team/, and src/tui/. The repository source and tests are authoritative for implementation details.
