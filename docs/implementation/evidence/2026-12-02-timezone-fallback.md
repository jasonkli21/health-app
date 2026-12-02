# Health timezone fallback verification · 2026-12-02

The scaffold job at Health `29f909311d4e2c62489dc279148e2a68e9bc88b5` reported 312 passes and two failures. The daily representative test rejected `US/Pacific` in `ObservationSchemaV1`. The preferred installation test received HTTP 422 from HealthKit import for the same alias. Both failures reproduced on clean Health with PostgreSQL 17.12, Python 3.12.14, and a system zoneinfo directory without that link. [Baseline CI](https://github.com/jasonkli21/health-app/actions/runs/45357897286)

The API now declares the Python `tzdata` fallback, pinned to 2026.6 in the development and hashed runtime locks. Only this package was added. Python's `ZoneInfo` can load the fallback when the host lacks a zone. The schema validator, alias handling, HealthKit ingest, consent and migration bytes were preserved.

- Native API suite with `PYTHONTZPATH=""` and a disposable migrated PostgreSQL database: 314 passed. This exercised the existing alias tests without using the system timezone database.
- Scaffold verification, API Ruff check and format, and mypy passed.
- Mobile lint, typecheck, and tests passed with pnpm 9.15.0. Vitest observed 178 passes in 37 files. Expo exported the iOS JavaScript bundle locally.
- The unchanged [private synthetic verifier](../../../verification-step4/README.md) completed its 26 scenarios with separate Health, PAS, and receiver processes. Each consent denial, foreign owner, cross-recipient request, and revoked source at the send fence produced zero receiver POSTs. The verified positive and lost ACK cases each had one receiver POST and published the recovered result. The ordinary confirmation route returned HTTP 422 in every scenario.

Reproduce the native regression from the root with the pinned API development environment and a disposable database.

```sh
PYTHONTZPATH="" TEST_DATABASE_URL="$DISPOSABLE_POSTGRES_URL" \
  python -m pytest -q -c services/api/pyproject.toml services/api/tests
corepack pnpm@9.15.0 --filter @personal-health/mobile lint
corepack pnpm@9.15.0 --filter @personal-health/mobile typecheck
corepack pnpm@9.15.0 --filter @personal-health/mobile test
corepack pnpm@9.15.0 --filter @personal-health/mobile exec expo export --platform ios --output-dir /tmp/health-ios-check
```

This is source and local synthetic verification. Health Assistant stays disabled. Native MCP exposure and external inference remain outside Health's authorized scope. Hosted CI and independent acceptance are separate.
