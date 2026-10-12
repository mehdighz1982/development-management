# Complete the cloud migration

Status checked: October 12, 2026. Keep this environment private (Privacy > Who can use > Only me).

## 1. Make all 18 GitHub repositories available in Codex Cloud — issue #1

Cloud-side update: all 18 checkouts and Git remote refs are verified, and the saved draft includes all 18 exact checkout paths/HEADs. See [verification evidence](reports/2026-10-12-cloud-repository-verification.md). The issue progress comment is posted; issue #1 remains open. Publication, privacy reconfirmation in the UI, and a fresh cloud task are still pending. The original instructions below describe the full process.

1. Open [Codex Cloud settings](https://chatgpt.com/settings/codex-cloud).
2. Find primarytraining. The live page currently shows Unpublished, Private, and 17 repositories.
3. Open its actions menu and choose Continue setup. If it says “Couldn’t start editing environment,” open the existing Codex chat **Set up primarytraining** instead. Do not delete the environment or discard its prepared state.
4. In the environment configuration, inspect the repository selection and add mehdighz1982/development-management. Keep the original 17 repositories selected. No new GitHub connection should be needed: the existing installation already covers all repositories.
5. Have the cloud setup agent compare the complete repository selection against repositories.json. It must check each checkout's remote, branch, commit SHA, clean/dirty state, and access to all remote branches. Empty repositories are valid placeholders but contain no code to check out.
6. Preserve existing uncommitted cloud work; fetch current GitHub refs without hard resets. Record any divergence rather than overwriting it.
7. Read development-management/AGENTS.md plus each project's instructions. Keep each canonical checkout in /workspace/<repository-name> inside the task.
8. Save the tested setup/start instructions and keep Privacy > Who can use > Only me. Dependencies can be prepared even while optional project credentials remain missing; distinguish repository access from fully working applications.
9. Publish and wait for Environment published. Adding a repo to a filesystem manually is not enough: the saved repository selection and published setup must also include it.
10. Start a fresh task through Work in > Cloud, select this environment, and verify all 18 selections/checkouts and their branch SHAs. Confirm that the task runs in cloud execution, not through a Mac executor. Only then close issue #1.

Codex can inspect/prepare the cloud setup once the user authorizes a message to the existing setup chat. This local audit chat cannot execute commands inside that separate cloud workspace. Publishing may require the visible environment controls; do not claim it is published from a saved draft.

## 2. Preserve and reconcile career work — issue #2

1. Open [Career Compass on Replit](https://replit.com/@mehdighz1982/Career-Compass).
2. Inspect its Git/version-control panel: GitHub remote, current branch, latest commit, uncommitted changes, and whether there are unpushed commits. Do not overwrite the workspace or import an empty GitHub repository on top of it.
3. Its Replit app ID matches historical QXSecure-Compass commits. Verify the actual Git remote before choosing between QXSecure-Compass and the empty Career-Compass placeholder.
4. Preserve current changes on a named GitHub branch of the correct canonical repository. Keep commit authorship and record Replit agent/platform assistance accurately. Never force-push as a shortcut.
5. Locate CarrierCompass in Replit (it did not appear in the connected app list). If it exists under another account/workspace or was renamed, supply that location; otherwise mark its empty GitHub entry as unresolved.
6. Compare JobScout/QXSecure and SignalHire by features and data model. SignalHire currently uses seed data and a refresh scaffold; do not call it a live job-search service.
7. Decide which project should be the active career product. Keep other implementations/archives until the user authorizes consolidation or deletion.
8. Write accurate root README/agent instructions for each active project, including setup commands, dependencies, service owners, known defects and validation.

Repository access does not need Clerk/database keys. To run the complete QXSecure application, securely configure development DATABASE_URL, CLERK_SECRET_KEY, CLERK_PUBLISHABLE_KEY and VITE_CLERK_PUBLISHABLE_KEY (the last two use the same Clerk development publishable key). The cloud setup chat references a particular existing Clerk app; verify ownership before changing it. Enter secret values directly in cloud environment settings or the supported secret manager, never in this repository or chat.

Any creation/reset of credentials, new provider authorization, production provisioning, recurring charge, or broader permission requires the specific user action/approval at that step. A missing optional key should not prevent verifying repository files/branches.

## 3. Finish local preservation — issue #3

1. JobCompass and vulntest committed history and tracked working snapshots are already preserved in this private repository's recovery directory. Verify the manifest and restore to a new directory in the cloud; leave original local copies intact.
2. JobCompass has only three starter files and no remote. Decide whether it stays archived or receives its own canonical GitHub repository. Do not merge it into another app merely because of its name.
3. vulntest's GitHub repository was empty; its local JSON database was modified. Preserve the original commit and modified snapshot separately before activating a normal branch in vulntest.
4. On the Mac, open OneDrive/Finder and locate the Nucamp course, desktop-tutorial, and rpi-clone checkouts listed in the report. Their filesystem reads timed out. If files are cloud-only, use the provider's download/keep-on-device action and wait for completion.
5. Inspect every recovered checkout's remotes, branches, commits and uncommitted files. Preserve relevant history and changes, excluding secrets, caches and personal tool configuration.
6. Compare against its GitHub destination. Export unmatched course work to a reviewed destination/branch; do not assume the README-only NucampFolder already contains it.
7. Exclude plugin caches, Gemini checkpoint shells and installed Hermes code from the application portfolio. OpenClaw persona/tool configuration needs its own review before export.
8. Record verification in repositories.json. Do not remove local copies until the GitHub backup and fresh cloud restoration are verified.

## 4. Future tasks and schedules

1. Account-wide Codex and ChatGPT custom instructions already contain the cloud-first preference and registry reference.
2. Use Work in > Cloud and the published environment for new coding tasks. Existing chats/tasks retain their own execution state.
3. Inspect each scheduled task separately. Repository publication does not migrate a local scheduler or heartbeat. Move/recreate it in a supported cloud execution mode only after preserving schedule, prompt and notification behavior.
4. Test one run and verify the actual execution host. Do not promise that a local heartbeat continues with the Mac off.

## Completion evidence

- All 18 repositories present in saved environment selection.
- Environment private and published.
- Fresh cloud task can read required refs/files and has the needed supported write path.
- Replit work preserved on GitHub, or clearly tracked as blocked.
- OneDrive files recovered and GitHub/cloud restoration verified, or clearly tracked as blocked.
- Existing schedules independently verified/migrated.

Do not close the three issues until their stated evidence is recorded. [Issue tracker](https://github.com/mehdighz1982/development-management/issues)
