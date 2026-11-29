# Workspace Configuration

StrideCtl uses workspace.yaml as its workspace configuration surface.

## Purpose

The workspace file provides project-scoped configuration without replacing the native configuration and authentication systems of individual AI backends.

The documented configuration areas include:

- Workspace identity and name.
- Model preferences.
- Workspace rules.
- MCP configuration.
- Local and remote provider definitions.
- Backend-related settings.

## Schema authority

The exact schema and accepted keys are versioned with the source. Use the repository's workspace.yaml and validation implementation as the authoritative reference rather than copying an outdated example.

## Configuration principles

- Keep project configuration separate from provider credentials.
- Do not commit secrets, access tokens, or private keys.
- Prefer environment variables or native backend credential stores for secrets.
- Review remote MCP/provider endpoints before enabling them.
- Keep workspace settings portable and explicit.
- Validate configuration after changes.

Consult the current source and tests for exact field names, defaults, and validation behavior.
