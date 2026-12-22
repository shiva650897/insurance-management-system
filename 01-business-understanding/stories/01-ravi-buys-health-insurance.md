# Story 01: Ravi Buys Health Insurance

## Characters

- Ravi: prospective customer and future policyholder
- Agent: helps Ravi understand available plans
- Underwriter: evaluates the proposal where underwriting is required
- Insurance operations: issues the policy
- Payment provider: processes premium payment

## Scenario

Ravi wants health insurance with a selected sum insured for himself. He compares plans, submits a proposal and completes the required identity and health disclosures.

The exact premium, underwriting requirements, waiting periods and exclusions depend on the product configuration and approved insurer rules. This story does not assume universal values.

## Happy path

1. Ravi browses available health insurance products.
2. The system displays benefits, limits, exclusions and key terms.
3. Ravi requests a quote and provides required proposal details.
4. The rating service calculates a quote using a versioned product and pricing configuration.
5. Ravi reviews the proposal and submits required declarations and documents.
6. The underwriting workflow evaluates the proposal.
7. If additional information is needed, the system creates a pending-information task.
8. Once the proposal is approved for issuance, Ravi pays the premium.
9. The payment provider returns a verified payment result.
10. The policy administration module issues a policy with a unique policy number and effective dates.
11. The system stores the policy schedule and wording in document storage and sends Ravi confirmation.

## Alternate paths

- Payment fails: policy remains unpaid / pending; no active coverage is implied.
- Underwriting requests more information: proposal remains pending until reviewed.
- Proposal is declined: record the authorized outcome and communicate it appropriately.
- Payment callback is duplicated: idempotency prevents duplicate premium posting or policy issuance.
- Payment succeeds but callback is delayed: reconciliation checks provider status before retrying or issuing.

## Traditional system responsibilities

- Product catalogue and quote APIs
- Proposal and underwriting workflow
- Deterministic rating and underwriting rules
- Payment integration with idempotency
- Policy issuance transaction
- Policy document generation and notification
- Audit events for each state transition

## AI-enabled assistance

- OCR and document extraction can prefill proposal fields.
- An assistant can explain product wording by retrieving approved documents.
- Models may flag incomplete or inconsistent declarations for human review.
- AI must not invent coverage or override approved underwriting rules.

## Acceptance criteria

- Every issued policy links to the accepted proposal and successful premium transaction.
- Product, pricing and rule versions used for issuance are recorded.
- Policy effective dates and status are explicit.
- Duplicate payment notifications do not create duplicate policies.
- Customer-facing explanations are grounded in approved product wording.
