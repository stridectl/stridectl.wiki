# Installation

This page describes the known development setup for StrideCtl. Consult the v0.3.0 release for the published release artifacts and current installation instructions.

## Requirements

- Node.js 20 or newer.
- npm.
- A supported native AI CLI installed separately for the backend you intend to use.

StrideCtl does not replace the native backend's installation or sign-in process.

## Build from source

Clone the repository:

    git clone https://github.com/stridectl/stridectl.git
    cd stridectl

Install dependencies and build:

    npm install
    npm run build

Use the repository's declared scripts and README for the exact development launch command.

## Configure native backends

Install and authenticate each desired backend using that backend's official instructions. StrideCtl delegates provider authentication to the native tool; it does not ask users to transfer provider credentials into StrideCtl.

## Verify the environment

Run the StrideCtl doctor command:

    stridectl doctor

The doctor workflow reports backend discovery and environment status. It is designed to inspect availability without reading provider secret values.

## Troubleshooting

- If a backend is not detected, verify that its executable is installed and available on PATH.
- If authentication is required, complete sign-in through the native backend.
- If a command is unavailable, check the installed StrideCtl version and stridectl --help.
- Do not paste API keys, tokens, or other credentials into diagnostic output or issue reports.
