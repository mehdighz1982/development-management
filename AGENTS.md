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

## Change preservation

Before consolidating, renaming, deleting or replacing a repository, compare code/features/data and preserve all relevant commits, branches and uncommitted files. Recovery bundles are archival evidence, not active product checkouts. Never commit credential values, .env files, provider tokens, cache/plugin directories or personal tool configuration. Secret names and ownership may be documented.

## Keeping this registry current

Update project purpose, stage, canonical URL, upstream, branch state, working agent/platform, service ownership, cloud setup, unresolved blockers and last verification date after material changes. Mark facts as directly observed, prior-chat evidence, inferred or unknown. Creating this file alone does not make unrelated chats read it automatically.
