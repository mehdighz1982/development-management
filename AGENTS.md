# Shared development instructions

## User preference and durable state

Use the user's shared published Codex cloud environment by default for coding, builds, tests and project tasks. Keep checkouts under /workspace/<repository-name> within the selected cloud task. Use the personal/local machine only when the user explicitly requests and selects it. If cloud execution is unavailable, report the blocker; do not silently fall back to the Mac. Documentation does not override the product's actual execution selector.

GitHub is the canonical source of truth for code, requirements, decisions, issues and branches. Cloud tasks have isolated saved state; commit and push meaningful work on named branches so another task/agent can find it. Never rely on this Mac, a cloud snapshot or conversation memory as the only copy.

## Session bootstrap

1. Read repositories.json and the latest report for the exact repository.
2. Verify repository identity, selected branch, HEAD SHA, origin, upstream/fork relationship and git status. Preserve existing uncommitted work.
3. Read the target repository's AGENTS.md and scoped instructions, README, CLAUDE.md, replit.md, CODEX_AGENTS.md, WORK_INSTRUCTIONS.md and relevant architecture/status documents when present.
4. Respect project-specific lifecycle restrictions. personal-hub remains Phase 0; qxsecure-ai-access remains architectural scaffolding until implementation is authorized.
5. Use the existing checkout when appropriate; do not create competing tool-owned copies of the product. Agent tools must operate on branches of the canonical repository.
6. Run the project's documented relevant checks. Record failures and missing configuration accurately; do not claim deployment readiness from a successful frontend build.
7. Save material decisions and validation evidence to GitHub before handoff.

## Attribution and responsibility

The user owns product decisions and repository accountability. Codex is the preferred implementation/review agent; other tools may contribute through the same GitHub workflow. This policy is prospective, not proof of historical authorship.

For changes, record human requester, agent/platform (and model if known), task/issue, branch, resulting commit/PR, files/scope changed and validation. Use honest commit trailers such as Assisted-by: Codex or Assisted-by: Replit Agent when actually used. Never invent attribution or rewrite existing authorship to fit a story. Upstream fork history must stay distinct from the user's own contributions.

## Explicit approvals, interactive choices, and verifiable change receipts (proposed)

1. **Decision prompt at the end of review work.** Whenever a QXSecure workstream requires an owner choice or authorization after an audit, research, planning, or completed step, present a concise, specific decision with relevant options and a recommended default. When the current client actually supports interactive choice controls, use them. Otherwise present a clearly formatted, copyable approval phrase that identifies the action and scope. Do not fabricate an interactive control, clickable login, authorization flow, or approved state.
2. **Approval must identify the action.** Distinguish read-only research, draft/proposal creation, controlled writing, permission/account changes, credential access, spending, migration, and production publishing. Approval for one does not imply approval for another. Preserve any previously named scope, time, or data-access limits.
3. **High-risk acts require separate, explicit consent.** Never infer permission to move/rebrand a repo, rewrite history, delete/archive, grant organization access, purchase/activate plans, change DNS, deploy publicly, read secret values, change IAM roles, transfer personal/employer/IP, process restricted data, or perform external communication merely from general project approval. Require owner verification before production-affecting steps.
4. **Interactive requests are not host authentication.** For GitHub, Workspace, AWS, Notion, Cloudflare, and external provider consents, direct the owner to the real provider connection/approval interface when necessary. Never ask the owner to paste passwords, PATs, private keys, session credentials, MFA codes, or OAuth tokens into chat.
5. **Before write:** Verify canonical source identity, classification, authorized company tenant, repository ownership, current default branch/HEAD, working-tree status (if a checkout exists), conflicts, source versions, intended files, rollback, and consequences. Follow AGENTS.md and target-repo instructions.
6. **After write:** Read back the source-system state and issue a **Change Receipt** with: requester; actual agent/platform; requested/approved scope; source/destination; branch, HEAD, commit/PR or document ID/revision; files/records changed; tests/checks/evidence; classification and data-access boundary; exceptions/failures; approval and next gate. For a failed or partially verified change, explicitly mark **NEEDS RECONCILIATION** and do not claim completion.
7. **One authoritative record:** GitHub owns code/versioned technical documents; Notion owns management status/decisions; restricted corporate Drive owns legal, finance, approved originals; production cloud owns customer/run-time data. Mirrored copies must link to canonical versions and must not silently diverge. A downloaded artifact is a copy and not a synchronized master.
8. **Cross-agent consistency is a procedure, not a memory guarantee.** This policy applies to agents that actually read it via the approved bootstrap mechanism. Other ChatGPT/Work/Claude/Codex/Replit conversations may not inherit the rule automatically. Add a short handoff instruction/link to agent-specific bootstrap files only after separately approved repository writes.
9. **No background execution without an actual scheduled or delegated task.** Do not promise autonomous follow-up, monitoring, or guaranteed future persistence unless the automation exists and is authorized.
10. **Review gates:** The final step of each execution report should show (a) completed and verified, (b) pending/exceptions, and (c) a scoped next authorization prompt with specific choices and any non-destructive default. Do not treat an unselected button/form as approval.

### Change Receipt template

```markdown
# QXSecure Change Receipt
- Change ID:
- Date/time and time zone:
- Requester/approver:
- Executing agent/platform:
- Approved scope and limitations:
- Source system, canonical record, branch/base SHA:
- Destination / affected files:
- Change summary and version:
- Verification evidence (readback, test, commit/PR or revision):
- Security/privacy/classification impact:
- Backup/rollback evidence:
- Final state: VERIFIED / PARTIAL / BLOCKED / NEEDS RECONCILIATION
- Next decision required:
```

### Rollout proposal (requires future approval)

- Review and merge this amendment via a dedicated PR; do not edit main directly.
- Add a small link to the approved policy from each QXSecure product AGENTS.md/CLAUDE.md/other agent instruction files only where supported and reviewed.
- Validate interactive choices on each host; default to text prompts where not supported.
- Periodically sample change receipts for completeness. Never interpret the presence of a receipt template as proof of actually enforced controls.

## Change preservation

Before consolidating, renaming, deleting or replacing a repository, compare code/features/data and preserve all relevant commits, branches and uncommitted files. Recovery bundles are archival evidence, not active product checkouts. Never commit credential values, .env files, provider tokens, cache/plugin directories or personal tool configuration. Secret names and ownership may be documented.

## Keeping this registry current

Update project purpose, stage, canonical URL, upstream, branch state, working agent/platform, service ownership, cloud setup, unresolved blockers and last verification date after material changes. Mark facts as directly observed, prior-chat evidence, inferred or unknown. Creating this file alone does not make unrelated chats read it automatically.
