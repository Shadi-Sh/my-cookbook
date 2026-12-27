> Live release, 27 December 2026: PR #10 merged; Sites v14 security updates published. Text/image AI flows and scoped access checks passed. Current feature freeze: `alpha-freeze-2026-12-27-security`. See [release evidence](docs/security-release-2026-12-27.md).

# Security model

## Assets and trust boundaries

Private recipe texts/photos, cooking history and pantry data belong to a signed-in user. Trust boundaries: browser → private Sites dispatcher → Worker → D1/R2, and untrusted imported JSON/photos → validation → editable draft. Chat-generated data is untrusted. Optional Cloudflare Workers AI receives selected recipe text or images only after explicit consent. See docs/architecture.md for the current data flow and open provider-policy checks.

## Implemented controls

- Access-restricted deployment. Authentication comes from the trusted platform dispatcher; do not expose the Worker as an independently public service with spoofable identity headers.
- All API reads/writes require the signed-in identity, and queries bind that identity in prepared statements. Image metadata lookup checks both image ID and owner. Notebook writes validate ownership of current/revision images.
- Write requests require an exact same-origin Origin header. No permissive CORS, cookie-based app session or password store is added.
- Request streams are size-limited before full assembly. Zod applies field lengths, count limits, known fields, numeric bounds and unique recipe IDs. JSON imports cannot execute code. React renders user strings as text; source strings are not automatically fetched or rendered as HTML.
- Image uploads restrict JPEG/PNG/WebP MIME and signatures, use random keys and private reads with nosniff and no-store. The normal client resizes/re-encodes images; the server verifies signatures, not a full image decoder. Uploaded files are never treated as executable content.
- All per-user API responses are non-cacheable. Mutation version checks prevent stale overwrites. Upload quotas and per-request limits bound ordinary use; there is no bespoke rate limiter yet.
- No runtime SQL schema initialization or privileged frontend key. Cloudflare AI credentials remain server-side. Recipe URL fetching is limited to a fixed HTTPS publisher allowlist, including redirects.
- Credentials and environment files are ignored by git. Only logical storage binding names and platform Site identity are committed. Build artifacts and database preview state are ignored.

## Verification

Automated tests exercise actual repository SQL in in-memory SQLite for two identities, stale writes and image ownership, plus the pure access policy. Domain tests cover imports and multilingual matching. Full dispatch authentication, real mobile interaction and complete R2 backup restoration require additional live tests. Passing tests are not proof against all attacks.

## Development isolation

The supplied Dev Container uses a non-root user, only the project workspace mount and a named dependency volume, with no privileged flags, host Docker socket or private home-directory mounts. It retains tool permission checks; no permission bypass is configured. Container network access is not restricted by a custom firewall in this first configuration. Code can access all files and credentials explicitly made available inside the container. Dev Container execution itself has not been verified here; the build was run in the managed workspace.

## Known limits and next security work

- The notebook is one bounded JSON document per user. Concurrency is account-wide; independent edits need reload/retry. Restore/uploads have no automatic orphan-photo cleanup.
- Photos use a signature check, not malware scanning or full server transcoding. Private access, correct MIME and nosniff reduce active-content exposure.
- Backup files are unencrypted and contain private data. Keep them outside a public repository.
- The platform handles TLS and sign-in/access policy. There is no independent security audit, enforced custom CSP for the React app, or application-level rate-limiting implementation.
- Before a public demo or migration to different hosting: verify identity provenance, access controls, storage policies, abuse limits and CSP compatibility anew. Use synthetic data only.

Report issues privately to the project owner; no public security inbox has been configured.

## Dependency review at handoff

Production dependency advisory scan on 2026-10-01 after patching: {'info': 0, 'low': 0, 'moderate': 0, 'high': 0, 'critical': 0}. This snapshot is not a guarantee of future vulnerability status. Overrides are pinned in pnpm-workspace.yaml; preserve and periodically review them.

## Recipe extraction

Photo OCR runs on-device using same-origin pinned Tesseract worker, WASM and language files. Local OCR sends no recipe content to an external service. The separate optional AI workflow sends selected content to Cloudflare with explicit consent. Images are restricted by type, bytes (10 MB) and decoded dimensions (40 million pixels), then resized to at most 2500 pixels per edge. Text has a 30,000-character limit and remains React-rendered plain text. The parser never executes recipe instructions, performs web requests, or evaluates markup. Existing fields require explicit replacement consent; saving and owner authorization use the existing editor/API validation. The source photo is not retained by OCR. Original text is retained only when the recipe is saved. Recognition accuracy is not guaranteed; imported amounts and steps require human review.

## Current review: 2026-10-03

The personal atomic AI cap is two attempts per authenticated user and UTC day, including provider/network failures. Owner comes from server authentication, never request input. It is not a monetary budget guarantee. Workers Free has been reverified; measured synthetic text/image token usage and the outstanding updated dashboard reading are documented in docs/alpha-ai-usage.md. Photo deletion is reference-protected, orphan cleanup is explicit, and backup compatibility/restore has automated and local runtime coverage. General upload/link rate limiting, a physical smartphone test and two real live-account isolation checks remain open. See docs/alpha-safety-checks.md for evidence and limits.

## Repository readiness review — 27 October 2026

The full dependency audit is now zero known advisories, including development tools; see [remediation and compatibility checks](docs/dependency-security.md). This supersedes older audit snapshots above for the repository branch only. Production now runs the separately verified Sites v13 security release. The owner exception is 20 AI attempts/UTC day; other users retain two. Live two-account isolation remains an open verification item.

Gitleaks 8.30.1 scanned all locally fetched Git refs with redacted output and found no secrets. An additional private pattern/value scan found no current configured credentials, personal email identities or personal filesystem paths in the reviewed history. Scans cannot prove absence of all secrets. CI repeats a redacted history scan and blocks high/critical dependency advisories.

### Reporting a vulnerability

Do not post credentials, private recipes or exploit details in public issues. GitHub private vulnerability reporting is enabled: use **Security → Report a vulnerability**. If it is unavailable, contact the [repository owner](https://github.com/Shadi-Sh) privately through an established channel; otherwise open only a neutral request for a private contact channel, without vulnerability details. A dedicated security inbox is not configured. Private vulnerability reporting was verified enabled after publication on 27 October 2026.

## Live owner-isolation acceptance — 27 December 2026

The agreed live two-real-account checks passed: own save/reload/search, foreign photo reads rejected with 404, foreign photo references in notebook writes rejected with 400 without changes to state/version, and notebook/photo access rejected with 401 after sign-out. The [acceptance record](docs/live-owner-isolation.md) distinguishes direct browser observations from the Founder's manual console results and defines the limits. This supersedes older statements above that the two-account gate remains open; it does not refresh historical dependency audits or close separate device/pilot gates. No runtime or access-policy change was made.

## Dependency follow-up — 27 December 2026

PR #10 applies targeted patches after CI reported 3 critical, 4 high and 13 moderate dependency advisories. The updated local graph has zero known advisories and passes 106 tests, TypeScript, Worker build and compatibility checks. The [maintenance record](docs/dependency-security.md#targeted-follow-up--27-december-2026) lists versions and risks. CI audit/secret gates remain enabled. These December patches are now live as Sites v14; see the release evidence above for post-release access checks and the distinction from the earlier complete two-account test.

## Physical-device acceptance and pilot readiness — 27 December 2026

The Founder reports the real iPhone text flow passed through edit/save/reload/find with retained review status. [Alpha readiness](docs/alpha-readiness.md) now permits the moderated pilot scope; this does not certify security or approve the eight-person study. Device/version details were not supplied. Historical audits and provider usage are not treated as fresh measurements.
