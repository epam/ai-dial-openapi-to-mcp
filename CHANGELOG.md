# Changelog

All notable changes to OpenAPI to MCP are documented in this file.

The project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- The OpenAPI spec can be loaded from a URL (`openapi_url`: `X-OPENAPI-URL` header, `_meta.ai_dial_config.openapi_url` or `_meta.openapi_url`, or the new **OpenAPI Spec URL** application property). JSON and YAML are detected from the content and Swagger 2.0 is converted to OpenAPI 3.0. An inline spec takes precedence. Fetched schemas are cached per URL and set of forwarded headers, with a stale fallback when a refetch fails. New settings: `OPENAPI_FETCH_TIMEOUT`, `OPENAPI_FETCH_MAX_BYTES`, `OPENAPI_URL_CACHE_TTL`, `OPENAPI_URL_CACHE_STALE_TTL`, `OPENAPI_URL_CACHE_MAX_ENTRIES`, `OPENAPI_FETCH_SEND_AUTH`. See [CONFIGURATION.md](CONFIGURATION.md#openapi-spec-by-url).
- An inline `openapi` value may be JSON/YAML text as well as an object.
- `MCP_DEREFERENCE_SCHEMAS=false` keeps `$ref`/`$defs` in tool schemas, for large recursive specs where inlining is too expensive.

### Security

- Schema requests for a client-supplied `openapi_url` are anonymous, do not follow redirects and accept only `http`/`https`. `extra_headers` and the DIAL credential are sent to the schema host only when the operator sets `OPENAPI_FETCH_SEND_AUTH=true`. Pin `base_url` when using `openapi_url`. See [docs/security.md](docs/security.md).

### Fixed

- Request bodies that are objects without declared properties (for example DIAL Core's `ProxyRequest`) are sent as the whole body instead of being wrapped as `{"body": ...}`, which made DIAL Core answer "Unknown deployment".
- The application schema is compatible with DIAL core and the admin UI: `openapi` accepts an object or a string, `openapi_url` is an alternative to it, and the property order is updated.

## [0.3.0-rc.0] - 2026-11-10

### Fixed

- `multipart/form-data` properties with `format: binary` (single or array) are sent as real file parts with a filename and content type instead of plain form fields, so file upload endpoints accept them. File values can be text, a `data:` URI, or an object `{filename, content, contentType, encoding}`. See [docs/file-uploads.md](docs/file-uploads.md).
- Path parameters that keep `/` also accept one trailing `/` (`folder/sub/`), so folder addresses such as metadata listings can be built; other empty segments are still rejected.
- A file argument passed as a JSON-serialized object string (`"{\"filename\": \"SKILL.md\", \"content\": ...}"`) is read as the file object instead of being uploaded as text under the field name.
- Path parameters keep `.` (`SKILL.md` was sent as `SKILL%2Emd`), and keep `/` when the parameter is marked `x-mcp-allow-reserved: true` / `allowReserved: true` or `PATH_PARAMS_ALLOW_RESERVED=true` is set. Empty, `.` and `..` segments are rejected. See [docs/path-parameters.md](docs/path-parameters.md).
- Tool results are built from the whole HTTP response: text bodies are returned as text, images/audio/binary bodies as base64 content (they failed or were corrupted), the status and headers such as `ETag` are returned in `_meta` and a status line, and non-JSON bodies no longer fail output validation. `MCP_VALIDATE_OUTPUT=false` or `x-mcp: {validateOutput: false}` turns validation off. See [docs/responses.md](docs/responses.md).

### Documentation

- Dropped destination-allowlist and egress-control claims.

## [0.2.2] - 2026-11-10

- Synchronized `development` into `release-0.2`; no functional changes.

## [0.2.1] - 2026-08-20

### Added

- `/health` and `/ready` endpoints and OpenTelemetry metrics, traces and logs.

### Fixed

- A null or empty OpenAPI spec is treated as no spec and returns the default tools.

## [0.2.0] - 2026-08-11

### Added

- Machine-readable credential `404` and `401` status handling.

### Documentation

- Dropped destination-allowlist and egress-control claims.

## [0.1.0] - 2026-07-29

### Added

- Initial open-source release of the streamable-HTTP OpenAPI-to-MCP bridge.
- Dynamic OpenAPI 3.x tool generation, Swagger 2.0 conversion.
- Process-local LRU/TTL cache for generated MCP definitions and HTTP clients.
- Request-scoped DIAL external-service credential resolution with machine-readable `404`, `401` sign-in challenge, and `500` error metadata.
- Operator-configurable outbound header block list and optional allowlist. An unset allowlist permits non-blocked headers, an explicitly empty allowlist permits none, and a populated allowlist restricts forwarding to listed names.
- Package, container, contribution, security-reporting, and technical documentation.

### Security

- Forwarded header values and DIAL credentials remain request-scoped; cached entries contain no header values or credentials.
- Redirect following is disabled, sensitive values are excluded from logs, and DIAL credential failures do not fall back to unauthenticated requests.
- Documented the client-selected destination trust boundary; operators may add network restrictions according to their environment.

[Unreleased]: https://github.com/epam/ai-dial-openapi-to-mcp/compare/0.3.0-rc.0...HEAD
[0.3.0-rc.0]: https://github.com/epam/ai-dial-openapi-to-mcp/releases/tag/0.3.0-rc.0
[0.2.2]: https://github.com/epam/ai-dial-openapi-to-mcp/releases/tag/0.2.2
[0.2.1]: https://github.com/epam/ai-dial-openapi-to-mcp/releases/tag/0.2.1
[0.2.0]: https://github.com/epam/ai-dial-openapi-to-mcp/releases/tag/0.2.0
[0.1.0]: https://github.com/epam/ai-dial-openapi-to-mcp/releases/tag/v0.1.0
