> Live release, 27 December 2026: PR #10 merged; Sites v14 security updates published. Text/image AI flows and scoped access checks passed. Current feature freeze: `alpha-freeze-2026-12-27-security`. See [release evidence](docs/security-release-2026-12-27.md).

# Project status – 27 December 2026

## Alpha scope

Milestone: **Import → Review → Save → Find again**. PR #5 was merged into the safety branch; PR #4 then integrated the combined changes into main. Feature baseline is tagged `alpha-freeze-2026-10-19`; see [freeze rules](docs/alpha-freeze.md). No feature work until P01–P03 are completed and reviewed.

P01 is the owner, confirmed by the user. Pilot preparation is complete; the first real moderated session and subsequent 5–7-day observation are pending. Sessions start with two available personal AI attempts. No automated Alpha analytics has been deployed; the separately prepared measurement patch is not integrated. Actual observations remain outside this Git checkout.

## Current implementation

React/TypeScript recipe library, editor, photos, search, tags, revisions, pantry and shopping utilities; deterministic DE/EN/FA text/ingredient handling, on-device OCR, approved-site JSON-LD import, optional Cloudflare text/image AI with DE/EN output, explicit consent/review and persisted AI provenance. Personal two-attempt UTC-day quota, bounded provider decoding and safe failure categories, validated photo backup/restore and protected photo cleanup are implemented.

No complete recipe translation, LLM/vector search, billing infrastructure or new provider. Persian image accuracy is not an Alpha blocker. AI remains optional for library use.

## Verified evidence

- Live two-real-account isolation acceptance passed on 27 December: own save/reload/search, foreign photo reads and writes rejected in both directions, and logged-out access rejected. Direct observations and Founder-reported console results are distinguished in the acceptance record.

- 105 tests, TypeScript and Worker build passed. Combined PR #4/#5 CI passed before merge.
- Authenticated live text-only AI import, explicit review/edit/save, reload/search/open passed on 19 October; quantities/ranges and review marks persisted. Test was in the in-app browser.
- Owner confirmed real-smartphone login, navigation, search, opening/editing/saving, reload, keyboard/scrolling and an English AI image import. Library remains usable when personal AI quota is exhausted.
- Full local photo-backup restore passed with byte integrity and protected-reference deletion tests. This does not prove production restore on a separate real account.
- Deterministic ingredient aliases already match milk/Milch/شیر. Controlled live provider comparison accepted both string content and a text-part array; no general request-format defect demonstrated.

## Readiness and remaining limits

**Alpha-ready for the moderated P01–P03 pilot phase; P01 may start.** The [readiness review](docs/alpha-readiness.md) distinguishes direct observations from Founder reports and preserves the main-test capacity boundary.

The agreed live two-account isolation gate has passed; see [observation methods and scope](docs/live-owner-isolation.md). The Founder now confirms the physical iPhone text flow and retained review status; that gate is closed. Cloudflare Free and actual usage were checked live (80.75/10,000 before the Owner exception). A feature freeze is not an Alpha-ready or public-release approval.

The October repository preparation passed 106 tests, TypeScript, build and a zero-advisory dependency audit at that time. The initial 27 December PR #10 CI audit reported 3 critical, 4 high and 13 moderate dependency advisories. Targeted remediation now yields zero known advisories, with 106 local tests, TypeScript and Worker build passing; the latest PR checks provide CI status. No audit gate was bypassed. The December dependency patches are deployed as Sites v14. The complete two-account live isolation acceptance preceded the patches; the post-release scoped access checks are documented in the release evidence above. Historical remediation is documented in [dependency security](docs/dependency-security.md). Production was redeployed as Sites v13; see the release evidence above. Repository is public; no new test-account access was granted.

MIT was explicitly selected; third-party notices and a verified local setup are included. Public/CV findings and an honest CV description are in [readiness](docs/public-cv-readiness.md). Codex assistance is disclosed. No large user base, completed penetration test or validated product demand is claimed.

## Reference documents

- [Alpha safety checks](docs/alpha-safety-checks.md)
- [Live text/image comparison](docs/ai-text-image-comparison-2026-10-19.md)
- [AI error diagnosis](docs/ai-text-diagnosis-2026-10-05.md)
- [Provider usage and measurement limits](docs/alpha-ai-usage.md)
- [P01 protocol](docs/pilot-p01.md)

Earlier implementation details remain in Git history. This file describes the current state rather than repeating outdated initial-release claims.

## Owner AI freeze exception

P01 has not started. Renewed full text/image live acceptance passed; start only after setting the new freeze `alpha-freeze-2026-10-20-owner-ai`. Keep Cloudflare Free; configured Owner 20 attempts/UTC day, other accounts 2. No provider switch or paid plan. [Comparison and acceptance record](docs/ai-usage-freeze-exception.md).
