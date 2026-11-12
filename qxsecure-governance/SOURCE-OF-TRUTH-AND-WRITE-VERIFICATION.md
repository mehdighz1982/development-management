# QXSecure — Source-of-Truth, Save/Verify and Migration Control
**Status: DRAFT pending founder approval** · **Baseline: 2026-11-12** · **Classification: C1 Internal**

## Policy objective
Every product/operations artifact has **one canonical owner system**. Copies are linked, versioned and reconciled. A Notion page or AI answer must never be treated as evidence of a successful commit, migration or backup without readback.

## Matrix
| Record | Primary authoritative store | Notion responsibility |
|---|---|---|
| Corporate initiatives, decisions, research readiness, 15 gates, vendor selection/setup | Notion QXSecure HQ (private staging; corporate account ownership TBD) | Editable master records |
| Technical implementation issues/bugs/PR work | GitHub Issue/Project in verified target repo | Link/summary, not separately editable shadow issue |
| Product research, market dossiers, architecture docs, PRDs, governance policy | GitHub private product docs repo (not yet established) | Document index, status and canonical link only |
| Historical generated QXSecure portfolio | ChatGPT Library controlled release v1.0 until classified and migrated | Migration register only; not a permanent cross-agent URI |
| Legal, tax, accounting, customer contracts, licensed design originals | Company-owned QXSecure Google Workspace Drive (connection unverified) | Metadata and access-controlled link only |
| Source code, IaC, build and release proofs | Target product GitHub repo + artifact registry | Project milestone/status and repo links |
| Application tenant records, runtime logs, backups | Approved cloud environments and backup systems | Nonsecret resource metadata only |
| Credentials and signing keys | Company-managed password vault and cloud secrets service | No raw values ever |

## Evidence audited 2026-11-12
- 10 product records, 9 company initiatives, 5 governance decisions in Notion.
- 40 service option records and 14 account setup tasks in Notion; 2 original CSV attachments on the service-selection page.
- 71 original research/backlog gaps imported as **Open**, preserving GAP-001..GAP-071.
- 15 lifecycle stages imported as **Open**, preserving stage 0..14 and separate original-status notes.
- The controlled ChatGPT Library QXSecure Apps release contains ~190 historical files plus later account-selection artifacts. **All files are not in Notion or GitHub**; product dossiers and full market evidence remain in the Library. Do not infer 190 Markdown or CSV files have been migrated.
- The service selection XLSX remains in Library, not uploaded as Notion attachment. Live Notion tables now own their editable operational values.
- 200-company competitive inventory and 66 user-supplied resource URLs remain in original research files rather than first-class Notion records.
- QXSecure Workspace Drive connection and permanent company Notion/GitHub ownership are unverified; GitHub governance docs are on branch `governance/qxsecure-information-architecture-20261112` in draft PR #4, not merged into main.

## Safe transaction for EVERY change
1. **Identify & authorize:** unique record ID, artifact owner, classification (C0..C4), canonical URI and target repository/branch. Validate connected account and rights.
2. **Read current:** fetch latest version and provenance; verify branch/HEAD for GitHub; check Notion row/page to prevent duplicate; preserve source version/checksum when migrating.
3. **Modify only canonical source:** Notion management record, GitHub tracked file or authorized corporate Drive document. Use PR for technical and policy content, unless explicit authorized exception.
4. **Verify write:** fetch saved Notion row/page and check ID/status/content, or fetch GitHub commit/branch/blob, or read Drive file ID/revision. Save result/commit hash; do not claim success on unverified write.
5. **Update indexes:** put canonical link, change state, assignee, evidence link and date in appropriate linked Notion management tracker; update GitHub project issue/PR only if owned there. No conflicting independently editable copies.
6. **Release/document handoff:** label draft/review/approved, append change log (who/platform/tool, timestamp, source/target ids, exact changes, check results). Material policy/architecture requires owner review.
7. **Backup and recovery:** periodic independent export/snapshot/restore test; retention, access grants and revocation reviewed. A download is only a copy: modifying the download never changes the canonical original.
8. **On failure:** stop, record partially completed destinations as `Needs reconciliation`, compare revisions, do not overwrite a newer remote version, and notify owner.

## Distinct statuses
`Proposed / In Review / Approved` describe management decision.
`Not Started / In Progress / Blocked / Verified Complete` describe execution.
`Canonical / Archived Copy / Working Export / Not Migrated` describe file authority.
Never conflate these.

## Critical limitations
No actual automatic GitHub–Notion–Drive synchronization, scheduled data reconciliation, webhook, action or automation was configured. A chat-session response cannot guarantee future off-session saves by other agents. A linked artifact is not necessarily the latest version. Only explicit tool execution and readback verifies each change.
Company Notion is currently **private personal staging** and must not hold C3/C4 data. Do not create company confidential Drive folders in a connected personal Gmail Drive.

## Next migration work packages
- Assign a verified company-owned Notion tenant, GitHub organization and QXSecure Workspace Drive, then review ACLs.
- Classify 190 controlled-release documents plus subsequent account-selection artifacts and choose canonical owner per file.
- Provision a private QXSecure product docs repo, import only cleared technical/market dossiers and preserve provenance/hash crosswalk, commit and verify.
- Create a Notion **Document & Evidence Index** with canonical provider URL, product, classification, version, owner, stage, review status, and migration verification.
- Reconcile 14 decision-history entries with five existing governance decisions; avoid duplicate decision authority.
- Decide whether 200 vendors and 66 supplied URLs merit separate Notion *research tracker* rows; source-of-truth for evidence stays GitHub.
- Define and test allowed automated sync only after permissions, business tenancy, conflict resolution and costs approved.

## Source links
- Notion HQ: https://app.notion.com/p/416cb416536c81889663c81ed93d9c4b
- Notion service selection: https://app.notion.com/p/416cb416536c8104a556e3e8055a3337
- Notion portfolio backlog: https://app.notion.com/p/611306db4b934149b63085b3600c4b54
- Notion lifecycle gates: https://app.notion.com/p/dafd7c7b11f74144a4001e5045c661e1
- Governance PR: https://github.com/mehdighz1982/development-management/pull/4

AI platform handoff: ChatGPT via official connectors. No Codex cloud session, production workload or local machine used.
