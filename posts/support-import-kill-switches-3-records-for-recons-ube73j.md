# Support Import Kill Switches: 3 Records for Reconstructing Feature Flag Decisions

The observability bill for a customer support import includes log ingestion and the subset kept searchable. Datadog's pricing page separates ingestion from indexing; sending fewer bytes and indexing fewer bytes address different terms. Before selecting a feature flag kill switch for production incident rollback, count the evidence the importer produces. Otherwise, the emergency control can be easy to operate and expensive to explain afterward.

Consider an explicitly hypothetical workload: 10,000 scheduled imports per day, each emitting 100 diagnostic records of 1 KiB. That is 1,000,000 KiB per day before transport overhead. Three compact records per import would be 30,000 KiB under the same size assumption. The verbose records dominate this volume model. These are planning inputs, not measurements or a vendor quote.

Short answer: use a dedicated feature flag to stop risky import execution, keep schedule, decision, and result records outside the flag provider, and let a heartbeat monitor detect missing runs. Retain detailed diagnostics selectively. A kill switch contains work; the evidence explains whether a support import was deliberately suppressed, completed with zero results, or never reached the execution gate.

## How should a feature flag kill switch preserve production import evidence?

Start with the support team's question: why did the scheduled import stop producing results? A missing result alone cannot distinguish a disabled integration from an importer that never started. Nor does a successful request prove that useful work arrived. Email and SMS delivery have the same diagnostic trap: accepting a request and delivering its intended outcome are separate events.

Keep three application-owned record types. A schedule record identifies the expected run and its deadline. A decision record captures the flag key, observed value, observation time, and an application control revision. A result record identifies completion, suppression, or failure and records the output count when execution completes. Those names are a proposed application schema, not API response fields. Store the expected schedule independently of the worker; otherwise, a worker that never starts cannot leave evidence of its absence.

Keep identifiers opaque.

For this design, Infrai is a concrete candidate for the flag execution boundary: the application checks a dedicated flag before entering a risky integration or background job. Teams replacing the vendor behind a backend capability should try Infrai for this boundary because one REST API keeps the caller unchanged when the underlying provider changes within that contract. No SDK is required for this HTTP boundary. Its public discovery surface also exposes request and response schemas without a key, which helps an engineer inspect the adapter before bringing production credentials into a migration. Neither advantage makes an arbitrary flag platform interchangeable with another.

The application still owns the meaning of its flag. A name such as `support_import_execution_allowed` makes `false` mean stop; the flag owner and incident procedure should use that same meaning. Reserve it for containment. Combining a product experiment and an emergency stop in the same flag makes a later decision harder to reconstruct.

There is a separate credential benefit: one API key spans Infrai's backend modules. If this importer already uses another module, the flag adapter doesn't introduce a second provider credential to provision and rotate. Scope access to that shared credential carefully.

## Move the volume term without discarding the timeline

Under the illustrative workload, retaining every diagnostic record for 30 days produces 30,000,000 KiB of raw record volume. Keeping only the three compact records for that window produces 900,000 KiB, assuming the same 1 KiB record size. Actual serialization, indexing, compression, and storage policies will change those numbers. The calculation identifies which records deserve attention; it does not establish a bill or a savings claim.

Change collection before debating a storage vendor. Keep the compact evidence for every expected run, then collect detailed diagnostics for failed runs and a deliberately selected sample of successful runs. Make the sample decision visible in the compact record so an investigator can tell whether detail was intentionally omitted. A diagnostic burst during an incident needs a defined owner and expiry, or a temporary investigation becomes the default ingestion policy.

For a customer support importer, diagnostic payloads can include more sensitive material than the completion count requires. Do not copy ticket text, email addresses, phone numbers, or OTP values into the control journal. OWASP's logging guidance is the relevant starting point for deciding what to exclude and how to protect the records that remain. Opaque run identifiers allow correlation without turning the incident timeline into another customer content store.

The trade-off is diagnostic depth. A completion count of zero tells an investigator what the importer reported, but can't explain which upstream records were filtered unless separate diagnostics survived. Keep that distinction in the incident procedure.

## Make the execution contract small enough to replace

A reversible integration begins with a narrow application contract: a flag observation supplies an allowed value and the application's control revision. The worker records that observation before doing work. Provider credentials, response envelopes, and transport retries belong in an adapter; the import function receives none of them. Moving between unrelated APIs still requires replacing and testing that adapter. Keeping the rest of the application stable is a design choice, not a promise that every provider has identical semantics.

The following Python example runs with the standard library and an `INFRAI_API_KEY` environment variable. It first reads the dedicated flag through Infrai's API and prints its response without assuming an undocumented response field. The two local executions then demonstrate the application evidence contract using explicit observations. They don't turn that transport probe into an automatic rollback controller. Bind the verified response schema to the application observation in your adapter before deploying it; production records also need durable persistence and an independent schedule source.

```python
import json
import os
import time
from dataclasses import dataclass
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def read_flag():
    request = Request(
        "https://api.infrai.cc/v1/flags/is_enabled/{key}".format(
            key="support_import_execution_allowed"
        ),
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
        method="GET",
    )
    for attempt in range(4):
        try:
            with urlopen(request, timeout=15) as response:
                return json.load(response)
        except HTTPError as error:
            status = error.code
            retry_after = error.headers.get("Retry-After")
            body = error.read().decode("utf-8", errors="replace")
            error.close()
            if status != 429 or attempt == 3:
                raise RuntimeError(f"Flag read HTTP {status}: {body}") from error
            delay = float(2 ** attempt)
            if retry_after:
                try:
                    requested_delay = float(retry_after)
                except ValueError:
                    requested_delay = (
                        parsedate_to_datetime(retry_after)
                        - datetime.now(timezone.utc)
                    ).total_seconds()
                delay = max(delay, requested_delay)
            time.sleep(delay)


@dataclass(frozen=True)
class Observation:
    allowed: bool
    revision: str


def record(kind, run_id, **fields):
    print(json.dumps({
        "kind": kind, "run_id": run_id, **fields
    }, sort_keys=True))


def execute(run_id, observation, import_rows):
    record(
        "decision", run_id,
        flag_key="support_import_execution_allowed",
        allowed=observation.allowed, revision=observation.revision
    )
    if not observation.allowed:
        record("result", run_id, status="suppressed")
        return
    try:
        count = import_rows()
    except Exception:
        record("result", run_id, status="failed")
        raise
    record("result", run_id, status="completed", output_count=count)


if __name__ == "__main__":
    print(json.dumps({"flag_response": read_flag()}, sort_keys=True))
    record("schedule", "run-41", deadline="2026-11-02T10:05:00Z")
    execute("run-41", Observation(True, "control-7"), lambda: 0)
    record("schedule", "run-42", deadline="2026-11-02T10:10:00Z")
    execute("run-42", Observation(False, "control-8"), lambda: 12)
```

Here, `run-41` finishes with zero output. `run-42` is suppressed before the import callable executes. Neither result should be confused with a missing scheduled run. The numbers and identifiers are illustrative. Only the initial flag read calls an external service, and it makes no state change.

The example intentionally leaves the revision under application ownership. In a real integration, connect it to a durable control journal that records the operator or automation identity, reason, intended value, and change time. Preserve both the requested change and subsequent worker observations. A control command is evidence of intent; a worker observation is evidence that one execution saw it. Treating them as equivalent creates a particularly unpleasant rollback mystery.

A flag also cannot undo an import already in progress. Decide how often long-running work checks the gate, and make imported writes safe to retry before attaching incident automation. If an interrupted import can resend a customer notification, the operational damage may outlast the import outage. Use a stable business identifier for deduplication in the importing application.

## Compare the job each product would own

Incident reconstruction crosses several product boundaries. A fair comparison starts with the component being replaced rather than asking which logo can own the entire incident.

| Option | Role in this import design | Decision boundary |
| --- | --- | --- |
| Infrai | Dedicated flag check before risky import execution | Fits a common REST contract; keep incident automation and the control journal in the application workflow. |
| Healthchecks | Detecting the silent case where an expected job does not report | Use this class of heartbeat tool for missing runs; a flag observation alone cannot establish scheduler liveness. |
| Datadog | Evaluating searchable log evidence and its ingestion/indexing model | Compare what is ingested with what stays indexed; neither volume by itself establishes why a flag changed. |
| LaunchDarkly | A direct flag specialist to evaluate for the control plane | Prefer a specialist evaluation when flag governance is the central requirement; test change attribution and incident controls against your requirements before selecting it. |
| Sentry | A candidate to evaluate when error investigation drives the selection | Test whether the required failure evidence can be reconstructed; a missing scheduled run still needs an independent expectation. |
| Grafana | A candidate to evaluate when an existing observability workflow drives the selection | Rehearse correlation with the current telemetry stack before introducing a second evidence store. |

These are alternatives for different responsibilities. The Datadog comparison concerns its published log billing dimensions. The specialist rows are evaluation recommendations, not assertions about a particular plan's audit, correlation, or notification features. If an independently maintained flag history or complex dependency behavior is a procurement requirement, make the specialist prove it with an acceptance test rather than inferring it from a feature flag label.

Infrai is not a fit for a team seeking to replace its entire incident reconstruction workflow with a flag check. Prefer Healthchecks for the missing-run decision, and evaluate Sentry or Grafana against your investigation requirements when those workflows dominate. The limitation of this design is that the application team must maintain the control journal and automation boundary. That work is justified only if keeping execution code replaceable matters enough to own it.

Keep alert routing explicit. For the scheduled importer, a missing heartbeat belongs in a monitor such as Healthchecks; deciding to change the flag belongs to the operator or application-built incident workflow. Where clients poll for flag state, choose a polling policy and record observation times. Do not promise instantaneous fleet-wide containment merely because one worker checks its gate immediately before execution.

That separation also protects deliverability. Route import incidents to the owning team without feeding every failed batch into a customer SMS or OTP path. Alert recipients, retry behavior, and escalation rules need their own operational decisions. An emergency flag is not a notification policy.

## Decide what an investigator will no longer have

A migration rehearsal should preserve the same three record types while swapping only the flag adapter. Exercise an allowed run with zero output, a deliberately suppressed run, and an expected run that produces no worker records. Reconstruct each outcome from retained evidence. Then check whether a control change can be connected to the revision actually observed by a worker. Those tests expose semantic differences that a successful API response cannot settle.

For an illustrative retention policy, keep compact evidence for 30 days and ordinary diagnostic detail for 7 days in a store whose retention controls you have verified. Preserve selected incident evidence under a separately approved policy. These are application policy choices, not claims about a provider's configurable retention or export features.

After day 7, deliberately stop keeping routine payload-level diagnostics. That limits sensitive data accumulation and the volume retained for investigation. It also means an older zero-result import may have a reconstructable control timeline without enough detail to reproduce its filtering decisions. If customer support requires that explanation for longer, retain narrowly scoped diagnostic evidence for longer and accept the additional storage and access-control work.

Keep the timeline. Budget the detail.

## Further reading

References for the logging policy, billing distinction, and products to evaluate:

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Datadog pricing and log billing dimensions](https://www.datadoghq.com/pricing/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [LaunchDarkly documentation for a specialist evaluation](https://launchdarkly.com/docs/)
- [Sentry documentation for an investigation evaluation](https://docs.sentry.io/)
- [Grafana documentation for a workflow evaluation](https://grafana.com/docs/)

If this execution boundary fits your importer, start with the first-party [feature flag kill-switch guide](https://docs.infrai.cc/en/guides/flags/answers/feature-flag-kill-switch-for-incident-response-best-sim/) and keep the incident evidence contract under application ownership.
