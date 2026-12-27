# Dependency security maintenance — 2026-10-27

The 2026-10-19 audit was historical. Rechecking the original lock on 2026-10-27 found 2 critical, 5 high, 7 moderate and 3 low production advisories; including development/build dependencies there were 2 critical, 31 high, 29 moderate and 10 low advisories. Counts are advisory entries, not independently exploitable app paths.

## Targeted changes

- Next 16.3.6 → 16.4.1, ESLint Next config → 16.4.1; React/React DOM/server-dom-webpack aligned on 19.2.8. Fixes the reported Next/upstream security ranges without switching frameworks.
- Vite 8.0.13 → 8.1.6; existing Vinext and Cloudflare plugin architecture retained.
- Zod 3.25.76 → 4.6.6 addresses constrained-collection memory exhaustion. Existing consumers accept this version (the ESLint hooks/validation-error packages permit Zod 3 or 4). Zod 4 applies defaults inside partial objects; AI parsing explicitly retains only supplied fields after validation, preserving unknown yield and rejecting empty recipe results. Existing regression tests found this behavior change; an additional sparse-draft test locks it down. Notebook formats and migrations are unchanged.
- Targeted transitive overrides: sharp 0.35.5, source-map-js 1.2.2, fast-uri 3.1.9, undici 7.30.1, ws 8.21.0, js-yaml 4.3.2, brace-expansion 1.1.21 / 5.0.12, esbuild 0.28.1, fflate 0.7.5 and image-size 2.0.3. Keep separate major lines where applicable. esbuild also replaces the old Drizzle development loader dependency; verify schema tooling as well as build before accepting it.

Overrides are security constraints, not a permanent reason to pin old versions. Review/remove them when the parent dependency guarantees an equally safe release. Existing seven-day minimum release age and explicit build-script allowlist remain enabled. No broad latest-version upgrade or automated force-fix was used.

## Evidence

Final full `pnpm audit --json` on 2026-10-27: **0 critical, high, moderate, low or informational advisories**, including development dependencies. 106 automated tests and TypeScript passed. Build and clean-clone/runtime checks are recorded in [public readiness](public-cv-readiness.md). CI repeats tests/types/build and fails on high/critical audit findings. Audit availability/freshness is external; a clean result is not proof of absence of vulnerabilities.

The production Site has a separate release lifecycle. Preparing/merging this repository does not prove the deployed Worker has these patches; deploy and verify it separately without changing the access audience or claiming a new Alpha runtime freeze.

## Primary advisories

- [Next image optimization / upstream sharp](https://github.com/advisories/GHSA-2464-fhr4-w9xw)
- [Next typed-array cache issue](https://github.com/advisories/GHSA-673q-mjm6-r5xr)
- [Zod constrained collections](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5)
- [Source maps](https://github.com/advisories/GHSA-68fv-2mgg-jv7q)
- [sharp](https://github.com/advisories/GHSA-wq5f-xc86-pv6w)

The full redacted/local audit outputs are evidence for this review and are not user telemetry. Re-run the current registry audit before the next release rather than treating these counts as permanent.

## Targeted follow-up — 27 December 2026

The initial PR #10 audit blocked CI with **3 critical, 4 high and 13 moderate** advisories. The corrected dependency graph now reports **zero known advisories across all severities**, including development tools. This is a dated registry result, not a claim about future findings or the currently deployed Site.

| Dependency | Previous → selected | Purpose |
| --- | --- | --- |
| React / React DOM / react-server-dom-webpack | 19.2.8 → 19.2.9 | Align the React family on the patched RSC release |
| Next / eslint-config-next | 16.4.1 → 16.4.5 | Resolve reported Next advisories while retaining the existing release line |
| Vite | 8.1.6 → 8.1.7 | Patched development-server release; existing loopback restriction retained |
| cross-spawn 7 | 7.0.6 → 7.1.1 | Cover reported command-injection ranges, including Windows tooling |
| ws 8 | 8.21.0 → 8.23.0 | Resolve the reported WebSocket memory-exhaustion advisory |
| es-toolkit | 1.50.0 → 1.53.1 | Resolve the reported high-severity advisory |
| satori | 0.16.0 → 0.33.5 | Resolve the reported transitive rendering advisory |
| minimatch 10 consumers | 10.2.5 → 11.0.10 | The reported affected ranges require the newer major; 11.0.10 also avoids a low-severity matcher-cache advisory in 11.0.8 |
| terser 5 | 5.47.1 → 5.51.3 | Resolve the reported tooling advisory |
| semver 6 / 7 | 6.3.1 / 7.8.5 → 6.3.2 / 7.8.6 | Keep both major lines and patch reported ranges |

Only dependency manifests and lockfile change application inputs. Existing Vinext, Cloudflare plugin, authentication, owner checks, quotas, database schema, AI provider and product behavior are retained. The larger lock diff includes aligned Next native packages, React peer-resolution keys and transitive dependencies required by the selected releases; it is not a broad upgrade to latest versions.

The minimatch major override and satori pre-1.0 minor jump deserve future review/removal once their parents require safe versions. There are no direct satori/next-og/ImageResponse imports in app/lib/components; this alone is not a proof of unreachability. Compatibility was checked with the full app build and an ESLint/TypeScript-parser smoke check for the affected tooling. No vulnerable-version exception or advisory suppression was added.

All selected releases meet the existing seven-day minimum release age; npm publication metadata was checked and pnpm's strict release/build policies remain enabled. The minimatch 11.0.10 release was published on 30 November, before the policy cutoff. `package.json` and `pnpm-workspace.yaml` overrides agree; the final frozen-lockfile installation passes.

Validation: **106/106 automated tests**, TypeScript, Worker build, Drizzle schema check and the targeted parser/tooling smoke pass locally. Existing tests cover imports/AI decoding, units, per-user quota/reset/concurrency, SQLite owner isolation, backup/restore and error categorization. No additional product test scaffolding or feature work was added. GitHub CI runs the same tests/types/build and the existing audit and secret-history scan; consult PR #10 for the exact checked commit and results.

This change is prepared in PR #10; **the live Site has not been redeployed with these December patches**. The previously documented live isolation acceptance remains evidence for that earlier runtime. A separate controlled release and live verification are required before claiming that production runs these patches. Existing freeze tags are unchanged.

Advisory references: [React RSC](https://github.com/advisories/GHSA-xqc2-xf4c-x3h3), [cross-spawn](https://github.com/advisories/GHSA-ghv9-86vm-4v8m), [Vite](https://github.com/advisories/GHSA-p4f5-76q4-ffq7), [minimatch patch](https://github.com/advisories/GHSA-3924-r96c-gp9w).
