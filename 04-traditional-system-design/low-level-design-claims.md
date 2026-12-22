# Low-Level Design: Claims Intake and Processing

## Responsibilities

The Claims module owns claim identifiers, claim state, submitted amounts, document metadata, assessment records, decision records and settlement status. It does not own policy contract wording or the payment provider's ledger.

## Claim registration command

Input:
- idempotency_key
- policy_id
- insured_member_id
- provider_id (optional for reimbursement)
- claim_type (CASHLESS or REIMBURSEMENT)
- admission_or_service_date
- requested_amount
- currency
- submitter identity and channel

Processing:
1. Authenticate caller and authorize access to the policy/member.
2. Validate required fields and supported claim type.
3. Check idempotency key within the caller/tenant scope.
4. Create claim in REGISTERED state and record request hash.
5. Write ClaimRegistered to the outbox in the same database transaction.
6. Return claim_id and current state.

If the same idempotency key is reused with a different request payload, return a conflict instead of silently reusing the earlier claim.

## Claim state transition

A transition command includes claim_id, expected_version, target_state, actor, reason_code and evidence references.

- Load claim and verify expected version.
- Check transition against the state machine.
- Check actor permission for the transition.
- Persist state and increment version with optimistic concurrency.
- Write audit record and outbox event in the same transaction.
- Return the new state/version.

## Document intake

1. Generate a short-lived signed upload URL after authorization.
2. Client uploads to a quarantine bucket/prefix.
3. Verify object metadata, size, checksum and allowed file type.
4. Run malware/content validation where available.
5. Move or mark the object as accepted; preserve the original immutable object.
6. Store document metadata and link it to the claim.
7. Publish ClaimDocumentReceived.

Never trust a filename or client-supplied MIME type as proof of content.

## Assessment

- Resolve policy and member data from the Policy domain using a stable policy reference.
- Resolve applicable policy wording and endorsements for the relevant date.
- Execute versioned deterministic rules for eligibility, benefits, limits and exclusions.
- Persist assessment inputs, rule version, outcome and evidence references.
- Route exceptions or required medical review to an examiner queue.

## Decision and settlement

A claims examiner records a decision with reason codes and evidence. The decision service verifies role, authority limits and required approvals.

Settlement is a separate workflow:
- Create a unique settlement instruction.
- Use a stable idempotency key with the payment provider.
- Store provider reference and response.
- Treat timeout as UNKNOWN until reconciliation resolves it.
- Prevent a second payment while an earlier instruction is unresolved.

## Concurrency and consistency

Use optimistic locking on claim version. Consumers store processed event IDs. Use unique constraints for idempotency keys and payment instruction keys. Avoid holding database transactions open during external API calls.
