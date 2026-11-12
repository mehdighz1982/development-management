# QXSecure information classification & handling
**DRAFT — pending approval** | Owner: Founder

## Classes
| Label | Definition | Examples | Authorized handling |
|---|---|---|---|
| C0 PUBLIC | Approved for external distribution | Website, public docs, published logos | May publish; verify rights/license |
| C1 INTERNAL | Nonpublic low-impact operating information | General procedures, routine project tracker | Private approved SaaS; managed access |
| C2 CONFIDENTIAL | Commercial/IP sensitivity or meaningful harm if disclosed | Unreleased pricing, vendor review, private architecture | Restricted membership, approved AI processing only |
| C3 RESTRICTED | Legal/financial/customer or sensitive security data | Contracts, tax forms, employee data, customer findings | Segregated controlled workspace or approved systems; deny AI by default |
| C4 HIGHLY RESTRICTED | Live secrets, auth material, production customer sensitive data | Signing keys, tokens, production DB secrets | Dedicated secrets/production services; no ordinary docs/AI prompts |

Apply the *highest* applicable class to combined records. Redaction/declassification requires approval and evidence; the class follows copies, exports, email and backup.

## Control matrix
- C0: publish only when approved; externally shared links permitted.
- C1: named team membership, MFA, business accounts, no anonymous edit.
- C2: least privilege, explicit external sharing approval, audit trail, retention rule, approved vendor DPA where relevant.
- C3: named authorized roles, restricted ACLs, encryption, authenticated links only, redacted AI context and no automatic imports.
- C4: workload identity, tightly scoped secret/cloud policies, dedicated key lifecycle, no raw values in repositories, Notion, Docs, tickets, logs or LLM prompts.

## Intake and handling workflow
1. Identify business purpose, owner, applicable legal/contractual restrictions and data subjects.
2. Assign class, document retention basis and authoritative destination.
3. Verify ACL, encryption, export/sharing policy and backups before upload.
4. For C2+ third-party model processing, complete provider review and explicitly approve the data transfer.
5. Record revisions, review dates and archive/disposal event; use legal hold exceptions.
6. Review access at least quarterly for C3/C4 and when collaborators leave.

## Initial assignment examples
Business registration and taxes: C3; customer agreement: C3; customer scan with exploit details: C3 or C4; PRD: C1–C2; published marketing: C0; credential values: C4; credentials *inventory metadata* with no values: C2.

## Retention
This draft intentionally does **not** assign universal numeric retention periods. Legal/accounting counsel, contracts and privacy requirements determine record schedules. Backups retain at least the source's classification and are excluded from casual AI retrieval. Unapproved policy or tool settings are not evidence of effective enforcement.