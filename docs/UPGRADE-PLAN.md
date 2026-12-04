# Observability library upgrade plan

## Current state

The Python instrumentation library, privacy fixtures and reference configuration
are in this repository. The contract gate checks the schema pin and documented
interfaces. The owner decision governs shared collector deployment.
[Runtime](shared-runtime.md) · [Owner decision](DECISION-2026-11-04-library-not-service.md)

## Backlog

### Library adoption

- Verify redaction, metrics authorization and export failure with the adopting
  application's request paths and receiver on staging.
- Record the retention owner and test alert delivery if an adopting application
  provisions a collector or receiver.

### Contract verification

- Replace the vendored schema and its pin with a reusable workflow or tagged
  package from `bookchaowalit-backend-core` once one exists.
- Verify changes to the contract against the paired hub registry and bootstrap
  revisions using the hub's platform repository guard.

## Historical evidence from the original boundary split

- `schema/book-platform.contract.v1.schema.json.sha256` pins the canonical
  schema digest; `scripts/check_schema_pin.py` fails on drift (and, with
  `--canonical`, compares with a local backend-core checkout). It runs in
  `scripts/check.sh` and as its own CI step.
- `scripts/check_registry_alignment.py --solo-empire PATH` checked the old
  contract against the archived registry. Observability revision `2a6dda6`
  retained the legacy references; the current contract checks the owning files.
- `tests/test_drift_checks.py` covers both checks offline.
- Registry alignment verified read-only against `solo-empire` `5b43c85`: no
  field drift and no missing source paths.

## Done in pass 1

- `contract.json`: registry-aligned `capabilities`, `depends_on`,
  `source_paths`, `source_status`, `migration_gates`, and an `interfaces` list
  derived from the current source.
- `schema/book-platform.contract.v1.schema.json` plus a dependency-free
  validator in `scripts/check.py` (schema, README/contract agreement,
  interface documentation, placeholder and path-traversal checks).
- `tests/test_contract_check.py` (19 tests) and `.github/workflows/check.yml`.
- `docs/CONTRACT-SURFACE.md` documenting the owned and consumed interfaces.
