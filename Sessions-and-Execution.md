# Sessions and Execution

StrideCtl provides a unified runtime for managing AI backend execution and session state.

## Capabilities

The implemented runtime areas include:

- Execution preparation and dispatch through backend adapters.
- Streaming normalized backend output.
- Execution cancellation and termination.
- Bounded timeouts.
- Error classification.
- Session listing and inspection.
- Interrupted-session recovery.
- Atomic session persistence.

## Session storage

Local session data is stored under:

    ~/.stridectl/sessions/

The implementation applies restrictive permissions to session directories and files (directory mode 0700 and file mode 0600 on supported POSIX systems).

## Lifecycle and reliability

The runtime and supervisor coordinate execution admission, bounded work, cancellation, graceful shutdown, and recovery. Backend-specific errors are normalized into categories such as authentication required, rate limited, timeout, cancelled, binary missing, and execution failed.

## Operational guidance

- Inspect a session before attempting recovery.
- Treat recovery as a state transition, not proof that the backend operation completed successfully.
- Do not manually edit session files while StrideCtl is running.
- Protect the local account and session directory because session records may contain project or execution context.

Use the CLI's session help output for exact command options.
