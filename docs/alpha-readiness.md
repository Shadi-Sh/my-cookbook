# Alpha readiness — 27 December 2026

**Alpha-ready for the moderated pilot phase P01–P03. P01 may start.** This is a technical readiness decision for the existing MVP: Import → Review → Save → Find again. It does not start a pilot automatically, invite new accounts, approve the eight-person main study or certify production security.

## Final iPhone acceptance

The Founder reported the physical iPhone text test passed: AI import, editing, explicit saving, full reload, finding the recipe again, and retained review status. This closes the physical-device text gate following the Sites v14 release. It is a Founder-reported practical result, not an agent-observed device trace. Exact iPhone model, iOS/browser version, timings, quota consumption and additional per-field accuracy results were not supplied and are not invented. The prescribed procedure used text only; no new image test is inferred from this report.

The earlier reported real-smartphone navigation/manual editing and English AI image acceptance remain separate evidence. Synthetic acceptance records are excluded from product usage and demand metrics.

## Gate review

| Alpha requirement | Evidence | Assessment |
| --- | --- | --- |
| Text/image → draft → explicit review/edit → save → reload/find | [Sites v14 post-release acceptance](security-release-2026-12-27.md) plus the physical iPhone report above | Passed for pilot scope |
| Owner isolation with two real accounts | [Full live acceptance](live-owner-isolation.md): separate notebooks/search, foreign photos rejected, foreign-photo writes rejected without changes, sign-out protection | Passed; full manual writes preceded dependency patches, scoped access checks were repeated on v14 |
| Recovery including photos and safe photo removal | [Safety checks](alpha-safety-checks.md): validated local full Worker/D1/R2 backup roundtrip, byte integrity, reference-protected deletion and grace-period orphan cleanup | Passed for documented Alpha scope; no new production restore or mobile backup test claimed |
| AI optional / quota behavior | Founder confirmed library/navigation/edit/save/reload remain usable with exhausted personal allowance; atomic user/day quota and UTC reset/concurrency regressions pass | Passed for pilot; no new live reset-boundary measurement claimed |
| Security patches and release | PR #10 merged; v14 deployed; full dated audit zero known advisories, 106 tests/types/build and CI passed; access policy preserved | Passed for this baseline |
| Content-free diagnostics and review boundary | Existing fixed categories/request references, no content/secret logging; suggestions and saving remain explicit | Existing checks retained |

Current baseline: `alpha-freeze-2026-12-27-security`, GitHub runtime baseline `7bde873`, Sites source `72dc58efff0125975e9f423be7e5ee262f9c95fb`, version 14. This documentation change needs no deployment and moves no existing tag.

## Pilot conditions and main-test boundary

P01 is the Owner and has not started through these technical tests. Follow [the P01 protocol](pilot-p01.md); the 5–7-day observation starts with the first real session. Before each moderated session ensure at least two personal attempts are available. The configured Owner has 20 attempts per UTC day; other accounts have two. No automatic retries, refunds, paid fallback or quota resets. P02/P03 retain their separate invitation/access decisions; this document adds nobody.

The earlier [Free-plan dashboard observations](alpha-ai-usage.md) and small representative usage sample are historical, not a current December capacity reading. The scoped pilot proceeds within the already agreed small pilot arrangement; provider/quota failures are recorded separately from absent product need. A provider problem pauses the affected session; do not silently raise quotas, switch providers or upgrade to Paid.

**Eight-person main test: not yet released.** Before starting it, recheck actual account-wide Cloudflare usage, other consumers and remaining daily reserve against representative intended Alpha use. Preserve existing per-user allowances so participants cannot consume one another's app quota. A shared provider capacity shortage requires a Founder decision, with Product & Growth assessing study impact; no complex quota/billing infrastructure is implied.

Known Alpha limitations remain documented: bounded notebooks, unencrypted private backups, local rather than destructive production recovery evidence, limited live retest scope and no independent penetration test. They do not become new product work in this update. No features until P01–P03 are completed and reviewed, except necessary scoped bug/security fixes.
