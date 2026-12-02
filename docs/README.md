# OpenAPI to MCP Documentation

This folder contains technical documentation for OpenAPI to MCP.

## Contents

| Document | Description |
|---|---|
| [DIAL application setup](dial-application-setup.md) | Registering the Application Runner in DIAL and configuring an application: OpenAPI spec, base URL, extra headers, external-service auth, and the application schema endpoint. |
| [Architecture](architecture.md) | Request lifecycle, trust boundaries, cache ownership, and service components. |
| [Security](security.md) | Outbound policy, credentials, header forwarding, and deployment assumptions. |
| [Testing](testing.md) | Unit, policy, integration, and container verification. |
| [Path parameters](path-parameters.md) | How path parameters are encoded and when `/` is kept. |
| [File uploads](file-uploads.md) | Sending `multipart/form-data` file parts. |
| [Responses](responses.md) | How HTTP responses become MCP tool results and output validation. |

## Related Documentation

- [Configuration reference](../CONFIGURATION.md)
- [Main README](../README.md)
- [Security reporting](../SECURITY.md)
