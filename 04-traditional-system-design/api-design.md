# API Design

Base path: `/v1`. JSON requests and responses. Authenticate using OAuth 2.0 / OIDC bearer tokens. Enforce object-level authorization on every resource.

## Claims

### Register claim
`POST /v1/claims`

Headers: `Idempotency-Key: <client-generated-unique-key>`

Example request:
```json
{
  "policyId": "pol_123",
  "insuredMemberId": "mem_456",
  "providerId": "hosp_789",
  "claimType": "CASHLESS",
  "serviceDate": "2026-12-20",
  "requestedAmount": 300000,
  "currency": "INR"
}
```

Example response:
```json
{
  "claimId": "clm_001",
  "status": "REGISTERED",
  "version": 1
}
```

### Retrieve claim
`GET /v1/claims/{claimId}`

Returns permitted claim summary, state, timestamps and next required action. Sensitive medical documents are not embedded in the response.

### Request document upload
`POST /v1/claims/{claimId}/documents/upload-session`

Returns a short-lived upload URL and upload metadata. After upload, call the completion endpoint so the server can validate the object.

### Complete document upload
`POST /v1/claims/{claimId}/documents/{documentId}/complete`

Server verifies object existence, checksum and content validation before marking it received.

### Request assessment
`POST /v1/claims/{claimId}/assessment-requests`

Creates an asynchronous assessment task and returns a task identifier. This endpoint does not itself decide or reject a claim.

### Record authorized decision
`POST /v1/claims/{claimId}/decisions`

Requires an authorized examiner identity, expected claim version, decision, reason codes and evidence references. Enforce approval limits and dual control where configured.

### Get claim history
`GET /v1/claims/{claimId}/history`

Returns authorized state transitions and decision audit references.

## Policies

- `GET /v1/policies/{policyId}`
- `POST /v1/proposals`
- `POST /v1/proposals/{proposalId}/submit`
- `POST /v1/policies/{policyId}/endorsements`
- `POST /v1/policies/{policyId}/renewal-requests`

## Error conventions

Use standard HTTP status codes:
- 400 malformed request
- 401 unauthenticated
- 403 authenticated but not authorized
- 404 resource not visible or not found
- 409 idempotency conflict or version conflict
- 422 business validation failure
- 429 rate limit
- 5xx transient server/dependency failure

Return a stable error code, safe message and correlation ID. Do not leak policy or medical data in errors.
