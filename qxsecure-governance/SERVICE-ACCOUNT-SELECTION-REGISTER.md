# QXSecure — Accounts, subscriptions, and initial baseline (v0.1)
**2026-11-12 — DRAFT, not approved, not provisioned.**
Documentation steward: founder. Lifecycle: market/customer discovery.

## Where the complete version resides
The complete 40-service comparison, 14-item configuration checklist, source URLs, and an Excel workbook are stored in the QXSecure Apps Library package `QXSecure_Service_Selection_and_Baseline_2026-11-12_v0.1.zip`. Do not mistake this short GitHub index for the whole technical due-diligence report. Migrate approved and classified Markdown/CSV to company-owned product docs repo after ownership review.

## Current candidate decisions
| Stage | Proposed platforms | Decision/status |
|---|---|---|
| Now | Company GitHub org, company Workspace Drive, Notion HQ, Gmail, one of Google Forms/Tally, dedicated human business vault | Owner/account verification pending |
| Useful soon | Figma Free, Canva Free | Optional for non-sensitive discovery work |
| Existing cloud | Cloudflare DNS/security, AWS if already established | Inventory first; no usage-cost service activation |
| After development approval | GitHub Actions, Dependabot, Gitleaks, Trivy, Semgrep; GitHub OIDC | Not authorized |
| After workload validation | Workers/D1/R2/Queues, Lambda/S3/Athena/SQS, Secrets Manager, PostHog | Architecture candidates only |
| Lab only when justified | Snyk Free, Wazuh, Splunk Free, Qualys CE | License/maintenance and scope review |
| Defer | Datadog, DataCamp company subscription, Azure, full SIEM, live Stripe, n8n service | No present requirement |

## Baseline settings for each new company account
1. Use verified company-controlled QXSecure account, recovery admin and MFA/security key. Separate founder administrator from routine user identity.
2. Record immutable account/resource ID (not a password), billing plan and trial expiry, owner, service purpose, classification C0–C4 ceiling and contract/license terms.
3. Default repositories and files to private; use least privilege, time-limited service credentials and reviewed PRs. No raw credentials in GitHub, Notion, Workspace documents or model prompts.
4. Establish budgets/billing alerts, data retention/export, region/privacy review and offboarding instructions.
5. Verify access and effective controls through readback before marking **Configured** or **In Use**.

## Exceptions / unresolved constraints
- Google Drive connector authenticates as personal Gmail; QXSecure Gmail identity exists, but business Drive is **unverified**.
- GitHub user `mehdighz1982` presently owns the repositories; a company GitHub organization was not found.
- Notion HQ is in private personal workspace staging, not a verified company tenant.
- Cloud Codex checkout and cloud subscription entitlements not verified.
- Actual existing service subscriptions/credits not audited; published free tiers are not entitlement claims.
- Do not activate AWS six-month promotional credits early solely for discovery.
- Product investments, architecture, code/deployment and payment processing remain unapproved.

## Approval workflow
`PROPOSED -> OWNER REVIEW -> APPROVED -> ACCOUNT VERIFIED -> CONFIGURED -> CONTROL TESTED -> IN USE -> RETIRED`.
Future registered service IDs run `SVC-001`…`SVC-040`; setup tasks `GOV-01`, `DISC-01`, `ENG-01` etc. Maintain dated source citations; verify current vendor pricing on purchase day.

## Source references
- [GitHub pricing](https://github.com/pricing)
- [Notion pricing](https://www.notion.com/pricing)
- [AWS Free Tier](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier.html)
- [Cloudflare Workers limits](https://developers.cloudflare.com/workers/platform/limits/)
- [Cloudflare Secrets Store beta](https://developers.cloudflare.com/secrets-store/)
- [Infisical pricing](https://infisical.com/pricing)
- [PostHog pricing](https://posthog.com/pricing)
- [Tally pricing](https://tally.so/pricing)
- [Figma Starter](https://help.figma.com/hc/en-us/articles/13838684089751-Starter-plan-overview)
- [Canva pricing](https://www.canva.com/pricing/)
