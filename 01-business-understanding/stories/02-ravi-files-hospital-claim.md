# Story 02: Ravi Files a Cashless Hospital Claim

## Characters

- Ravi: insured member
- Network hospital: submits pre-authorization and claim documents
- Claims intake service: registers the case
- Claims examiner: reviews evidence and records an authorized decision
- Medical reviewer: provides clinical review when required
- Payment service: coordinates settlement after authorization

## Scenario

Ravi is admitted to a network hospital and the hospital requests cashless authorization. The hospital submits member details, diagnosis, proposed treatment and supporting records.

The insurer must verify the policy and assess the request against the exact policy wording, endorsements, limits, waiting periods, exclusions and applicable medical review process.

## Happy path

1. Hospital verifies Ravi's identity and policy details.
2. Hospital submits a pre-authorization request with an idempotency key.
3. Claim intake creates a claim reference and acknowledges receipt.
4. The system retrieves the policy and insured-member record.
5. Eligibility service checks policy status and relevant coverage dates.
6. Rules service evaluates applicable benefits, limits, waiting periods and exclusions using the policy version effective for the event.
7. The document service stores original records and links them to the claim.
8. Required medical or claims review is completed.
9. The examiner reviews evidence and records an authorized decision with reasons and supporting references.
10. The hospital receives the authorization or other decision communication.
11. After discharge, the hospital submits final bills and discharge summary.
12. The examiner validates final expenses and eligible amount.
13. Settlement is authorized and payment is initiated.
14. Payment status is reconciled with the payment partner.
15. Claim is closed with a complete audit trail and customer communication.

## Alternate paths

- Policy is inactive or member is not covered: refer to the applicable review process and record evidence.
- Documents are missing: request specific documents and keep the claim in a pending state.
- Treatment or expense is not covered: record the relevant clause and authorized rationale.
- Some expenses are eligible and others are not: calculate and explain the eligible portion under the contract.
- Fraud indicators appear: refer for investigation; an alert alone does not establish fraud.
- Hospital submits the same request twice: idempotency prevents duplicate claim creation.
- Payment provider times out: mark payment outcome as unknown/pending reconciliation; do not blindly issue a second payment.

## Traditional system responsibilities

- Claim registration and state machine
- Policy/member eligibility lookup
- Versioned rules evaluation
- Document storage and metadata
- Examiner work queue
- Authorization and settlement controls
- Payment reconciliation and audit

## AI-enabled assistance

- Document AI classifies and extracts data from bills, reports and forms.
- Validation checks extracted values against claim and policy records.
- RAG retrieves relevant policy clauses with source references.
- AI summarizes the case and highlights missing or inconsistent evidence.
- A fraud model prioritizes cases for investigation.
- The examiner sees extracted fields, source snippets, confidence/quality indicators and model version before deciding.

AI output remains advisory. Do not use an LLM alone to approve or reject a claim, calculate contractual entitlement, or trigger payment.

## Acceptance criteria

- Every claim has a unique reference and traceable state history.
- Original documents remain retrievable and are not overwritten by extracted text.
- Coverage decisions reference the policy and rule versions used.
- Every adverse or partial outcome has an authorized rationale and supporting evidence.
- Duplicate submissions and payment retries are safe.
- AI recommendations, source references and human overrides are auditable.
