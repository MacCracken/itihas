# Security Policy

## Scope

Itihas is a pure historical data library providing civilization, era, event, campaign, site, trade route, calendar, and figure metadata for Cyrius. The queries read tables compiled into the library and perform no I/O but log lines on stderr. The one exception is `hoosh_post` (and `llm_answer`, which calls it): it opens a TCP connection to 127.0.0.1 on the port the caller names, and only when it is called.

## Attack Surface

| Area | Risk | Mitigation |
|------|------|------------|
| String processing | Buffer overflows | Cyrius Str type handles length; no raw pointer string ops in library code |
| Heap allocation | Allocation exhaustion | Fixed data set (338 entities) in static storage once built; `itihas_xalloc` ends the process with a message when memory is refused |
| Year lookups | Integer overflow on extreme years | Bounded by i64 range; no arithmetic overflow in lookups |
| Hoosh reply | Hostile or cut-short HTTP response | Bounded buffer, 30 s send and receive timeouts, a body shorter than its Content-Length refused |
| Dependencies | Supply chain | Cyrius stdlib only, with hashes in `cyrius.lock`; bote only when the `mcp` feature is on |

## Supported Versions

| Version | Supported |
|---------|-----------|
| 2.x (Cyrius) | The latest release |
| 1.x (Rust) | Unsupported. The source is in git history only (`rust-old/`, removed after the port completed) |

## Reporting

- Contact: **security@agnos.dev**
- Do not open public issues for security vulnerabilities
- 48-hour acknowledgement SLA
- 90-day coordinated disclosure

## Design Principles

- No `unsafe` equivalent — memory is static arrays, the stack or `alloc`, read and written with `load64`/`store64`
- No network I/O but the loopback request above
- Minimal dependency surface (vendored Cyrius stdlib only)
- All data statically defined at compile time
