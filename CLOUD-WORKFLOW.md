# Cloud development workflow

## Latest cloud verification

All 18 checkouts and Git access are verified, and the existing environment draft includes all 18 with exact local HEADs. Installation/start instructions and private sharing were preserved. Publication, a fresh-cloud-task test, and GitHub issue updates remain pending. Read [the direct cloud evidence](reports/2026-10-12-cloud-repository-verification.md).

## Initial audit blocker

On October 12, 2026, Settings > Codex Cloud showed **primarytraining**, **Private**, **Unpublished**, with **17 repositories**. Continue setup returned “Couldn’t start editing environment.” The new development-management repository was created afterward and has not been proven added to that draft. Account-wide Codex and ChatGPT custom instructions now contain the cloud-default preference and registry reference. The actual execution selector and existing scheduler routing were not migrated.

## Complete the existing setup

1. Open Settings > Codex Cloud > Environments and continue the existing primarytraining setup (or resume its existing setup chat).
2. Add development-management alongside the original repositories. Retain separate canonical checkouts at /workspace/<repository-name>.
3. Preserve the existing tested install/start instructions. Check current branch SHAs against GitHub.
4. Configure only the development credentials needed for the current project through environment settings. QXSecure requires its development PostgreSQL connection and Clerk keys; do not paste secret values into chats or this repository.
5. Revalidate setup, save changes and Publish. Confirm Environment published appears.
6. Start a new task using Work in > Cloud and the published environment. Verify repository identity/branch SHA and prescribed checks. Confirm a cloud task continues while the Mac is offline/asleep.

## Future tasks

Choose Work in > Cloud and the published environment explicitly unless the product supplies a separately verified default. Begin with this repository's AGENTS.md plus the target project's instructions. New tasks have isolated workspaces; repository refresh/saved state are not substitutes for committing and pushing code. Existing chats and scheduled tasks require separate execution migration.

Use this preference in account/project instructions where the product supports it:

> Use my published shared Codex cloud environment for project work by default. Keep repositories in /workspace/<repository-name>. Use my personal machine only when I explicitly request and select local execution. If cloud access is unavailable, report the blocker instead of silently using local execution. Treat GitHub as the durable source of truth and read development-management/AGENTS.md plus project-specific instructions at the start of work.

## Tool handoffs

Replit/Claude Code/Cursor should import the canonical GitHub repository, work on a named branch, push commits and record validation. Pull the selected branch before switching platforms. An empty GitHub repository linked to Replit is not a backup of the Replit workspace. Export Career-Compass and CarrierCompass before deciding whether they duplicate JobScout/SignalHire.

## External services

Cloud development is not production hosting. Map each service to its owning project and development/production environment. QXSecure needs Postgres/Clerk and optional providers; SignalHire's live ingestion remains unimplemented. Personal Hub's Railway/Supabase/Datadog topology is planned, not provisioned by this audit.

[Official Cloud environments guide](https://learn.chatgpt.com/docs/environments/cloud-environments)
