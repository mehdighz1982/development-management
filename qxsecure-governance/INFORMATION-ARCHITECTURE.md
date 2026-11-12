# Information architecture & source-of-truth register
**Status: Draft** | Owner: QXSecure founder | Review: prior to implementation

## One source of truth per artifact
| Domain | Canonical system | Linked/indexed in | Default classification |
|---|---|---|---|
| Formation, licenses, owner resolutions | QXSecure-owned restricted Google Workspace Drive | Notion metadata link only | C3 |
| Legal, contracts, customer agreements | Restricted Workspace Drive; signed contract service if adopted | Notion metadata link | C3 |
| Banking, tax, receipts, accountant work | Accounting system plus restricted Workspace records | Notion obligations index | C3 |
| Branding originals and marketing artwork | Workspace media masters; approved web assets mirrored into GitHub | Notion Brand hub | C1–C2 |
| Corporate governance standards | This private GitHub governance repository, approved versions separately in company Drive | Notion governance index | C1–C2 |
| Portfolio research & technical PRDs | A private, dedicated QXSecure product/docs repo when provisioned | Notion portfolio pages | C1–C2 |
| Source, IaC, ADRs, SBOM metadata, CI/CD | Product-specific GitHub repos | Notion initiative links | C1–C2 |
| Implementation backlog, defects, PRs | GitHub Issues/Projects | Notion links and rollups, not competing copies | C1–C2 |
| Corporate tasks, decisions, vendors, marketing initiatives | Notion database | GitHub for associated engineering tasks only | C1–C2 |
| Sales leads and support customer details | Approved CRM/ticketing system (not yet selected) | Notion aggregate counts only | C2–C3 |
| Production customer data and event logs | App database, object store and monitored logging service (architecture TBD) | Asset register only | C3–C4 |
| Encryption keys, API credentials, deploy tokens | Secrets manager, managed identity and provider-native encrypted bindings | Nonsecret inventory metadata only | C4 |
| Recovery copies | Isolated encrypted backup/archive accounts | Recovery inventory in Notion | Same class as original |

## Logical QXSecure Workspace folders (NOT yet created)
Corporate-Governance; Legal-and-Compliance; Finance-and-Tax; Sales-and-Contracts; Marketing-and-Brand; Approved-Portfolio-Exports; Vendor-and-Operations; Records-Archive. Apply separate ACLs/Shared Drives for finance/legal/customer data; no blanket domain-wide sharing.

## Notion HQ (initial private staging until company ownership verified)
Portfolio; Corporate Initiatives; Decisions; Risks; Assets/Vendors (nonsecret metadata only); Documents Index (link/classification/owner/status); Operations. Notion does not store passwords, tax returns, signed customer contracts or production logs.

## GitHub target model
- Preserve existing personal-owned repos: `mehdighz1982/development-management`, `qxsecure-website`, `qxsecure-brand-system`, `qxsecure-ai-access` and other pre-existing projects. Never silently rename, duplicate or rewrite origins.
- Verify/create a QXSecure **GitHub organization separately** with owner/recovery controls; transfer repos only after IP, permissions, CI/CD, deploy keys and redirect effects are assessed.
- When provisioned, `qxsecure-products` contains ten research dossiers: agentguard, siteshield, vulnintel, codeguard, cloudguard-lite, assess, vendorwatch, secretguard, threatlens, cyberacademy. Product implementation repositories only when authorized.
- GitHub Issues own engineering workflow; Notion owns company-level portfolio initiatives. Do not claim a live automatic sync between them.

## Document metadata
Every material record: unique ID (`QXS-DOC-####`); title; business domain; classification; owner; status DRAFT/REVIEW/APPROVED/RETIRED; canonical URL; product; created/updated; last review; next review; retention decision; disclosure scope.

## File naming
`QXS_<DOMAIN>_<TOPIC>_vMAJOR.MINOR_YYYY-MM-DD.ext` for exported final versions. Editable Docs rely on file ID and version history; append version in exported snapshots, not every live draft.

## Tenant isolation
Customer data must use per-tenant authorization at every boundary; never expose customer C3/C4 data to general Notion/Workspace integrations or AI agents. Require documented data flow, residency, retention, deletion and backup/restore tests before launch.

## AI interoperability
Common entrypoints are canonical GitHub URLs, authenticated Google Workspace document links and Notion pages. Every agent must use own scoped connection. Human-reviewed PR for code, product, policy changes; append evidence and provenance. No general agent access to C3/C4 by default.