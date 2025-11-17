# QR API

Strict, typed QR code generation service built with FastAPI. Aligns with the monorepo’s guard rules, mypy strict mode, Ruff linting, and 100% coverage policy.

## Endpoints
- `GET /health` — liveness check. More endpoints will be added during extraction from DiscordBot.

## Development
- `make lint` — guard checks, Ruff, mypy
- `make test` — pytest with coverage for `src` and `scripts`
- `make check` — lint + test

## Setup
1) `poetry install --with dev`
2) `poetry run hypercorn qr_api.asgi:app --bind 0.0.0.0:8080`

## Notes
- Guard script: `scripts/guard.py` (uses `libs/monorepo_guards`)
- Strict mypy and Ruff rules are configured in `pyproject.toml`

