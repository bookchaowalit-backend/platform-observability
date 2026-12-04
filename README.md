# platform-observability

## Scope

This repository owns the Python library for structured request logs,
authenticated metrics and redacted traces. It also holds reference Prometheus
scrape, rule and discovery configuration. The owner chose in-process
instrumentation on 2026-11-04 and deferred deployment of a shared collector
or scraper. [Owner decision](docs/DECISION-2026-11-04-library-not-service.md)

## Boundary

- Owner: `bookchaowalit-backend`
- Repository: `platform-observability`
- Target remote: `https://github.com/bookchaowalit-backend/platform-observability.git`
- Contract: `book-platform.contract.v1`
- Status: `pilot` for the implemented library and reference configuration
- Data owner: none. Each adopting application controls its telemetry destinations and retention.

Applications install and configure the library in their own process. The
platform registry maps this library's `pilot` contract to
`local-scaffold` with `implementation_status: local-pilot`.
[Shared runtime telemetry](docs/shared-runtime.md)

## Local verification

Run from this repository (Python 3.11+, no third-party packages):

```bash
bash scripts/check.sh
```

The check validates `contract.json` against
[`schema/book-platform.contract.v1.schema.json`](schema/book-platform.contract.v1.schema.json),
confirms that the README and [`docs/CONTRACT-SURFACE.md`](docs/CONTRACT-SURFACE.md)
agree with the contract, and runs the unit tests in `tests/`. GitHub Actions
runs the same command on every push and pull request
(`.github/workflows/check.yml`).

`scripts/check_schema_pin.py` fails when the vendored schema no longer
matches the sha256 pinned in `schema/book-platform.contract.v1.schema.json.sha256`
(the canonical copy lives in `bookchaowalit-backend-core/contracts/`; change it
there first, then copy the schema and its pin here). Pass
`--canonical ../platform-backend-core` to also compare with a local checkout.

The `platform_observability` package (`src/`) has third-party dependencies,
locked in `uv.lock`. Install them with `uv sync --frozen --all-extras`, then
run `ruff check .`, `mypy` and `python -m pytest` (tests/ and runtime_tests/).
CI runs the same through the shared `ci-python` workflow, with a coverage gate.

## Contract surface

Dependencies: none. The interfaces this boundary owns or consumes, with
their auth, idempotency and error behaviour, are listed in
[`docs/CONTRACT-SURFACE.md`](docs/CONTRACT-SURFACE.md). Planned work is tracked
in [`docs/UPGRADE-PLAN.md`](docs/UPGRADE-PLAN.md).

## Migration gate

Before adopting the library in a service, verify telemetry redaction, metrics
authentication, export failures and rollback in that application's staging
environment. Any proposed collector or alert receiver needs its own retention
and delivery evidence.

When ownership or capabilities change, verify the matching Book Platform
registry row and the Ops CLI bootstrap revision together. The hub's platform
repository guard checks the contract with the owning checkout.

## บทบาทและขั้นตอนปฏิบัติ

[คู่มือการทำงาน ผลเมื่อผ่านและเมื่อพัก พร้อมหลักฐานรายบทบาท](docs/lifecycle/APPLICATION-ROLE-ACTIONS.md)
