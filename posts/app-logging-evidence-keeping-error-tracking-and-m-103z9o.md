# App Logging Evidence: Keeping Error Tracking and Metrics Useful After Media Rollbacks

Choose app logging for event reconstruction, error tracking for exception investigation, and metrics for aggregate outcomes. For a media service searching structured logs from a nightly data pipeline, keep the run identity and event schema stable across releases before adding more dashboards. That's the evidence a rollback must preserve.

Short answer: app logging explains individual events; error tracking helps investigate recurring exceptions; metrics summarize counts, rates, and durations. A beginner SaaS application needs these capabilities when those questions arise. Start with searchable structured events and a completion count. Add exception grouping when repeated failures become hard to investigate individually. For a Node.js service, the same division applies; the Python example below isolates the evidence contract from the application runtime.

The decision recorded here concerns evidence continuity: can an operator still explain an unfinished indexing run after reverting the worker code? This matters more than how many signals appear on a dashboard. A successful rollback of application code does not, by itself, prove that the nightly job finished or that its output is ready for readers.

## How should app logging, error tracking, and metrics survive a worker rollback?

Preserve identity first.

For this design, the scheduler assigns one run identifier, and each execution attempt carries its own attempt number and executing release. Reusing the run identifier during a retry preserves the relationship to the scheduled work. Changing the attempt number prevents the retry from looking like a second scheduled run. Store both fields explicitly; searching a sentence such as “indexing failed again” leaves too much interpretation to whoever is on call.

The proposed event envelope contains schema_version, run_id, attempt, release, stage, event, and outcome. These are application fields, not a claim that every logging specification requires those names. The OpenTelemetry logs data model provides a useful reference for separating timestamps, severity, event bodies, and attributes. Keep the application contract small enough that both the current worker and its rollback target can emit it. New optional attributes can enrich searches, but a recovery query should not depend on an attribute that the older worker never produced.

A second invariant concerns completion. Define what “complete” means for the pipeline: in this example, the terminal event represents completion of the indexing stage, while publication is a separate stage. An indexing success cannot certify publication. This resembles notification delivery: a successful handoff and a message reaching its destination are different events. The distinction belongs in the event names before it belongs in an alert.

There is a boundary here. Searchable telemetry supports investigation; the scheduler and durable processing state must establish which work actually committed. A log write and an index update are separate operations in this example. Neither operation proves that the other succeeded.

## Decision: preserve events, aggregate outcomes, group exceptions

The options below describe ways to divide the work, rather than products to install. The selected design combines signals because each discards different information.

| Option | Useful evidence | Boundary during a rollback | Decision |
| --- | --- | --- | --- |
| Structured app logging | Run, attempt, stage, and individual outcome | A search result cannot establish that every expected event arrived | Keep as the reconstruction path |
| Error tracking | Exception context and repeated failure groups, where grouping is supported | A quiet exception view does not count completed jobs | Use for defect investigation |
| Metrics | Aggregate completion counts and duration distributions | Aggregation loses the individual event history | Use for operational comparison |
| One free-text stream for everything | Human-readable messages during a small investigation | Wording changes can invalidate parsing and searches | Reject as the production evidence contract |

For a simple production setup, emit structured application events through one logging interface, collect them outside the worker, and keep the saved search alongside the release procedure. The appender model documented in the Logback manual illustrates the separation between creating an event and sending it to an output. That separation is useful even when the application uses a different runtime: storage selection should not dictate business event names.

Keep metric dimensions limited to categories such as pipeline, stage, and outcome. Put run identifiers and asset identifiers in searchable event attributes instead. Otherwise each new run introduces another dimension value into the time series. Retain release information in the event contract; if it is also used as a metric dimension, define how old values expire.

The trade-off is deliberate: prefer bounded metrics over per-asset metric labels because detailed logs already carry the search burden. Neither should contain subscriber email addresses, phone numbers, OTP values, access tokens, or raw article bodies merely to make debugging convenient. An internal batch reference is a better starting point, provided access to the underlying record is controlled separately. Retention and search permissions belong in the design review because copying a sensitive field into telemetry creates another place where that field must be governed.

## Critical path: record an attempt without guessing its outcome

This runnable Python example uses synthetic media batch identifiers. It demonstrates only the event boundary around indexing, not a real index implementation or a durable scheduler. The caller retains run identity across attempts and supplies the release that actually executes the work.

```python
import json
import sys
import time


def emit(context, event, outcome, **attributes):
    record = dict(context)
    record.update(attributes)
    record.update(event=event, outcome=outcome, timestamp=time.time())
    sys.stdout.write(json.dumps(record) + "\n")
    sys.stdout.flush()


def index_attempt(context, index_batch):
    started = time.monotonic()
    emit(context, "index_started", "started")
    try:
        count = index_batch()
    except Exception as exc:
        emit(
            context,
            "index_failed",
            "failed",
            error_type=type(exc).__name__,
            duration_ms=round((time.monotonic() - started) * 1000),
        )
        raise
    emit(
        context,
        "index_completed",
        "succeeded",
        indexed_count=count,
        duration_ms=round((time.monotonic() - started) * 1000),
    )
    return count


if __name__ == "__main__":
    context = {
        "schema_version": 1,
        "pipeline": "nightly-media-index",
        "run_id": "illustrative-run-42",
        "attempt": 2,
        "release": "candidate-b",
        "stage": "index",
        "batch_ref": "synthetic-batch-17",
    }
    synthetic_assets = ("asset-a", "asset-b", "asset-c")
    index_attempt(context, lambda: len(synthetic_assets))
```

The example avoids recording the exception message because arbitrary messages may include input data. It also catches ordinary exceptions and re-raises them so the caller can observe the failure. A terminated process may emit neither terminal event. Flushing standard output does not guarantee delivery to searchable storage.

Absence stays ambiguous.

That ambiguity is a practical trap: a search for failures can return zero records when the worker never started, the collector fell behind, or the relevant records have expired. Compare the expected scheduled run with its processing state before interpreting a quiet search. If telemetry is unavailable, record that assessment as unknown rather than automatically retrying an operation whose commit status has not been checked.

## Acceptance: rehearse the saved search against both releases

Before deployment, exercise the current worker and rollback target with synthetic inputs. Search by run_id, then separate attempts and executing releases. Verify that a successful attempt, a raised exception, and an interrupted execution remain distinguishable. The interruption case should leave the operator with incomplete evidence, not a manufactured success. This rehearsal tests the query contract as well as the event producer.

Use explicit expectations. For an illustrative scheduled run with 3 expected assets, an indexing completion with indexed_count equal to 2 deserves investigation even if no exception was raised. Those numbers describe the test input, not a measured production failure. Here's the catch: if the pipeline permits filtering or duplicates, define the reconciliation rule before using a count mismatch as a rollback trigger.

The same discipline applies to metrics: specify the denominator and observation period. Failed attempts divided by all attempts answers a different question from unfinished scheduled runs divided by scheduled runs. A retry can change the first ratio while the original run remains unfinished. For a nightly job, a short period with no scheduled work supplies no evidence of recovery. Compare like stages and eligible workloads, and check that new data has arrived before declaring improvement.

Error tracking can then help explain exceptions associated with the candidate release. Its grouping behavior should be verified in the chosen implementation. It does not replace the run ledger, and the disappearance of a group is insufficient evidence that publication resumed.

## Rejected option and the condition for revisiting it

A single free-text log stream remains useful for local exploration with synthetic data. Reject it here because searching a nightly production run across releases requires stable fields, and a parser tied to message wording makes a code rollback an evidence migration too.

Revisit the extra signal infrastructure if the service has so little activity that manual event inspection reliably answers the operational questions. Keep the structured contract anyway. The acceptance criterion stays concrete: an operator can find the scheduled run, distinguish its attempts, identify the executing release, and verify the intended stage outcome without treating missing telemetry as success.

## References

- https://logback.qos.ch/manual/appenders.html
- https://opentelemetry.io/docs/specs/otel/logs/data-model/
- https://www.rfc-editor.org/rfc/rfc5424
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error
