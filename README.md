# Insurance Management System

A story-driven system design project for a health insurance platform, documented in two versions: a traditional architecture and an AI-enabled architecture. Both use Google Cloud Platform (GCP) as the cloud foundation.

## Architecture versions

- [Traditional GCP architecture](diagrams/traditional-gcp-architecture.mmd)
- [AI-enabled GCP architecture](diagrams/ai-gcp-architecture.mmd)
- [Claim lifecycle](diagrams/claim-lifecycle.mmd)
- [Policy lifecycle](diagrams/policy-lifecycle.mmd)
- [Core data model](diagrams/insurance-er-diagram.mmd)

## Scope

The initial scenario covers customer onboarding, underwriting, policy issuance, premium collection, hospital/provider management, cashless and reimbursement claims, document processing, adjudication support, settlement, audit and reporting.

## GCP reference services

Cloud Load Balancing, API Gateway, Cloud Run, Cloud SQL (PostgreSQL), Cloud Storage, Pub/Sub, Eventarc, Workflows, Memorystore, Secret Manager, Cloud KMS, Cloud Logging, Cloud Monitoring, BigQuery, Document AI, Vertex AI, Vertex AI Vector Search and Cloud DLP.

These are reference choices, not a claim that every component must be deployed from day one. Start with a modular monolith on Cloud Run and evolve boundaries as scale and operational needs justify it.

## Design principles

- Transactional policy and claim records remain authoritative in core application services.
- Use idempotency keys and durable event handling for claim intake and payments.
- Keep policy rules deterministic, versioned and auditable.
- AI produces extracted data and decision support; authorized claims staff retain control of consequential decisions.
- Protect health and financial data with least-privilege IAM, encryption, retention controls and audit logging.

## Suggested learning order

1. Business understanding and actors
2. Policy and claim workflows
3. Traditional GCP architecture
4. Data model and API design
5. Event-driven processing and reliability
6. AI document intelligence and RAG
7. Human review, model governance and observability

## Business understanding

- [Business overview](01-business-understanding/business-overview.md)
- [Actors and responsibilities](01-business-understanding/actors-and-responsibilities.md)
- [Story 01: Ravi buys health insurance](01-business-understanding/stories/01-ravi-buys-health-insurance.md)
- [Story 02: Ravi files a hospital cashless claim](01-business-understanding/stories/02-ravi-files-hospital-claim.md)
- [Policy and claim workflows](02-business-workflows/policy-and-claim-workflows.md)

## Requirements

- [Functional requirements](03-requirements/functional-requirements.md)
- [Non-functional requirements](03-requirements/non-functional-requirements.md)

## Traditional GCP system design

- [High-level design](04-traditional-system-design/high-level-design.md)
- [Claims low-level design](04-traditional-system-design/low-level-design-claims.md)
- [API design](04-traditional-system-design/api-design.md)

## Additional GCP diagrams

- [Claims event-driven architecture](diagrams/claims-event-driven-gcp.mmd)
- [Claims sequence](diagrams/claims-sequence.mmd)
- [Document upload API sequence](diagrams/claims-api-sequence.mmd)
