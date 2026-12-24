# Dependency exceptions

Releases younger than 14 days, allowed only because they fix a published security
advisory (CLAUDE.md, "Dependencies"). `scripts/check-deps.mjs` reads the table below.

An entry past its expiry date fails CI, even if the release is now old enough, so a
stale exception can't linger. A row the script can't read fails too. A daily scheduled
run catches a lapse when nothing was pushed.

| Ecosystem | Package | Version | Published | Advisory | Recorded | Expires |
|---|---|---|---|---|---|---|

`Ecosystem` is `npm`, `pypi`, `crates` or `rust-toolchain`. Adding an ecosystem means adding
a reader to `scripts/check-deps.mjs`. Pyodide is pinned as the npm package `pyodide`, so
the npm rows cover it.

## Accepted advisories

Advisories with no fixed release to adopt, accepted for a stated reason and a short time.
`node scripts/check-deps.mjs --audit <dir>` runs `npm audit` there and fails on any finding
not listed here for that directory, on any entry past its expiry, and on any entry whose
advisory no longer appears, so the entry goes as soon as the fix is in.

None. minimatch GHSA-3924-r96c-gp9w (low) was accepted for web and deploy from
2026-12-14 to 2026-12-24, until its fix, minimatch 11.0.10, passed the 14-day rule.

## Overrides

npm `overrides` that force a transitive package to a fixed release because a direct
dependency still declares a vulnerable range. `scripts/check-deps.mjs` fails on any
override in a `package.json` that is missing here or recorded at another version, on any
row whose override is gone, and on any row past its expiry. Every forced version also
passes the 14-day rule.

| Where | Package | Version | Advisory | Recorded | Expires |
|---|---|---|---|---|---|
| web | minimatch | 11.0.10 | GHSA-g3hv-75wg-m249, GHSA-cf2h-pxjq-68xw, GHSA-c859-jr93-m5j4, GHSA-hqmv-qgp3-jx75, GHSA-3924-r96c-gp9w (via eslint, typescript-eslint; dev only) | 2026-12-24 | 2027-03-31 |
| web | cross-spawn | 7.1.2 | GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f (via eslint; dev only) | 2026-12-14 | 2027-03-31 |
| web | ws | 8.23.1 | GHSA-37g9-w4hg-h9qr (via pyodide's Node loader; never in the browser bundle) | 2026-12-14 | 2027-03-31 |
| deploy | ws | 8.23.1 | GHSA-37g9-w4hg-h9qr (via puppeteer-core and miniflare, which pin older 8.x; CI only) | 2026-12-14 | 2027-03-31 |

2026-12-14: the 2026-12-31 rows were refreshed rather than dropped: the direct
dependencies still resolve the vulnerable releases without the overrides. Every
forced version is the newest of its major past the 14-day rule.

2026-12-24: Lighthouse 13.8.0 no longer ships its error reporter, so deploy/ has no
minimatch or glob left; those two overrides and rows were removed.
