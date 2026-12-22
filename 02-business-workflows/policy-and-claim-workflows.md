# Policy and Claim Workflows

## Policy lifecycle

1. Product discovery
2. Quote calculation
3. Proposal submission and declarations
4. Underwriting and information requests
5. Premium collection
6. Policy issuance
7. Policy servicing: endorsements and member changes
8. Renewal, lapse or cancellation

Key controls:
- Store product, pricing and underwriting rule versions.
- Activate coverage only according to policy terms and verified payment/issuance conditions.
- Keep proposal, payment and policy issuance states distinct.
- Use idempotency for payment callbacks and issuance commands.

## Claim lifecycle

1. Intimation / pre-authorization
2. Claim registration
3. Policy and insured-member validation
4. Document intake
5. Coverage and benefit evaluation
6. Medical / claims examination
7. Authorized decision
8. Final bill validation
9. Settlement instruction
10. Payment confirmation and reconciliation
11. Closure, appeal or grievance

## Suggested claim states

- SUBMITTED
- REGISTERED
- POLICY_VALIDATION
- DOCUMENTS_PENDING
- ASSESSMENT
- EXAMINER_REVIEW
- MORE_INFORMATION_REQUIRED
- APPROVED
- PARTIALLY_APPROVED
- REJECTED
- SETTLEMENT_PENDING
- PAID
- CLOSED

State transitions must be validated by the claim domain. A message arriving late or twice must not move a claim backwards or create a second payment.

## Events

Example domain events:
- ProposalSubmitted
- UnderwritingCompleted
- PremiumPaymentConfirmed
- PolicyIssued
- ClaimRegistered
- ClaimDocumentsReceived
- CoverageAssessmentCompleted
- ClaimDecisionRecorded
- SettlementRequested
- PaymentConfirmed

Events should carry identifiers and correlation IDs, not unnecessary medical or personal details. Consumers should be idempotent. Failed messages should be retried with limits and routed to dead-letter handling for investigation.

## Traditional vs AI workflow

Traditional processing uses workflow tasks, deterministic rules and examiner review.

AI-assisted processing adds asynchronous document classification, OCR, extraction, policy retrieval and case summarization. AI tasks can fail or require human correction without corrupting the authoritative claim state.
