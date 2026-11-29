# Development

StrideCtl is a TypeScript/Node.js project organized around backend adapters and a supervised runtime.

## Requirements

- Node.js 20 or newer.
- npm.

## Get the source

    git clone https://github.com/stridectl/stridectl.git
    cd stridectl
    npm install

## Build

    npm run build

Use the package scripts declared in package.json for type checking and tests; script names are authoritative in the checked-out revision.

## Project areas

- src/adapters/ — backend contracts and integrations.
- src/runtime/ — discovery, process lifecycle, sessions, and supervision.
- src/team/ — control-plane team integration.
- src/tui/ — terminal UI.
- test/ — automated tests.
- docs/ — architecture and project documentation.

## Contribution expectations

Changes should preserve:

- Native backend authentication boundaries.
- Adapter contract consistency.
- Explicit execution behavior.
- Permission enforcement.
- Session integrity and recovery semantics.
- Structured output handling where available.

Add or update tests for behavior changes. Avoid committing credentials, generated secrets, local session data, or unrelated workspace artifacts.
