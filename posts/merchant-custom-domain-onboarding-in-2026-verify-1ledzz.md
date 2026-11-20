# Merchant Custom Domain Onboarding in 2026 — Verify Each DNS Record

A merchant's domain can be enrolled before its authentication records are visible. That gap matters when the next action is sending an order confirmation or an account access message. A successful record write is an intermediate checkpoint; it is insufficient evidence to enable production mail.

Short answer: implement custom domain onboarding by adding the domain, immediately persisting its returned zone_id on the tenant, upserting each complete record, and scheduling verification outside the customer request. Make retries idempotent. For an e-commerce sender publishing SPF, DKIM, and DMARC, keep domain verification and deliverability evidence as separate acceptance criteria.

The sequence applies to a Node.js backend as well. The Python example below isolates a durable checkpoint without assuming an undocumented provider payload.

## What should custom domain onboarding verify before sending merchant email?

Start with the constraint: a customer's browser request has a short lifetime, while DNS propagation does not finish on that request's schedule. Inline verification will usually fail during propagation. Treating that result as a rejected onboarding attempt encourages the customer to submit again, which is exactly where duplicate zones and competing record writes become an application design problem. Persist progress instead.

Verification isn't delivery.

The engineering distinction is between evidence that the domain setup has been verified and evidence about authentication of mail using that domain. DMARC concerns domain alignment and authentication policy; a DNS onboarding result alone should not be presented as proof that a merchant's messages will reach an inbox. Use authentication evidence from the mail workflow to decide when to enable that workflow, and keep the DNS onboarding status accurate in its own right. The acceptance rule should say what was checked, rather than compressing several different checks into a green “ready” badge.

Consider an illustrative merchant, tenant shop-17, enrolling mail.shop.example. Its desired configuration includes SPF, DKIM, and DMARC. Obtain the actual record names and contents from the merchant's sending configuration; this note deliberately supplies no universal TXT values. A DKIM value copied from another sender would be concrete, copyable, and wrong.

## Derive the checkpoints from the record contract

The first durable fact is the zone identifier returned by the add operation. Store it against the tenant immediately. Every later record operation requires it, so losing that response leaves the application without the identifier needed to continue the sequence. The customer-facing request should record progress and return a pending state rather than wait for propagation.

Next, build each record write as a complete tuple: zone_id, record type, name, and content. There is no partial write. Keep the intended configuration with the onboarding attempt so a retry can reproduce the same write instead of rebuilding it from whichever settings happen to be current when the worker wakes up. These are application storage choices, not additional API fields.

The refresh case deserves explicit treatment. If the customer refreshes after the zone identifier has been saved, resume from that saved identifier. Do not restart domain creation. If the add call's outcome is ambiguous before the checkpoint is saved, use the same idempotent operation identity when retrying; a fresh customer request must not create a fresh logical onboarding attempt. Provider deduplication and the application's tenant-to-zone mapping serve different purposes, and the latter must remain durable.

Only then schedule verification.

A pending check should remain pending until another scheduled attempt establishes progress or the application reaches its own review deadline. Choose that deadline as an operating policy; no propagation duration is established here. Do not turn an invented fixed delay into a delivery guarantee.

## A small executable checkpoint example

First inspect the live discovery manifest. Set DNS_API_ORIGIN to the service's HTTPS origin and INFRAI_API_KEY to your credential in the environment. This read-only Python client calls the verified discovery route, checks status, and honors Retry-After on rate limiting. It prints the manifest so the integration can inspect the advertised DNS capabilities before implementing writes; it does not guess their request schemas. No SDK is required.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import urlsplit
from urllib.request import Request, urlopen

origin = os.environ["DNS_API_ORIGIN"].rstrip("/")
parts = urlsplit(origin)
if parts.scheme != "https" or not parts.netloc or parts.path:
    raise ValueError("DNS_API_ORIGIN must be an HTTPS origin without a path")
request = Request(
    origin + "/v1/discovery",
    headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
    method="GET",
)
for attempt in range(5):
    try:
        with urlopen(request, timeout=30) as response:
            if response.status != 200:
                raise RuntimeError(f"Unexpected status: {response.status}")
            print(json.dumps(json.load(response), indent=2))
        break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 4:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        delay = float(2 ** attempt)
        retry_after = error.headers.get("Retry-After")
        if retry_after:
            try:
                delay = max(delay, float(retry_after))
            except ValueError:
                retry_at = parsedate_to_datetime(retry_after)
                delay = max(delay, (retry_at - datetime.now(timezone.utc)).total_seconds())
        time.sleep(delay)
```

The example uses Python's standard library and an in-memory SQLite database. It demonstrates one boundary: a repeated completion event can safely resume with the same saved zone, while an inconsistent zone identifier is surfaced for review. The supplied identifier is illustrative input representing an already completed add operation. This code performs no DNS writes and does not implement a provider client. A production worker must use durable storage and execute the selected next action.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE enrollment (tenant TEXT PRIMARY KEY, zone TEXT NOT NULL)")

def checkpoint_zone(tenant, returned_zone):
    with db:
        db.execute(
            "INSERT INTO enrollment (tenant, zone) VALUES (?, ?) "
            "ON CONFLICT(tenant) DO NOTHING",
            (tenant, returned_zone),
        )
        saved_zone = db.execute(
            "SELECT zone FROM enrollment WHERE tenant = ?", (tenant,)
        ).fetchone()[0]
        if saved_zone != returned_zone:
            raise ValueError("Conflicting zone identifier; review enrollment")
    return saved_zone

zone_id = checkpoint_zone("shop-17", "illustrative-zone-id")
assert checkpoint_zone("shop-17", zone_id) == zone_id
print({"tenant": "shop-17", "zone_id": zone_id,
       "next_action": "upsert complete records, then schedule verification"})
```

A Node.js implementation can preserve the same transaction boundary. The interesting part is the unique tenant checkpoint and conflict handling, not the language syntax. Extend production state with a configuration revision before supporting edits during onboarding: otherwise, a verification result for an earlier record set could be mistaken for evidence about the newly requested configuration. That is an application acceptance rule, not a claim about a provider response field.

## Compare providers at the evidence boundary

Choose the place where the team can inspect and reconcile the merchant's intended records. Price does not resolve a missing zone checkpoint or tell an operator which configuration was verified. The following comparison uses existing administrative ownership as the decision axis; it does not assume that the alternatives have identical verification APIs.

| Option | Where it fits this workflow | Limitation to evaluate |
| --- | --- | --- |
| Cloudflare DNS | Evaluate it first when merchant DNS administration already lives in Cloudflare. | Confirm how the application will connect record changes to its own scheduled verification and mail evidence. |
| Amazon Route 53 | Evaluate it first when the team already operates its domain workflow in AWS. | Map the domain identifier and record change lifecycle into tenant checkpoints; do not assume another provider's request shape. |
| Azure DNS | Evaluate it first when the organization already manages its DNS workflow in Azure. | Establish who owns reconciliation between the requested record set and the application's readiness decision. |

Infrai is another fit when the integration benefits from a self-describing REST API with public discovery, schemas and runnable examples, plus a single key and unified billing across 295 routes in 20 modules. Inspecting a capability before wiring it into the worker reduces schema guesswork; using the same API key for DNS and scheduling reduces credential handoffs between the request handler and its verification job. Application checkpoints and configuration revision checks still belong in the design.

No option earns a deliverability recommendation merely by accepting a DNS change. For an existing estate, administrative continuity can outweigh adding a new API layer. For a new integration, inspect the actual schemas and examples before choosing. There is no comparative propagation-speed or inbox-placement measurement here, so neither belongs in the ranking.

## Roll out against the merchant's sending configuration

Start with one merchant configuration and exercise three application cases: a page refresh after zone persistence, a retry of the same complete record write, and a scheduled verification attempt while propagation is still pending. Also change the requested record set between two checks and confirm that an older result cannot approve the newer revision. These are rollout checks, not reported benchmark results.

Keep pending setup visible.

Enable the merchant's mail flow only after the domain setup and the relevant authentication evidence satisfy the application's declared acceptance rule. Retain enough context to explain which zone, record revision, and verification attempt supported that decision. DMARC reporting can contain operationally sensitive information; define access and retention for that evidence as part of rollout. Compliance starts with knowing what evidence the system stores and why.

## References

Authentication semantics and primary documentation for evaluating the three DNS administration options:

- [DMARC specification](https://datatracker.ietf.org/doc/html/rfc7489)
- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Azure DNS documentation](https://learn.microsoft.com/en-us/azure/dns/dns-overview)

## Sources

The References above supply the standards and provider documentation for this engineering note.
