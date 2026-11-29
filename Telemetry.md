# Telemetry

StrideCtl includes a telemetry command for operational visibility.

Run:

    stridectl telemetry

## Purpose

Telemetry helps operators understand runtime condition and execution activity. The implementation includes health and usage aggregation and supervisor-related operational information.

## Interpretation

Telemetry is an operational view, not a guarantee that a backend or remote provider is healthy. Interpret reported values alongside backend status, session state, and the relevant provider's own diagnostics.

## Privacy and credentials

Diagnostic output should not expose provider secret values. Before sharing telemetry, review it for project paths, identifiers, prompts, or other context that may be sensitive.

## Further detail

The exact metrics and output formats are implementation- and version-dependent. Consult the current CLI help and telemetry implementation before building automation around specific fields.
