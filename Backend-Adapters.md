# Backend Adapters

StrideCtl uses adapters to integrate native AI coding CLIs through a common contract.

## Initial integrations

- OpenCode
- Codex
- Goose

The adapter layer is intended to keep backend-specific behavior out of the orchestration core.

## Adapter responsibilities

Depending on backend capabilities, an adapter participates in:

- Backend discovery and availability reporting.
- Capability and version inspection.
- Execution preparation.
- Execution and output streaming.
- Process termination.
- Error normalization.

The shared contract is defined in the repository's adapter implementation, including src/adapters/contract.ts and related schema and backend modules.

## Native ownership

Adapters do not take ownership of provider identity or sign-in. Authentication remains with the native CLI and its supported configuration. StrideCtl's discovery should avoid reading secret values.

## Structured interfaces

Prefer structured protocols, SDKs, and machine-readable streams over parsing human-oriented terminal output. Where a backend only exposes a limited interface, document the limitation explicitly.

## Adding a backend

A contribution adding a backend should:

1. Implement the shared adapter contract.
2. Report supported capabilities accurately.
3. Normalize errors without discarding useful backend context.
4. Respect native authentication boundaries.
5. Cover discovery, execution, streaming, and termination behavior with tests where applicable.
6. Document backend-specific requirements and limitations.

Do not assume that all backends provide identical capabilities or lifecycle semantics.
