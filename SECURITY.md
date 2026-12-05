# Security Policy

## Supported Versions

Security updates are maintained on the `main` branch and latest tagged release.

| Version | Supported |
| ------- | --------- |
| `main` / `v1.0.x` | Yes |

## Scope & Threat Model

Access Lab (`enki`) is a local loopback-only portfolio prototype using Python's standard library and SQLite. It enforces:

- Loopback-only socket binding (`127.0.0.1`, `localhost`, `::1`).
- Strict `Host`, `Origin`, and `Sec-Fetch-Site` guards against DNS rebinding and cross-origin requests.
- Defensive HTTP headers: `Content-Security-Policy` (`default-src 'self'; script-src 'self'; frame-ancestors 'none'`), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and `Cache-Control: no-store`.
- 16 KB JSON request payload ceiling and strict `Content-Type: application/json` enforcement.
- Path containment (`Path.resolve().is_relative_to(...)`), null-byte path rejection, and an explicit allowlist for `/docs/` documentation files.

Public deployment or reverse-proxying is explicitly out of scope.

## Reporting a Vulnerability

If you discover a security vulnerability in this repository, please report it privately using GitHub Security Advisories:

https://github.com/Ethan-da-Tech-Wizard/enki/security/advisories/new

Do not open public issues for suspected security vulnerabilities. Please include reproduction steps, affected file paths, and impact assessment. You can expect an initial acknowledgment within 72 hours.
