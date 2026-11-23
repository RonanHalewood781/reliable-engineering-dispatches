# Node.js Bot Signup CAPTCHA: Server Verification That Survives Logistics Account Erasure

A logistics signup service needs enough friction to discourage bots without making account deletion depend on the identity provider it is leaving. TL;DR: verify CAPTCHA evidence on the server before creating an account or sending an OTP, keep authorization and session revocation under an explicit application policy, and make deletion win against queued signup work. For a Node.js backend, the simplest defensible design is a small verification boundary followed by a transactional admission decision. CAPTCHA is one defense against automated abuse; it does not establish identity or prove that personal data has been erased.

That distinction matters during migration. Consider a proposed workflow in which a dispatcher requests account deletion while a delayed signup attempt and an SMS job are still pending. A successful challenge must not give either job permission to revive the deleted account. This is a design case, not a reported incident.

Deletion must win.

## How should server CAPTCHA verification gate bot signups?

Only the next bounded admission decision. OWASP describes CAPTCHA as a defense in depth measure and cautions that it can be defeated. Treating a browser's success callback as permission to create a user discards that boundary: the server has received a claim from the same client whose behavior it is trying to constrain. The backend should obtain and evaluate the verifier's response through a server-controlled integration before performing protected side effects.

Keep that integration narrow. Give it the submitted evidence and the context required by the selected verification protocol; return an application decision such as accepted, rejected, or unavailable. Validation must follow that protocol's documented requirements. If it provides an action, origin, or freshness field, enforce the relevant expected values rather than accepting a positive result in isolation. Do not invent a universal token lifetime or assume every verifier has identical replay semantics.

An accepted result is still only evidence about this attempt. It does not authenticate a dispatcher, establish consent, or override a deletion request.

The logistics example also changes where the gate belongs. A proposed onboarding flow might create a dispatcher profile, enqueue an OTP, and later attach access to a shipment workspace. Put admission before profile creation and message enqueueing. Otherwise a bot can consume delivery capacity without ever completing signup. An OTP confirms control of a delivery channel under the chosen flow; it should not be treated as proof that the requester is human.

## Derive admission from the deletion constraint

The application needs a way to reject stale work after an account changes state. One proposed design uses an account lifecycle record with a generation number. A signup job captures generation 17; deletion changes the lifecycle state and advances the generation to 18. Those numbers are illustrative. The requirement is that a worker presenting the old generation cannot create a profile, issue a session, or send the next onboarding message.

Check the state again at the write boundary.

Checking before a network request is insufficient because deletion can commit while CAPTCHA verification is in flight. The verifier call should happen outside the database transaction. Then lock the relevant lifecycle record, compare its state and generation, consume the application admission attempt, and create the account and its outbound-message intent atomically. This keeps a remote service call out of the lock's critical section while ensuring that the final decision reflects current application state. The attempt identifier must come from server-managed state; a client-generated string is not evidence of admission.

The following Python example expresses the contract for that transaction. It is illustrative application code for the Node.js service design, with injected interfaces rather than a runnable provider SDK. The storage layer must implement the locking, uniqueness, and rollback behavior described here.

```python
from dataclasses import dataclass
from enum import Enum


class Verdict(Enum):
    ACCEPTED = "accepted"
    REJECTED = "rejected"
    UNAVAILABLE = "unavailable"


@dataclass(frozen=True)
class SignupAttempt:
    attempt_id: str
    lifecycle_id: str
    generation: int


async def admit_dispatcher(attempt, evidence, verifier, store):
    # Resolve attempt from server-managed state before calling this function.
    verdict = await verifier.verify(evidence)
    if verdict is Verdict.UNAVAILABLE:
        return "retry_later"
    if verdict is not Verdict.ACCEPTED:
        return "challenge_required"

    async with store.transaction() as tx:
        lifecycle = await tx.lock_lifecycle(attempt.lifecycle_id)
        if lifecycle.state != "pending_signup":
            return "attempt_closed"
        if lifecycle.generation != attempt.generation:
            return "attempt_closed"

        # This claim and every following write roll back together on failure.
        claimed = await tx.claim_attempt_once(attempt.attempt_id)
        if not claimed:
            return "attempt_already_consumed"

        account = await tx.create_dispatcher(lifecycle)
        await tx.mark_active(lifecycle.id, account.id)
        await tx.enqueue_otp_intent(account.id, lifecycle.generation)

    return "verification_pending"
```

There are two different replay concerns here. The verification protocol governs reuse of challenge evidence. The application's attempt claim governs duplicate account creation and duplicate enqueueing. Implement both where applicable; one does not substitute for the other. A uniqueness constraint should back the attempt claim so concurrent requests cannot both succeed.

The message worker needs the same lifecycle check before dispatch. Even then, an SMS already accepted by a downstream carrier cannot be recalled by rolling back a database row. Specify that boundary in the deletion workflow and minimize message content accordingly. Shipment addresses, delivery instructions, and customer names do not belong in a signup OTP.

## Session revocation and erasure need separate completion criteria

For the stated job, deletion should first close the account's ability to act: deny new sessions and refreshes, revoke existing application sessions, and prevent stale jobs from restoring access. Erasure then proceeds across the systems that hold personal data. GDPR Article 17 defines the right to erasure and its exceptions; it does not mean every logistics record can always be destroyed immediately. Retention decisions need an identified basis and scope, especially where an operational record contains data about several people.

A logout response is not an erasure receipt.

Session design determines what “revoke every session” requires. RFC 7009 defines OAuth token revocation, while RFC 7662 defines token introspection. Neither makes every independently validating resource server consult a newly changed application state. If an access token remains acceptable until expiry, disabling refresh alone leaves an access window. A proposed design that promises immediate denial must make every protected entry point consult sufficiently current revocation state, or enforce an equivalent application check, including long-lived connections and workers acting for a user. Define what happens when that check is unavailable.

The trade-off is explicit: consulting shared state increases dependency and request overhead, but accepting independently validated tokens limits how quickly a deletion decision can take effect. You can't promise immediate revocation while allowing a protected service to ignore the revocation decision. Choose the access-denial guarantee first. Then select a session mechanism that can satisfy it across both the old and replacement identity systems.

Retaining a permanent email blacklist to prevent resurrection would introduce another personal-data retention decision. Prefer opaque lifecycle identifiers for bounded retry control, and explicitly define their retention. A later, genuinely new signup should follow the documented policy rather than accidentally attaching to a deleted account's shipment permissions.

## Compare designs by the authority they leave behind

After those constraints are explicit, the selection question becomes smaller. Compare candidate designs by their behavior during deletion and migration, including who owns each check. This comparison concerns application patterns; no commercial product is required to express the differences.

| Design choice | Operational benefit | Boundary to resolve |
| --- | --- | --- |
| Browser callback used directly for admission | Very little backend integration | Client claims cannot establish server-side verification |
| Server verification before a transactional admission check | Keeps challenge evidence separate from account lifecycle policy | Requires explicit timeout, duplicate-attempt, and concurrency handling |
| OTP delivery used as the first signup gate | Exercises the intended contact channel early | Message dispatch can occur before automation has been challenged |
| Short-lived access tokens with refresh revocation | Limits dependence on an online session lookup | Existing access may continue until expiry unless another check intervenes |
| Application session checks across both identity systems | Gives the application a common access-denial decision | Requires coverage of every protected entry point and a failure policy |

For the proposed logistics system, prioritize verifiable server decisions, lifecycle ownership, and revocation coverage during migration. Evaluate accessibility and challenge abandonment too. An effective abuse policy that blocks legitimate dispatchers from onboarding is operationally expensive even if its security metrics look tidy.

Delivery deserves its own measurements. Track challenge acceptance, admission rejection, OTP enqueueing, delivery outcomes where available, and completed verification as separate events. A message queued successfully is not evidence that a dispatcher received it. Keep raw challenge tokens and OTP values out of logs, and aggregate operational measurements where individual detail is unnecessary. GDPR's data-minimization principle applies to diagnostic data as well as the account database.

## Roll out with deletion races in the acceptance test

Start by recording which system can create an account, issue a session, refresh access, or enqueue an onboarding message. During migration, there may be more than one of each. Establish a common lifecycle decision before moving signup traffic, and require both identity paths to honor it. Otherwise rollback can reopen an account that the replacement path already closed.

Test a rejected challenge, unavailable verifier, duplicate admission request, and a delayed OTP worker. Then pause verification between its response and the admission transaction, commit deletion, and resume signup. The expected result is no account creation and no new message intent. Separately, exercise every existing session against every protected service after deletion; a passing signup test says nothing about an already issued token.

Deploy in bounded stages with explicit ownership for challenge failures, delivery failures, and erasure completion. Measure access-denial latency separately from erasure completion time, using targets the team has actually chosen. Keep deployment rollback from restoring stale lifecycle state, and document how restored backups receive outstanding erasure decisions before serving traffic.

The migration is ready when challenge verification remains replaceable, deletion closes every access path promised by the policy, and queued work cannot quietly recreate the account. Those are acceptance criteria a backend team can test.

## References

The authentication guidance supports layered defenses and CAPTCHA's limits. The token specifications describe revocation and introspection; the regulation establishes the erasure and minimization requirements. Transaction boundaries, generation checks, and rollout tests above are proposed engineering choices for this logistics workflow.

## Sources

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OAuth 2.0 Token Revocation, RFC 7009: https://www.rfc-editor.org/rfc/rfc7009
- OAuth 2.0 Token Introspection, RFC 7662: https://www.rfc-editor.org/rfc/rfc7662
- General Data Protection Regulation, Articles 5 and 17: https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng
