# Permissions and Security

Security boundaries are part of StrideCtl's architecture.

## Native authentication

Provider authentication remains with the native backend. StrideCtl should not impersonate provider applications, replace native sign-in, or require users to copy provider secrets into its own configuration.

Backend discovery may check whether expected environment variables or native configuration locations exist, but should not read or disclose secret values.

## Execution permissions

The execution supervisor applies permission policy at the execution boundary. Permission decisions should be explicit, auditable, and enforced before work is admitted.

## Local session data

Session storage is located at ~/.stridectl/sessions/. The implementation uses restrictive directory and file permissions on supported POSIX systems.

## Remote integrations

Review remote MCP servers, providers, and endpoints before enabling them. Only provide the minimum credentials and permissions required by the integration.

## Reporting security issues

Do not publish credentials, tokens, private workspace content, or exploitable details in public issues. Follow the repository's security reporting guidance.
