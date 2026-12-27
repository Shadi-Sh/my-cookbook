# Security release v14 — 27 December 2026

PR #10 is merged as `7bde87300f5df2c696de33f6c8dc756514e041bf`. Its checked security head `a6039d6d79883e08fdcfc9f8f5c25a4af002a949` passed [CI](https://github.com/Shadi-Sh/my-cookbook/actions/runs/52118931665): frozen install, dependency audit, 106 tests, TypeScript, Worker build and secret-history scan. The full local dependency audit was zero known advisories across all severities, including tooling. [Patch versions and compatibility checks](dependency-security.md#targeted-follow-up--27-december-2026).

## Exact publication

- Sites version: **14**; source commit `72dc58efff0125975e9f423be7e5ee262f9c95fb`.
- Deployment: `appgdep_6b3123942e248191bded0af99d33425e`, **succeeded**.
- URL: https://my-cookbook.shadyyysh2.chatgpt.site
- Environment revision: **4**, unchanged. Full access policy equal before/after: public Site audience, revision **3**. The app still requires sign-in for private owner-bound notebooks/photos. A public Site audience is not public access to stored recipes.
- Exactly three dependency files were copied from merged main onto the existing Sites source. Relevant app/lib/components/db/build/drizzle source, manifests, Vite config and dependency files were compared and matched merged main byte-for-byte before packaging. The exact source was pushed and packaged with the Sites helper; production build passed.
- No application-source changes, schema migrations, secret changes, quota changes, provider changes or product features.

## Post-release live checks

| Check | Result |
| --- | --- |
| German text-only Cloudflare AI → review/edit → save → full reload → search → reopen | Passed in Chrome; quantities/times and explicit review marks persisted |
| English recipe image → German AI draft → review/edit → save → full reload → search → reopen | Passed in the in-app browser; amount/unit separation and 8–10 leaves / 2–3 sprigs persisted |
| AI save boundary | Suggestions remained outside the recipe until explicitly accepted; saving was explicit. Reviewed fields and edited title remained marked after reload |
| Personal allowance | Two successful calls, remaining 20 → 19 → 18; no automatic retry, quota reset or paid fallback |
| Anonymous notebook read / existing photo read | Both 401, no recipe/photo content returned |
| Anonymous notebook write | 401 |
| Self-supplied identity headers without authentication | 401 |
| Signed-in own existing test photo | Loaded successfully |
| Signed-in foreign test photo | 404; no foreign image returned |
| Search for the other account's test recipe | No foreign test recipe returned |

Chrome automation could not supply a local file through its upload interface without extra extension permissions; the native automation also failed to open the chooser. No extension permissions were expanded. Image acceptance therefore used the normal in-app upload, which succeeded. This is not a new successful Chrome image-upload claim or a physical-device test.

Both saved records are clearly identified as synthetic release tests, with notes excluding them from pilot observations. No existing real recipes were edited/deleted. Raw evidence, account identifiers, photo IDs and request traces remain outside this public repository.

## Freeze and boundaries

Renewed feature-freeze tag: `alpha-freeze-2026-12-27-security`, pointing to the merged runtime baseline `7bde873`. Sites uses the separate exact source commit above. Previous tags remain unchanged. No new features until the agreed pilot review.

The full [two-account live isolation acceptance](live-owner-isolation.md) preceded these dependency patches. This release adds the explicit access checks above; it does not claim both manual foreign-photo write tests were repeated post-patch. Existing automated owner/isolation regressions passed on the updated dependencies. The fresh physical iPhone text retest and current provider-capacity measurement remain separate; P01 was not started by synthetic acceptance. No blanket Alpha-ready declaration.

Rollback: redeploy saved Sites version 13 (source `66ced20c2ed42b542547cb489e1845f9bb00e465`); no database rollback is needed. That restores the previous dependency state, so it is only an emergency recovery option, not resolution of the advisories.
