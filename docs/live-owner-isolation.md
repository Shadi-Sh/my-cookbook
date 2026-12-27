# Live owner-isolation acceptance — 27 December 2026

**Result: the agreed two-real-account isolation gate passed.** The Founder performed account selection and confirmed two distinct ChatGPT accounts. The checks used real authenticated sessions and synthetic recipes/photos, with A initially in the Codex in-app browser and B in Chrome. A later signed in through Chrome for the reverse write check.

## Evidence and observation method

| Check | Result | Observation |
| --- | --- | --- |
| Own recipe, note and photo survive save/full reload/reopen | Passed for A and B | Direct browser observation |
| Searching for the other account's test recipe | No foreign recipe returned in either account | Direct browser observation; similarly named own recipes may still match the permissive search |
| A directly requests B's stored test photo | `HTTP_404`; no image returned | Direct browser observation |
| B directly requests A's stored test photo | `HTTP_404`; no image returned | Direct browser observation |
| B attaches A's photo to B's own synthetic recipe through `POST /api/state` | Ownership rejection `400`; notebook and version unchanged | Founder executed the reviewed console code and reported `account:B, status:400, unveraendert:true, passed:true` |
| A attaches B's photo to A's own synthetic recipe through `POST /api/state` | Ownership rejection `400`; notebook and version unchanged | Founder executed the reverse console code and reported `account:A, status:400, unveraendert:true, passed:true` |
| Sign B out through Sites, then request `/api/state` | `HTTP_401`; no notebook returned | Direct browser observation |
| After B signs out, request B's previously owned test photo | `HTTP_401`; no image returned | Direct browser observation |

A write-test pass required the exact response `Image unavailable or not owned`, followed by a fresh GET proving the same notebook content and version as before. Generic validation errors, conflicts or network errors were not treated as a pass. Neither test reported unexpected acceptance or restoration. The tests targeted only the synthetic test recipes and images; no existing real recipe was edited/deleted and no AI call was used.

An initially shared library view occurred before the explicit fresh sign-in as B. After account selection, the accounts showed distinct libraries and the agreed checks passed. The earlier view is not recorded as a confirmed isolation bug.

## Scope and remaining work

This closes the scoped live owner-isolation gate. It does not claim a penetration test, exhaustive authorization proof, destructive cross-owner deletion coverage, fresh physical iPhone text verification, or current provider-capacity measurement. Earlier dated documents stating that two-account isolation was open are superseded for this gate by this record.

Synthetic test records remain clearly marked in their respective libraries and do not count as P01–P03 product usage or demand. P01 has not been started by these checks. The isolation acceptance itself changed no application source, schema, access policy or quota. Existing feature-freeze tags remain unchanged. Dependency remediation and its separate release boundary are described below.

Raw local evidence stays outside the public repository. This summary excludes account emails/IDs, image IDs, recipe contents, credentials and console dumps. Dependency-audit counts and test totals from the October release remain historical snapshots; this acceptance does not refresh them.

## Dependency blocker and remediation

The [initial PR #10 CI run](https://github.com/Shadi-Sh/my-cookbook/actions/runs/52117280159) on 27 December reported **3 critical, 4 high and 13 moderate dependency advisories** and stopped before tests/types/build. The subsequent Founder-authorized security work in this PR applies targeted dependency patches. The full local audit now has zero known advisories; 106 tests, TypeScript, Worker build and the additional tooling checks pass. See [versions, compatibility risks and release boundaries](dependency-security.md#targeted-follow-up--27-december-2026). No audit gate was bypassed; the latest PR checks are the authoritative CI status.

These dependency changes are now live as Sites v14. The full two-account observations above precede the patches; the later [post-release text/image and scoped access checks](security-release-2026-12-27.md) are recorded separately. No Alpha-ready declaration follows from this record alone.
