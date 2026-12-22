# Actors and Responsibilities

| Actor | Goals | Main interactions |
|---|---|---|
| Prospective customer | Understand plans and obtain a quote | Browse products, submit proposal |
| Policyholder | Buy and service coverage | Pay premium, download policy, renew |
| Insured member | Use health coverage | Provide identity and treatment details |
| Insurance agent / broker | Assist with product selection and proposal | Submit proposal, track issuance |
| Underwriter | Assess proposal risk under approved guidelines | Review disclosures, request information, record outcome |
| Insurer operations | Maintain policy and customer records | Issue policy, process endorsements |
| Network hospital | Obtain cashless authorization and settlement | Verify member, submit pre-authorization and bills |
| TPA / claims administrator | Perform contracted claim operations | Register, coordinate and process claim evidence |
| Claims examiner | Assess claim evidence against policy terms | Review documents, record recommendation and decision |
| Medical reviewer | Provide clinical opinion where required | Review medical records and advise examiner |
| Fraud investigator | Investigate suspicious indicators | Review alerts and gather evidence |
| Payment provider / bank | Move funds | Process payment and return status |
| Customer support | Resolve queries and grievances | Track cases, communicate status |
| Auditor / compliance officer | Verify controls and decision traceability | Review access, rules, decisions and audit records |
| System administrator | Operate platform securely | Manage access, configuration and monitoring |

## Responsibility boundaries

- Underwriting is a policy-issuance risk process; claims adjudication is a post-event coverage and benefit assessment.
- Hospital or TPA submissions are evidence, not final insurer decisions.
- A fraud score is an investigation signal, not proof of fraud.
- AI services may extract, summarize, retrieve and flag. Authorized personnel and deterministic policy controls govern consequential outcomes.
- Payment execution must be separated from claim recommendation and must use controlled authorization and reconciliation.

## Example access boundaries

- Customers can access only their own permitted policy and claim information.
- Hospitals can access claims and authorizations associated with their provider identity.
- Claims examiners can access assigned cases and relevant policy evidence.
- Fraud investigators can access referred cases under restricted permissions.
- Administrators manage platform configuration but should not silently alter claim decisions.
