# Traditional GCP High-Level Design

## Architecture choice

Start with a modular monolith deployed on Cloud Run. Keep domain modules separated in code and data ownership even while they share an initial deployment. Extract services only when independent scaling, team ownership, reliability isolation or release cadence justify the cost.

## Request path

1. Customer, hospital or staff client reaches the application through Cloud Load Balancing and API Gateway.
2. Identity Platform or enterprise identity authenticates the user; application authorization checks role, tenant/provider and case scope.
3. Cloud Run application validates the request and invokes the owning domain module.
4. Cloud SQL for PostgreSQL stores transactional policy, claim and payment state.
5. Cloud Storage stores original documents; database records store metadata and object references.
6. A transactional outbox publishes domain events to Pub/Sub.
7. Cloud Workflows coordinates long-running processes and calls application endpoints or external integrations.
8. Consumers process events idempotently; failed messages route to dead-letter topics.
9. BigQuery receives curated operational events for reporting, not as the transactional source of truth.

## Domain modules

- Customer and identity profile
- Product catalogue and rating
- Proposal and underwriting
- Policy administration
- Premium and billing
- Provider network
- Claims intake and adjudication
- Document metadata
- Payment orchestration and reconciliation
- Audit and reporting

## GCP service mapping

| Concern | Initial GCP choice |
|---|---|
| Edge | Cloud Load Balancing, API Gateway |
| Application | Cloud Run |
| Identity | Identity Platform / enterprise identity federation |
| Relational transactions | Cloud SQL for PostgreSQL |
| Original documents | Cloud Storage |
| Events | Pub/Sub |
| Long-running orchestration | Workflows |
| Cache | Memorystore only for non-authoritative cached data |
| Secrets and encryption | Secret Manager, Cloud KMS |
| Observability | Cloud Logging, Cloud Monitoring, Trace |
| Analytics | BigQuery |

## Data ownership and transactions

Cloud SQL is the authoritative store for transactional records in the initial design. Use a single database transaction for changes within a module. For a cross-module workflow, use a saga/state machine and compensating actions rather than assuming a distributed transaction.

The outbox record is committed with the business update. A publisher forwards it to Pub/Sub and marks it delivered. Consumers deduplicate by event ID.

## Availability and failure behaviour

- If Pub/Sub is unavailable, committed outbox records remain pending for later publication.
- If a document upload fails, the claim remains in a document-pending state; do not pretend the file was received.
- If a payment call times out, record an unknown outcome and reconcile with the provider before retrying.
- If an external hospital/TPA integration is down, queue or safely reject according to the agreed channel contract.
- Do not use Memorystore as the only copy of policy, claim or payment state.

## Security

Use dedicated service accounts per workload, least-privilege IAM, Secret Manager for credentials, Cloud KMS for key control, private connectivity where appropriate, and redaction of sensitive values from logs.
