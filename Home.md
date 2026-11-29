<h1><span>StrideCtl</span></h1><p><strong><span>One Co-CLI. Multiple native AI backends. One unified user experience.</span></strong></p><p><span>StrideCtl is a command-line companion and orchestration layer for working with multiple AI coding agents through a unified interface.</span></p><p><span>Instead of replacing or forking existing AI tools, StrideCtl connects to their native CLI environments through backend adapters. It provides a consistent control plane for workspace management, execution, sessions, permissions, and telemetry while allowing each backend to retain ownership of its authentication and execution.</span></p><p><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/stridectl/stridectl"><span>https://github.com/stridectl/stridectl</span></a><br><strong><span>Release:</span></strong><span> </span><a href="https://github.com/stridectl/stridectl/releases/tag/v0.3.0"><span>v0.3.0</span></a><br><strong><span>Package:</span></strong><span> </span><code><span>@stridectl/cli</span></code><br><strong><span>Commands:</span></strong><span> </span><code><span>stridectl</span></code><span>, </span><code><span>stride</span></code></p><div><hr></div><h2><span>1. Why StrideCtl?</span></h2><p><span>AI development environments are increasingly distributed across different tools, providers, and execution environments.</span></p><p><span>Developers may use OpenCode, Codex, Goose, and other AI coding agents in the same development workflow.</span></p><p><span>Each tool has its own:</span></p><ul><li><p><span>Command interface</span></p></li><li><p><span>Authentication mechanism</span></p></li><li><p><span>Execution lifecycle</span></p></li><li><p><span>Session management</span></p></li><li><p><span>Output and streaming format</span></p></li><li><p><span>Error handling</span></p></li><li><p><span>Permission model</span></p></li></ul><p><span>StrideCtl provides a common interface without forcing these tools into a single provider or authentication system.</span></p><h3><span>Core objectives</span></h3><ul><li><p><span>Unified CLI experience.</span></p></li><li><p><span>Multiple interchangeable AI backends.</span></p></li><li><p><span>Native provider authentication.</span></p></li><li><p><span>Consistent session management.</span></p></li><li><p><span>Reliable execution and cancellation.</span></p></li><li><p><span>Workspace-level configuration.</span></p></li><li><p><span>Permission-aware orchestration.</span></p></li><li><p><span>Unified operational telemetry.</span></p></li><li><p><span>Extensible adapter architecture.</span></p></li></ul><div><hr></div><h2><span>2. Architectural Philosophy</span></h2><p><span>StrideCtl follows a separation-of-responsibilities model.</span></p>
Component | Responsibility
-- | --
StrideCtl Core | CLI, orchestration, workspace management
Backend Adapters | Normalize backend-specific interfaces
Native AI CLIs | Authentication and actual AI execution
Session Runtime | Session lifecycle and recovery
Execution Supervisor | Admission, concurrency, permissions
Telemetry | Health, usage, and operational metrics

<div><hr></div><h2><span>13. Project Status</span></h2><p><strong><span>Latest documented release: v0.3.0</span></strong></p><p><span>The project has completed its initial implementation stages covering:</span></p><ul><li><p><span>Adapter contracts and backend discovery</span></p></li><li><p><span>Unified execution and streaming</span></p></li><li><p><span>Session management</span></p></li><li><p><span>Runtime reliability</span></p></li><li><p><span>Execution supervision</span></p></li><li><p><span>Permission governance</span></p></li><li><p><span>Atomic session integrity</span></p></li><li><p><span>Integration and release readiness</span></p></li><li><p><span>Consumer installation validation</span></p></li></ul><p><span>Future development can extend backend integrations and orchestration capabilities while preserving the existing architectural boundaries.</span></p><div><hr></div><h2><span>Project Principle</span></h2><p><strong><span>One Co-CLI. Multiple native AI backends. One unified user experience.</span></strong></p><p><span>StrideCtl aims to make multi-agent development environments interoperable without sacrificing native tool identity, authentication, or execution autonomy.</span></p># StrideCtl

**One Co-CLI. Multiple native AI backends. One unified user experience.**

StrideCtl is a command-line companion and orchestration layer for working with multiple AI coding agents through a unified interface.

Instead of replacing or forking existing AI tools, StrideCtl connects to their native CLI environments through backend adapters. It provides a consistent control plane for workspace management, execution, sessions, permissions, and telemetry while allowing each backend to retain ownership of its authentication and execution.

**Repository:** https://github.com/stridectl/stridectl  
**Release:** [[v0.3.0](https://github.com/stridectl/stridectl/releases/tag/v0.3.0)](https://github.com/stridectl/stridectl/releases/tag/v0.3.0)  
**Package:** `@stridectl/cli`  
**Commands:** `stridectl`, `stride`

---

## 1. Why StrideCtl?

AI development environments are increasingly distributed across different tools, providers, and execution environments.

Developers may use OpenCode, Codex, Goose, and other AI coding agents in the same development workflow.

Each tool has its own:

- Command interface
- Authentication mechanism
- Execution lifecycle
- Session management
- Output and streaming format
- Error handling
- Permission model

StrideCtl provides a common interface without forcing these tools into a single provider or authentication system.

### Core objectives

- Unified CLI experience.
- Multiple interchangeable AI backends.
- Native provider authentication.
- Consistent session management.
- Reliable execution and cancellation.
- Workspace-level configuration.
- Permission-aware orchestration.
- Unified operational telemetry.
- Extensible adapter architecture.

---

## 2. Architectural Philosophy

StrideCtl follows a separation-of-responsibilities model.

| Component | Responsibility |
|---|---|
| StrideCtl Core | CLI, orchestration, workspace management |
| Backend Adapters | Normalize backend-specific interfaces |
| Native AI CLIs | Authentication and actual AI execution |
| Session Runtime | Session lifecycle and recovery |
| Execution Supervisor | Admission, concurrency, permissions |
| Telemetry | Health, usage, and operational metrics |

### Fundamental principle

**StrideCtl coordinates native AI tools; it does not impersonate or replace them.**

Provider-native authentication remains under the control of the respective backend.

---

## 3. Supported Backend Architecture

StrideCtl uses an adapter-based architecture.

Initial backend integrations:

- OpenCode
- Codex
- Goose

Adapters provide a common contract for:

- Backend discovery
- Capability inspection
- Execution preparation
- Execution
- Streaming
- Termination
- Error normalization

New backends can be integrated without redesigning the entire CLI.

---

## 4. Installation

### Requirements

- Node.js >= 20
- npm
- At least one supported native AI CLI installed and configured

### Development installation

Clone the repository:

```bash
git clone https://github.com/stridectl/stridectl.git
cd stridectl
```

Install dependencies:

```bash
npm install
```

Build:

```bash
npm run build
```

Run the development CLI using the project's configured development script.

### Consumer installation

The project provides a packaged release artifact.

Refer to the [[v0.3.0 release](https://github.com/stridectl/stridectl/releases/tag/v0.3.0)](https://github.com/stridectl/stridectl/releases/tag/v0.3.0) for release information.

Note: npm publication is separate from the GitHub release process.

---

## 5. Quick Start

Check the local environment and available backends:

```bash
stridectl doctor
```

Inspect available sessions:

```bash
stridectl session list
```

Inspect a particular session:

```bash
stridectl session inspect <session-id>
```

Recover an interrupted session where supported:

```bash
stridectl session recover <session-id>
```

Inspect runtime telemetry:

```bash
stridectl telemetry
```

Run:

```bash
stridectl --help
```

for the available commands and options.

---

## 6. Workspace Configuration

StrideCtl uses `workspace.yaml` as its workspace configuration surface.

The configuration supports:

- Workspace identity
- Model preferences
- Workspace rules
- MCP configuration
- Local and remote providers
- Backend-related settings

This separates project configuration from the underlying native AI CLI installations.

---

## 7. Sessions and Execution

StrideCtl provides a unified session runtime.

Key capabilities include:

- Session creation and inspection
- Streaming execution output
- Execution cancellation
- Bounded execution timeouts
- Error classification
- Interrupted-session recovery
- Atomic session persistence

Session data is stored locally under:

```text
~/.stridectl/sessions/
```

The runtime applies restrictive filesystem permissions to session storage.

---

## 8. Permissions and Security

Security is an architectural concern rather than an optional feature.

Important boundaries:

1. Native provider credentials remain with their native applications.
2. StrideCtl does not need to extract provider secrets to detect backend availability.
3. Execution is governed by permission policies.
4. Session storage uses restrictive permissions.
5. Execution supervision enforces runtime boundaries.
6. Backend-specific errors are normalized without removing their operational meaning.

StrideCtl's control-plane authentication, where used, is separate from native provider authentication.

---

## 9. Telemetry and Reliability

StrideCtl provides operational visibility into its execution environment.

Telemetry includes:

- Runtime health
- Execution statistics
- Session activity
- Usage aggregation
- Concurrency information

Reliability mechanisms include:

- Bounded timeouts
- Cancellation
- Graceful shutdown
- Orphan recovery
- Atomic persistence
- Permission enforcement

---

## 10. Project Structure

The principal source organization is:

```text
src/
├── adapters/
│   ├── schema.ts
│   ├── contract.ts
│   ├── backends.ts
│   ├── opencode.ts
│   ├── codex.ts
│   ├── goose.ts
│   └── errors.ts
│
├── runtime/
│   ├── discover.ts
│   ├── installer.ts
│   ├── spawner.ts
│   ├── sessions.ts
│   └── supervisor.ts
│
├── team/
│   ├── auth.ts
│   ├── keys.ts
│   └── sync.ts
│
├── tui/
│   └── SessionView.tsx
│
└── index.tsx

docs/
test/
workspace.yaml
```

---

## 11. Development and Contributions

StrideCtl is designed around modularity and backend independence.

Development contributions should preserve:

- Adapter contract stability
- Native authentication boundaries
- Explicit execution behavior
- Session integrity
- Permission enforcement
- Cross-backend compatibility
- Testable runtime behavior

Before submitting changes, run the project's available validation and test commands.

Repository:

https://github.com/stridectl/stridectl

---

## 12. Wiki Navigation

The following pages form the planned documentation structure.

| Wiki Page | Description |
|---|---|
| [[Home](https://github.com/stridectl/stridectl/wiki/Home)](Home) | Project overview and documentation entry point |
| [[Architecture](https://github.com/stridectl/stridectl/wiki/Architecture)](Architecture) | Core architecture and design principles |
| [[Installation](https://github.com/stridectl/stridectl/wiki/Installation)](Installation) | Environment requirements and installation |
| [[Quick-Start](https://github.com/stridectl/stridectl/wiki/Quick-Start)](Quick-Start) | Common commands and workflows |
| [[Backend-Adapters](https://github.com/stridectl/stridectl/wiki/Backend-Adapters)](Backend-Adapters) | OpenCode, Codex, Goose and adapter contracts |
| [[Workspace-Configuration](https://github.com/stridectl/stridectl/wiki/Workspace-Configuration)](Workspace-Configuration) | `workspace.yaml` and workspace profiles |
| [[Sessions-and-Execution](https://github.com/stridectl/stridectl/wiki/Sessions-and-Execution)](Sessions-and-Execution) | Execution lifecycle and session management |
| [[Permissions-and-Security](https://github.com/stridectl/stridectl/wiki/Permissions-and-Security)](Permissions-and-Security) | Permission policies and security boundaries |
| [[Telemetry](https://github.com/stridectl/stridectl/wiki/Telemetry)](Telemetry) | Health, usage, and operational metrics |
| [[Development](https://github.com/stridectl/stridectl/wiki/Development)](Development) | Testing and contribution workflow |
| [[Releases](https://github.com/stridectl/stridectl/wiki/Releases)](Releases) | Release history and compatibility |

---

## 13. Project Status

**Latest documented release: v0.3.0**

The project has completed its initial implementation stages covering:

- Adapter contracts and backend discovery
- Unified execution and streaming
- Session management
- Runtime reliability
- Execution supervision
- Permission governance
- Atomic session integrity
- Integration and release readiness
- Consumer installation validation

Future development can extend backend integrations and orchestration capabilities while preserving the existing architectural boundaries.

---

## Project Principle

**One Co-CLI. Multiple native AI backends. One unified user experience.**

StrideCtl aims to make multi-agent development environments interoperable without sacrificing native tool identity, authentication, or execution autonomy.