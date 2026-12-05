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
- `Content-Security-Policy` headers (`default-src 'self'; script-src 'self'; frame-ancestors 'none'`).
- 16 KB JSON request payload ceiling and strict `Content-Type: application/json` enforcement.
- Path containment (`Path.resolve().is_relative_to(...)`) for static asset delivery and an explicit allowlist for documentation files.

Public deployment or reverse-proxying is explicitly out of scope.

## Reporting a Vulnerability

If you discover a security vulnerability in this repository, please report it responsibly:

1. **GitHub Security Advisories (preferred):** Open a private security advisory under the **Security** tab of `Ethan-da-Tech-Wizard/enki`.
2. **Email:** Contact the maintainer via GitHub profile contact details if private advisories are unavailable.

Please include reproduction steps, affected file paths, and impact assessment. You can expect an initial acknowledgment within 72 hours.
