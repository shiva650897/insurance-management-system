# Non-Functional Requirements

These are initial design targets for discussion, not measured production SLAs. Confirm numeric targets through workload modelling and business risk analysis.

| Area | Requirement |
|---|---|
| Availability | Policy lookup and claim intake should have defined availability objectives and graceful degradation. |
| Performance | Interactive reads should be responsive; long-running document and AI processing must be asynchronous. |
| Scalability | Scale stateless Cloud Run workloads independently from database capacity. |
| Durability | Acknowledged claim submissions and original documents must not be silently lost. |
| Consistency | Policy, claim decision and payment records require transactional consistency within their owning domain. |
| Security | Least-privilege IAM, strong authentication, service identities and secrets management. |
| Privacy | Minimize sensitive data in logs, events, prompts and analytics; enforce retention and deletion policies. |
| Encryption | Encrypt data in transit and at rest; use Cloud KMS where required by key-management policy. |
| Auditability | Record actor, timestamp, correlation ID, rule/model version and decision rationale. |
| Recoverability | Define RPO/RTO, backups, restore drills and regional recovery strategy. |
| Interoperability | Version APIs and validate external provider payloads. |
| Maintainability | Modular domain boundaries, automated tests, infrastructure-as-code and documented runbooks. |
| Observability | Distributed traces, structured logs, metrics, alerts and queue-age dashboards. |
| AI quality | Evaluate extraction accuracy, retrieval relevance, groundedness, bias and drift before release. |
| AI safety | Human review for consequential outcomes; prompt-injection and data-exfiltration controls. |

## Reliability patterns

- Idempotency keys for claim creation, payment requests and provider callbacks.
- Transactional outbox for publishing events after database commits.
- Bounded retries with exponential backoff and jitter.
- Dead-letter topics and replay procedures with operator approval.
- Circuit breakers and timeouts for external providers.
- Reconciliation jobs for payments and asynchronous external status.
- Database backups and tested restoration procedures.

## Privacy and security notes

Health and identity data are sensitive. Apply data minimization, purpose limitation, row/record-level authorization where needed, retention schedules, access logging and appropriate legal/compliance review for the deployment jurisdiction. Do not place medical details or identity documents in Pub/Sub messages unless strictly required and protected.
