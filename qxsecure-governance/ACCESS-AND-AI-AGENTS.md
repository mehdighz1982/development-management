# Access control & AI agent operations
**DRAFT** | Owner: Founder

## Identities, groups and boundaries
Separate founder corporate identity from personal accounts; privileged administrator from routine work where feasible. Suggested groups: QXS-Owners, QXS-Finance, QXS-Legal, QXS-Engineering, QXS-Product, QXS-Marketing, QXS-External-Contractor. These groups are **proposed, not provisioned**.

For every permission grant: identify owner, subject, resource, business purpose, level (read/write/admin), classification ceiling, expiry, approver and review due date. Do not inherit C3 into a broad C1 workspace.

## AI policy
- Human-approved, individually scoped connectors: ChatGPT, Claude, Gemini, Codex, Cursor, Replit, TypingMind.
- Default C0/C1 read-only, C2 explicit task-bound access, C3/C4 prohibited without separately evaluated treatment.
- Product engineering contributions through named Git branches and reviewed PRs; do not let general agents edit canonical main by default.
- Avoid passing tokens or sensitive values into prompts, logs, Notion search, telemetry, code generation or reports.
- Do not rely on Notion filter/view to enforce confidentiality.
- Supply immutable/source URLs in work handoffs. Each agent logs agent/platform, task, branch, commit/PR, changed files and validation; no fabricated attribution.
- Validate the provider's data-retention/training controls, access scopes, region and DPA where contractually required before connecting restricted sources.

## Engineering baseline
- GitHub repository ownership/visibility review; protected branches and PR checks where supported.
- Least-privilege `GITHUB_TOKEN`, OIDC with trust-policy conditions for cloud deploys, separate dev/test/prod roles.
- Security tests for dependency, secret scanning, IaC, SAST, container and artifact provenance according to product.
- No unattended production deployment or production-data access without an authorized policy.
- Former/current employer materials, employer code, and proprietary third-party data are not QXSecure assets absent clear written rights.

## Quarterly controls
Verify collaborators/service accounts, repo permissions, external shares, Notion guests, expired tokens, workload identity trust conditions, backup restores, AI app connections, and incidents. Record evidence and exceptions.

## Incident trigger
Lost device, suspected key exposure or wrongful external sharing: revoke/restrict first, preserve logs, rotate or redeploy affected secrets, assess scope/customer notification duties, then document closure.