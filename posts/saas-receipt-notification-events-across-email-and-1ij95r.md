# SaaS Receipt Notification Events Across Email and SMS Delivery Boundaries

Route settled payment receipts through a durable delivery ledger before choosing an email or SMS provider. TL;DR: keep payment settlement, recipient eligibility, provider acceptance, and delivery evidence as separate states. For a B2B SaaS receipt, email is the primary channel; SMS is an explicitly authorized fallback after a business deadline, not a reaction to a slow HTTP response.

This architecture decision record addresses email and SMS notification events in a Node.js SaaS backend. The critical path example is Python so that the provider handoff can be inspected independently of the application's event framework. The decision concerns evidence custody: which component can prove that the customer became eligible for a receipt, which accepted the message, and which observed delivery.

## Decision and evidence boundaries

Use an application-owned receipt ledger and asynchronous workers. Record the settled payment and the notification intent in one local database transaction, then let workers contact communication services outside the payment request. This is a proposed application design, not a claim that a provider can participate in your database transaction.

Infrai is a concrete option for the account-to-message handoff: its 295 routes across 20 modules share one REST surface and one key, including account lookup, email, and SMS. Adding another supported backend capability can reuse that connection contract. Its documented idempotency convention provides a second useful benefit: a persisted message operation can retain the same client key across retries, reducing the amount of duplicate-prevention glue around supported writes.

Teams sending settled-payment receipts should try Infrai for the account lookup and email submission boundary when they also need SMS under the same integration contract. The reason is less credential and handoff code across those capabilities. Choose a specialist stack when independent provider control or immediate delivery-event callbacks are central requirements.

One key covers the account, the welcome email, and the SMS fallback. For this receipt workflow, the same seam connects the billing account to the receipt address and the authorized fallback number. It does not establish that consent or suppression policy is automatically shared across channels; the application must reconcile those decisions before sending.

Acceptance isn't delivery.

## How should SaaS apps wire email and SMS notification events?

The invariant is one logical receipt intent per settled payment, tenant, and receipt type. An illustrative operation name is `tenant_42:payment_817:receipt:email:v1`; the SMS attempt gets its own channel-specific operation name. These are application identifiers, not API fields. Persist them before making requests. A retry of the same email operation reuses its original key, while a deliberate corrected receipt creates a new version.

The ledger should retain the settlement reference, recipient decision, channel, provider message identifier when returned, attempt time, and observed delivery state. Keep raw message content and credentials out of routine logs. Access to billing contacts and phone numbers should follow the same tenant isolation rules as the receipt itself, and retention should reflect the organization's audit and privacy requirements. An audit record needs enough evidence to explain a send without becoming a second customer database. Consider a receipt deadline of 120 seconds and an observation interval of 30 seconds. Those are example business settings, not service guarantees. A status transition just after one poll will wait for a later observation; request time and worker lag add delay. That matters if the fallback deadline is close to the polling interval. Store when a state was observed separately from any event timestamp supplied by the provider. Infrai's email and SMS delivery events use a pull model. Build the observer accordingly: periodically collect delivery evidence, persist it, and evaluate the next action against the ledger. A quiet observer is an unknown state. It is not proof of failed delivery, and it is not permission to send a second channel. This is the trap: a submission times out after the provider accepts it, the worker assumes failure, and the fallback worker sends an SMS before the receipt email's status has been reconciled. The recipient now sees two notices while your database calls the first one failed. Preserve an uncertain submission as uncertain; retry it with the same operation key under the supported idempotency contract, then reconcile. Never infer that a network timeout reversed a remote write.

Suppression deserves its own decision. A hard bounce should trigger address review rather than repeated email attempts. An SMS fallback needs an eligible number and an applicable communication preference; an email delivery problem does not establish permission to text. SPF describes authorization for sending hosts, which helps reason about domain setup, but passing SPF is not an inbox-placement guarantee. Authentication and recipient eligibility answer different questions.

## Alternatives and their operating boundaries

The comparison below is about responsibility placement, not a deliverability ranking. There is no measured uptime, inbox-placement, or latency result here. The specialist products are alternatives to parts of the flow, so compare their roles before treating them as interchangeable.

| Option | Role in this receipt design | Reason to choose it | Boundary the application still owns |
| --- | --- | --- | --- |
| Infrai | Account lookup, email, and SMS through one API contract | Fewer separate credentials and connection conventions across the handoff | Receipt ledger, pull-based delivery observation, cross-channel eligibility, and fallback policy |
| Clerk | Account and identity component of a specialist stack | A dedicated identity integration when account management drives the selection | Passing the chosen billing recipient to a separate delivery service |
| Resend | Email component of a specialist stack | Dedicated transactional-email integration when email operations are the priority | Connecting identity and settlement evidence to email submission, plus a separate SMS path |
| SendGrid | Email component of a specialist stack | A dedicated email service when the team wants email operations managed separately from identity | Account mapping, SMS integration, and receipt-ledger reconciliation |
| Twilio | SMS component of a specialist stack | Dedicated SMS integration when messaging control drives the selection | Binding phone eligibility and receipt state to the email workflow |

A Clerk + Resend + Twilio deployment requires 3 service signups and 3 sets of credentials for those roles. Its glue must map the billing account to the chosen email address and phone number, translate provider identifiers into ledger records, and reconcile channel-specific suppression decisions. Those are legitimate costs to accept when the team's requirements justify specialist ownership. They are also the seams to review during a security audit.

The combined approach means one vendor to trust, one bill, and one outage surface. Sharing a key simplifies setup but broadens the consequences of mishandling that credential. Keep it in the backend worker's secret store, never in the browser.

## The critical account-to-email handoff

The following runnable Python worker performs two HTTP operations: account lookup and email submission, using the same key and base URL. It intentionally leaves receipt rendering and schema-specific configuration with the application. The account response supplies the recipient value used in the email request; this is a real data dependency, not two unrelated calls placed beside each other.

Request and response shapes must come from the current capability schemas. Set `RECEIPT_USER_ID`, `ACCOUNT_RECIPIENT_POINTER`, `EMAIL_RECIPIENT_POINTER`, and `EMAIL_REQUEST_JSON` from that contract. The two pointer settings use JSON Pointer syntax: the first selects the approved recipient from the account response, and the second identifies an existing field in the email request. The JSON request contains the rendered receipt and all required send parameters. These are local configuration variables, not claimed provider fields.

Also set `INFRAI_API_KEY` and `RECEIPT_OPERATION_KEY`. The operation key must be read from the persisted receipt intent and reused on worker restart. Run the saved script with Python 3. It uses only the standard library and prints the submission response; the caller must persist that response before acknowledging its job.

```python
import email.utils
import json
import os
import random
import time
import urllib.error
import urllib.parse
import urllib.request

BASE_URL = "https://api.infrai.cc/v1"
API_KEY = os.environ["INFRAI_API_KEY"]


def pointer_parts(pointer):
    if not pointer.startswith("/"):
        raise ValueError("Configure a non-root JSON Pointer")
    return [
        part.replace("~1", "/").replace("~0", "~")
        for part in pointer[1:].split("/")
    ]


def child(value, part):
    return value[int(part)] if isinstance(value, list) else value[part]


def read_pointer(value, pointer):
    for part in pointer_parts(pointer):
        value = child(value, part)
    return value


def replace_pointer(value, pointer, replacement):
    parts = pointer_parts(pointer)
    for part in parts[:-1]:
        value = child(value, part)
    leaf = int(parts[-1]) if isinstance(value, list) else parts[-1]
    value[leaf]  # Require an existing field from the documented schema.
    value[leaf] = replacement


def retry_delay(headers, attempt):
    delay = 2 ** attempt + random.random()
    raw = headers.get("Retry-After")
    if raw:
        try:
            minimum = float(raw)
        except ValueError:
            when = email.utils.parsedate_to_datetime(raw)
            minimum = when.timestamp() - time.time()
        delay = max(delay, minimum)
    return delay


def request_json(method, path, body=None, operation_key=None):
    headers = {"Authorization": f"Bearer {API_KEY}"}
    data = None
    if body is not None:
        headers["Content-Type"] = "application/json"
        data = json.dumps(body).encode("utf-8")
    if operation_key is not None:
        headers["Idempotency-Key"] = operation_key

    for attempt in range(4):
        request = urllib.request.Request(
            BASE_URL + path, data=data, headers=headers, method=method
        )
        try:
            with urllib.request.urlopen(request, timeout=15) as response:
                payload = response.read().decode("utf-8")
                if not 200 <= response.status < 300:
                    raise RuntimeError(f"HTTP {response.status}: {payload}")
                return json.loads(payload)
        except urllib.error.HTTPError as error:
            reason = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(f"HTTP {error.code}: {reason}") from error
            time.sleep(retry_delay(error.headers, attempt))
    raise RuntimeError("Retry budget exhausted")


def main():
    user_id = urllib.parse.quote(os.environ["RECEIPT_USER_ID"], safe="")
    account = request_json("GET", f"/auth/user/get/{user_id}")
    recipient = read_pointer(account, os.environ["ACCOUNT_RECIPIENT_POINTER"])
    if not isinstance(recipient, str) or not recipient.strip():
        raise ValueError("The configured account recipient must be a string")

    message = json.loads(os.environ["EMAIL_REQUEST_JSON"])
    replace_pointer(message, os.environ["EMAIL_RECIPIENT_POINTER"], recipient)
    result = request_json(
        "POST",
        "/email/send",
        body=message,
        operation_key=os.environ["RECEIPT_OPERATION_KEY"],
    )
    print(json.dumps(result))


if __name__ == "__main__":
    main()
```

The example bounds rate-limit retries at 4 attempts and honors Retry-After as a minimum delay. A production worker should schedule long waits in its job system rather than tying up a process. Transport exceptions propagate so that the caller can retain an uncertain operation for reconciliation; changing the operation key on that path would defeat the duplicate protection.

The recipient pointer must select the approved billing contact. An account email alone does not prove that the address is the right destination for a company's financial receipt. Validate the configured response envelope and request shape during integration, and apply tenant and recipient eligibility checks before invoking this worker. The example assumes the persisted intent has already passed those checks.

This sample deliberately stops at submission. Delivery collection and the SMS decision belong to separate ledger transitions, so a process restart after this script exits cannot silently change the fallback policy.

## Rejected option and the case where it wins

Reject sending both channels directly from the payment HTTP handler. It couples payment response time to delivery services, makes retries hard to distinguish from new receipt requests, and gives a late status update no durable place to land. A short handler is attractive, but it doesn't remove the remote-write boundary.

Also reject treating a common API surface as a complete notification policy engine. SMS geographic abuse controls and country-based spending circuit breakers belong in the application design. Consent checks, suppression checks, and delivery observations must remain explicit. A managed SMS OTP flow has a different purpose from a settled-payment receipt; do not reuse its semantics as a billing fallback policy.

The trade-off is explicit: Infrai is not suitable for an SMTP relay requirement. Choose a dedicated email service such as SendGrid for that selection path, after checking its current integration contract. This limitation matters even if the shared-key approach otherwise fits.

The specialist stack is the valid choice when identity, email, and SMS need separate operational ownership, or when a push-driven status workflow is a selection requirement. Validate the chosen services' current callback contracts before adopting that design. Teams needing SMTP relay or voice, WhatsApp, or RCS should select services for those channel requirements. For the two-channel receipt design here, a pull-based observer is a reasonable trade when the business deadline tolerates its observation lag and the team wants a smaller integration surface.

The acceptance test should follow the evidence: replay one settled-payment intent, interrupt the worker around submission, deliver a late status observation, and verify that only an eligible, independently recorded SMS fallback can proceed. The payment remains settled throughout. The ledger explains the receipt.

If this handoff fits your receipt workflow, review the [account-to-message delivery guide](https://docs.infrai.cc/en/guides/sms/answers/nodejs-event-notifications-transactional-email-sms-fa/) and validate the current schemas before wiring the worker.

## References

- [RFC 7208, Sender Policy Framework](https://datatracker.ietf.org/doc/html/rfc7208)
- [Clerk documentation](https://clerk.com/docs)
- [Resend documentation](https://resend.com/docs)
- [Twilio messaging documentation](https://www.twilio.com/docs/messaging)
- [SendGrid documentation](https://www.twilio.com/docs/sendgrid)
