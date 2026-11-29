# Quick Start

This page introduces the primary StrideCtl command surfaces. Exact options may vary by release; use stridectl --help and the installed version's command help as the final reference.

## 1. Check your environment

    stridectl doctor

Use the doctor report to see which supported backend executables are discoverable and whether their local authentication appears available.

## 2. Review available commands

    stridectl --help

## 3. Inspect sessions

List known sessions:

    stridectl session list

Inspect one session:

    stridectl session inspect <session-id>

## 4. Recover an interrupted session

Where supported, request recovery with:

    stridectl session recover <session-id>

Review the session state and recovery result before continuing work.

## 5. Inspect telemetry

    stridectl telemetry

Telemetry provides operational visibility into runtime health and usage aggregation.

## 6. Configure a workspace

StrideCtl uses workspace.yaml for workspace-level settings. See Workspace Configuration for the configuration boundary and safety guidance.

## Important

StrideCtl is an orchestration layer. Install and authenticate native backends independently. Do not assume that installing StrideCtl also installs or authenticates OpenCode, Codex, or Goose.
