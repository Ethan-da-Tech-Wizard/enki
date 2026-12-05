# Access Lab

[![CI](https://github.com/Ethan-da-Tech-Wizard/enki/actions/workflows/ci.yml/badge.svg)](https://github.com/Ethan-da-Tech-Wizard/enki/actions/workflows/ci.yml)

An independent portfolio prototype connecting team-seat requests, cost previews, simulated billing, access, and notifications.

**Status:** Local portfolio demonstration  
**Built with:** Python standard library, SQLite, HTML/CSS/JavaScript

[Project guide](docs/PROJECT_GUIDE.md) · [Every file explained](docs/FILE_GUIDE.md) · [Licenses and dependencies](docs/LICENSE_REVIEW.md) · [Security policy](SECURITY.md)

![Access Lab live workspace UI](docs/assets/enki-live-ui.png)

## Quickstart

Requires Python 3.10+ (standard library only, no third-party packages required).

```sh
# Start the loopback-only local server (http://127.0.0.1:8765)
python3 -m app.server

# Run the full unit and HTTP integration test suite
python3 -m unittest discover -s tests -v
```

[Detailed setup, usage, and development notes](PROJECT_NOTES.md) preserve the previous project documentation.

## Start here

- [app/domain.py](app/domain.py) — Deterministic demo policy and persistent business transitions. Defines `DomainError`, `now`, `require_fields`, `valid_key`, `Store`.
- [app/server.py](app/server.py) — Loopback-only HTTP interface (`is_loopback`, `Handler`, `make_server`, `main`) with DNS rebinding/origin guards and defensive headers (`CSP`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`).
- [docs/walkthrough.md](docs/walkthrough.md) — Documentation: Two-minute demo.
- [docs/case-study.md](docs/case-study.md) — Documentation: Access Lab — portfolio case study. Covers The question; Why this question; The product decision.

## Repository layout

| Path | Role |
| --- | --- |
| [app/](app/) | Application modules and user interface. |
| [docs/](docs/) | Project documentation, decisions, live UI screenshot, and reference material. |
| [tests/](tests/) | Automated checks and test fixtures. |
| [verification/](verification/) | Recorded verification evidence and supporting checks. |

## Scope, security & current limits

All people, prices, organizations, and payment results are fictional. This is an independent concept, not a GitKraken product. Keep the demo bound to loopback (`127.0.0.1`); source publication is not authorization to host the application publicly. See [SECURITY.md](SECURITY.md) for security controls and vulnerability reporting.

## License

Original project code retains **MIT** terms in [LICENSE](LICENSE). Third-party libraries, media, data, models, and tools retain their own terms. See the [license review](docs/LICENSE_REVIEW.md) and [dependency inventory](docs/DEPENDENCIES.csv).
