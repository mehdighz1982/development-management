# Secrets management architecture & selection
**DRAFT recommendation** | Review date: 2026-11-12

## Decision
Keep NordPass as a **personal vault and temporary human emergency recovery** only. For company use, separate human business credentials from machine/workload secrets; use company-owned organization/vault or approved business password manager and independent recovery. For machine secrets, prioritize *provider-native runtime bindings + short-lived workload identities*.

### Recommended phased approach
- Phase 0: retain existing values in NordPass **without exporting them to AI or documents**. Create a no-values secret inventory: ID, purpose, system owner, environment, rotation contact, reference path; mark unknowns.
- Phase 1: AWS-heavy products: AWS Secrets Manager for production application secrets (official illustrative US rate around $0.40/secret/month plus API costs), AWS IAM roles, and GitHub OIDC. For low-complexity nonrotating configuration evaluate Systems Manager Parameter Store SecureString under appropriate IAM/KMS controls.
- Phase 1: Cloudflare Workers: use **Worker secrets** or Cloudflare Secrets Store where supported (as of 2026-08 Secrets Store is open beta, Workers/AI Gateway compatibility only). Confirm beta, limits and pricing before adoption.
- Phase 2: if broad vendor-neutral human/CLI/container/multi-cloud workflow demands it, evaluate Infisical; free cloud plan advertised 5 identities and unlimited projects as of 2026-11, but role-based access controls, rotation and audit retention are paid. Do not infer free tier meets production governance.
- Later: HashiCorp Vault only where required by a substantial platform team/security use case; do not self-host highly-available Vault solely for a solo founder.

## Boundaries
Human interactive logins -> business-managed password vault with recovery and MFA.
GitHub Actions -> OIDC/cloud IAM short-lived tokens; environment-scoped GitHub secrets only where necessary.
AWS workloads -> execution roles + Secrets Manager or authorized SSM paths.
Cloudflare Workers -> encrypted Worker secret bindings, never committed wrangler configuration values.
Local development -> least-privilege dev-only secrets injected via approved CLI; never production values.
Other AI tools -> scoped OAuth/app connectors; never copy master keys into prompt or user-visible artifacts.

## Example names (NO VALUES)
`qxsecure/dev/siteshield/dns-provider-token`
`qxsecure/prod/siteshield/database-url`
`qxsecure/prod/agentguard/signing-key`
All prod value read permissions default to production identities only. Apply distinct project, environment and tenant boundaries. Avoid storing passwords or API keys in Notion, Gmail, GitHub issues, or Google Drive.

## Selection criteria
Cloud-native compatibility; OIDC/identity support; access controls and audit history; lifecycle/rotation; incident revocation; recovery and billing ownership; environment separation; secret export/portability; pricing for machine identities.

## Verified vendor sources
- AWS https://aws.amazon.com/secrets-manager/pricing/
- AWS/GitHub OIDC https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
- Cloudflare Secrets Store https://developers.cloudflare.com/secrets-store/
- Infisical https://infisical.com/pricing

No secrets were read, copied or provisioned as part of this draft. Actual setup requires cloud accounts, scopes and approval.