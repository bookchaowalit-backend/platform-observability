# Observability library contract

`platform-observability` provides in-process instrumentation for adopting
applications. Its contract status is `pilot` and its implementation lives in
this repo. Each application owns deployment and the destination of its
telemetry. [Machine-readable contract](../contract.json)

## Implemented interfaces

| ID | Interface | Source |
| --- | --- | --- |
| `observability.http.application-metrics` | An instrumented application can expose `GET /metrics` with an explicitly configured bearer token. | [Middleware](../src/platform_observability/middleware.py) |
| `observability.event.request-telemetry` | Structured request completion logs and redacted request spans use the server's route template and bounded labels. | [Middleware](../src/platform_observability/middleware.py) |
| `observability.event.otlp-traces` | An application can send traces over OTLP/HTTP to an explicitly configured receiver. | [Exporter](../src/platform_observability/export.py) |
| `observability.config.prometheus-scrape` | Reference private-network scrape configuration. | [Prometheus configuration](../config/prometheus.yaml) |
| `observability.config.alert-rules` | Example Prometheus rules for unavailable targets, sustained errors and request latency. An adopting application owns activation and delivery. | [Alert rules](../config/shared-alerts.yaml) |
| `observability.config.discovery-rbac` | Reference read-only EndpointSlice discovery permissions. | [Discovery RBAC](../config/discovery-rbac.yaml) |

Adopting applications call `platform_observability.instrument()` before
serving requests. The application supplies its metrics credential and trace
receiver URL. The library bounds export work and limits the fields it emits.
Deployment configuration, receiver availability and signal retention remain
with the operators of the adopting application and its provider.
[Shared runtime telemetry](shared-runtime.md)

## Rollout gates

- Verify telemetry redaction against the adopting application's request paths.
- Record and exercise retention in the selected receiver.
- Test failure, recovery and delivery before activating any alert receiver.

In the hosted estate, application errors go to the service's configured error
tracking, availability checks belong to Uptime Worker, and security audit
events belong to Security API and its Posture Monitor caller.
[Owner decision](DECISION-2026-11-04-library-not-service.md) · [Telemetry policy and retention decision](gates/BOO-160-telemetry-redaction-retention.md)
