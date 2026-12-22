# Functional Requirements

## Scope and actors

The first release supports customers, insured members, agents, underwriters, insurer operations, hospitals, TPAs, claims examiners, medical reviewers, fraud investigators, finance users and auditors.

## Customer and policy

- FR-001: A customer can create and maintain a profile.
- FR-002: A customer or authorized agent can retrieve available insurance products and their approved wording.
- FR-003: The system can calculate a quote using a versioned rating configuration.
- FR-004: A proposal captures required declarations, members and supporting documents.
- FR-005: Underwriting can approve, decline or request additional information with an audit record.
- FR-006: Premium payment status is recorded using verified payment-provider responses.
- FR-007: Policy issuance creates a unique policy number, effective dates, selected product and version references.
- FR-008: Authorized operations users can process endorsements, renewals and cancellations.
- FR-009: Customers can view permitted policy documents and servicing history.

## Claims

- FR-010: A hospital, customer or authorized user can register a claim or pre-authorization request.
- FR-011: Claim registration supports idempotency to prevent duplicate cases.
- FR-012: The system validates policy status, insured-member relationship and coverage dates.
- FR-013: The system stores original claim documents and their metadata.
- FR-014: The system tracks missing documents and requests additional information.
- FR-015: The rules module evaluates configured benefits, limits, waiting periods and exclusions against the applicable policy version.
- FR-016: The system routes cases to claims or medical examiners based on configurable workflow criteria.
- FR-017: An authorized examiner can record approval, partial approval or rejection with reasons and evidence references.
- FR-018: Final bills can be assessed before settlement.
- FR-019: Payment instructions are created only after required authorization.
- FR-020: Payment outcomes are reconciled; unknown outcomes are not blindly retried.
- FR-021: Customers and hospitals can track permitted claim status and communications.
- FR-022: The system supports appeals, grievances and reopened cases under controlled workflows.

## AI-assisted capabilities

- FR-023: The platform can classify uploaded documents and extract candidate fields.
- FR-024: Extracted values retain links to source document and page/region where available.
- FR-025: Users can correct extracted values; corrections are recorded.
- FR-026: Policy retrieval returns relevant approved clauses with source/version references.
- FR-027: AI can prepare a claim summary and highlight missing or inconsistent evidence.
- FR-028: Fraud models can create investigation alerts with reason indicators.
- FR-029: AI recommendations and human overrides are recorded with model and prompt versions.
- FR-030: AI cannot directly alter authoritative policy terms, approve/reject claims or trigger payments.

## Administration and audit

- FR-031: Role-based access limits records and actions by actor and case assignment.
- FR-032: Material state transitions and access to sensitive records are auditable.
- FR-033: Rules, product wording and model versions are traceable for each decision.
- FR-034: Operations can monitor queues, failures, retries and reconciliation exceptions.
