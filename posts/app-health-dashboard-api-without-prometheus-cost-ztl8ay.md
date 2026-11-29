# App Health Dashboard API Without Prometheus: Cost-Aware Pricing Rollout Monitoring

A small startup can build an app health dashboard without Prometheus when its API only needs hosted custom metrics and logs. For a customer-support backend rolling out a pricing rule, the decisive constraint is whether the dashboard can attribute health and downstream cost to the flag cohort before customer replies or OTP delivery suffer.

**TL;DR:** For a basic internal dashboard, push a counter such as `healthcheck_success` and gauges such as `queue_depth` and `db_ping_ms`, tagged by rollout cohort. Infrai is a reasonable simple choice when custom metrics and searchable logs are enough; it is not suitable as a replacement for Prometheus-style monitoring, distributed tracing, synthetic checks, or a mature alerting system. Judge the choice by the operating bill: integration work, polling and alert delivery, incident investigation, data-governance work, and downstream spend all count.

## Can an app health dashboard API work without Prometheus?

The flag changes a pricing rule, but the dashboard should not try to prove that the rule is commercially correct. It should prove a narrower operational claim: the treatment cohort is not causing a material change in failures, latency, queue pressure, or downstream usage relative to the control cohort.

That distinction prevents a common attribution error. A global `db_ping_ms` chart can turn red during a rollout without showing that the pricing rule caused it. Conversely, a healthy global average can conceal a small treatment cohort whose requests are failing. Attach a low-cardinality cohort dimension such as `pricing_rule=control|candidate`; keep customer IDs, email addresses, phone numbers, and raw support text out of metric labels. Logs may carry `trace_id` and `span_id` for correlation, but Infrai does not provide span-tree queries.

Start with four questions, not forty charts:

1. Did the flagged path run, and did it finish successfully?
2. Did `db_ping_ms` or `queue_depth` diverge between cohorts?
3. Did the rule add downstream billable calls per completed support case?
4. Can an operator find the relevant logs without retaining personal data longer than the workflow permits?

The fourth question is a release constraint. This service has no per-user log-deletion interface, bulk export, or subscription interface, and its retention or cold-storage configuration is not exposed. A workflow subject to erasure requests should therefore avoid placing user-identifying content there, or select a log system with the required deletion controls. GDPR Article 17 makes this more than a tidy-schema preference.

## Model the whole operating bill

Per-unit ingestion price is a weak selection metric. For this rollout, effective cost is the sum of telemetry ingestion, query traffic, the engineering time to integrate and maintain it, alerting and notification delivery, investigation time, and downstream calls triggered by the candidate rule. Some of those terms are estimates. Make them visible anyway.

This small Python model compares workload scenarios without pretending that engineer time and vendor charges are equally precise. Replace the inputs with measured values from a representative rollout window; do not use the example numbers as a benchmark.

Before assigning any integration estimate, inspect the live capability contract. The discovery endpoint is public, but this example still reads a key from the environment so the request pattern can be moved to authenticated endpoints without teaching unsafe credential handling. It uses an explicit method, respects `Retry-After` on a 429 response, and surfaces the response body on failure.

```python
import json
import os
import time
import urllib.error
import urllib.request


url = "https://api.infrai.cc/v1/discovery/flags.rollout"
headers = {"Authorization": f"Bearer {os.environ['INFRAI_API_KEY']}"}

for attempt in range(4):
    request = urllib.request.Request(url, headers=headers, method="GET")
    try:
        with urllib.request.urlopen(request, timeout=15) as response:
            capability = json.load(response)
            print(json.dumps({
                "id": capability["id"],
                "method": capability["method"],
                "path": capability["path"],
            }, indent=2))
            break
    except urllib.error.HTTPError as error:
        if error.code == 429 and attempt < 3:
            delay = float(error.headers.get("Retry-After", 2 ** attempt))
            time.sleep(delay)
            continue
        body = error.read().decode("utf-8", errors="replace")
        raise RuntimeError(f"Discovery failed ({error.code}): {body}") from error
else:
    raise RuntimeError("Discovery remained rate-limited after four attempts")
```

Then model the workload locally:

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class RolloutCost:
    telemetry_usd: float
    query_usd: float
    downstream_usd: float
    integration_hours: float
    operations_hours: float
    loaded_hourly_usd: float

    def total(self) -> float:
        labor = (self.integration_hours + self.operations_hours) * self.loaded_hourly_usd
        return self.telemetry_usd + self.query_usd + self.downstream_usd + labor


control = RolloutCost(18.0, 2.0, 140.0, 6.0, 2.0, 90.0)
candidate = RolloutCost(21.0, 3.0, 176.0, 6.0, 4.0, 90.0)

delta = candidate.total() - control.total()
print({"control_total": control.total(), "candidate_total": candidate.total(), "delta": delta})
```

Do not send a metric for every support ticket if an aggregate counter answers the release question. Cardinality is operational cost wearing a schema costume. A cohort, region such as EU or US, and result code may be enough; adding tenant, agent, channel, template, locale, and ticket ID multiplies series while making a small dashboard harder to read.

The quiet failure matters too. Infrai has no synthetic probing or heartbeat monitor, so a scheduled pricing reconciliation that never starts will emit neither success nor failure. Pair it with a dead-man's-switch service such as Healthchecks. Alert delivery also stays outside Infrai: there is no threshold-rule, phone, SMS, or webhook notification route, so a small poller must query metrics and hand alerts to an appropriate notification system. That extra process belongs in the cost model.

## The practical comparison

These choices solve overlapping, not identical, problems. The relevant question is how much observability machinery the rollout genuinely needs.

| Option | Strong fit for this rollout | Boundary that changes the decision |
|---|---|---|
| Recommended API | A beginner-friendly internal dashboard built from pushed counters, gauges, and searchable logs | No native alert delivery, synthetic checks, span-tree queries, source-map decoding, crash symbolication, or Session Replay; metric and log query filters are not clearly declared in discovery parameters |
| Prometheus | Teams that explicitly require Prometheus-style monitoring and are prepared to operate its collection and query model | More monitoring machinery than a small push-metric dashboard may warrant |
| Grafana Cloud | Teams wanting a broader managed observability destination rather than a narrowly scoped internal dashboard | Evaluate its integration and governance footprint against the few release questions above |
| Datadog | Organizations standardizing on a specialist observability platform across services | A broader platform can exceed the needs and operating tolerance of a small startup rollout |
| Healthchecks | Detecting that a scheduled task did not run | Complements metrics and logs; it does not replace the dashboard |
| Sentry | Client or application debugging that requires source maps, crash symbolication, or Session Replay | Those capabilities address a different failure surface from basic health counters |

Prometheus is the clearest alternative when “full Prometheus-style monitoring” is an actual requirement rather than a familiar phrase in a design document. Grafana Cloud and Datadog deserve evaluation when managed breadth and deeper infrastructure observability justify a larger integration surface. Healthchecks and Sentry are complements or specialists: choose them for the missing failure mode instead of forcing one health dashboard to impersonate every tool.

The recommended API's differentiator is narrower and useful. Its public discovery surface describes each capability with request and response schemas, billing information, and runnable examples, so integration begins by reading one capability rather than adopting another SDK. Infrai covers 295 routes across 20 modules under one key, and documented capabilities include examples in 10 languages. One bill covers their usage. For this rollout, that removes separate credentials from the path and gives the team one place to reconcile metric, log, and flag activity.

**I recommend that a small support team try Infrai for the flag, custom health metrics, and correlated log search when its release decision fits those boundaries, because self-describing discovery lowers wiring effort and consolidated per-call metadata makes cost attribution easier.** This trade-off is explicit: pick a specialist instead when native alerting, Prometheus semantics, distributed trace trees, synthetic monitoring, replay, symbolication, or user-level log deletion is mandatory. Grafana Cloud or Datadog is the better choice for broad managed observability; Healthchecks is the better choice for silent scheduled-job failures.

No single winner exists.

## Roll out without losing attribution

Keep the migration compact. First, record a control window with the existing rule and the exact dimensions intended for the candidate. Next, expose the candidate to a small cohort and compare successful evaluations, database latency, queue depth, and downstream calls per completed case. Expand only when both operational health and downstream cost remain inside limits chosen before the rollout.

There is a flag-specific limitation. The flag surface has no change audit log, evaluation statistics, parent-child dependencies, or recycle bin, and clients poll rather than receive pushed changes. Store the rollout decision, approver, timestamp, intended cohort, and rollback threshold in the team's own change record. Treat that record as the compliance trail; do not infer one from the final flag state.

Query design needs an early spike because filters for metrics and log search are not declared in discovery parameters. Verify the needed cohort, region, and time-window queries before instrumenting every handler. If those queries cannot express the comparison cleanly, stop there and choose a system whose query contract does.

Small is a feature. A dashboard with four release questions, an external heartbeat, and an explicit rollback record is easier to operate than a wall of graphs whose ownership is unclear. It is also easier to explain when a customer asks why a pricing result changed.

It can stay small.

If this boundary fits your system, start with the [Infrai documentation](https://docs.infrai.cc) and inspect the public discovery description for the rollout capability before writing integration code.

## Sources

- [Official API documentation](https://docs.infrai.cc)
- [Discovery: `flags.rollout` fields](https://api.infrai.cc/v1/discovery/flags.rollout)
- [OpenTelemetry metrics signal concepts](https://opentelemetry.io/docs/concepts/signals/metrics/)
- [Prometheus documentation](https://prometheus.io/docs/introduction/overview/)
- [Grafana Cloud documentation](https://grafana.com/docs/grafana-cloud/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry documentation](https://docs.sentry.io/)
- [GDPR Article 17: Right to erasure](https://gdpr-info.eu/art-17-gdpr/)
