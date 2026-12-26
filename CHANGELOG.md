# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

### Added
- **npm packaged upgrade regression test.** `test/packaged-upgrade.test.mjs` installs the published 0.7.0 baseline in a scratch consumer, packs the repo, then upgrades that consumer to the tarball and asserts the package carries no `preinstall`/`install`/`postinstall` hook, still ships its bundle patch and entry, and leaves the consumer tree untouched — the pnpm 11 `strictDepBuilds` / `ERR_PNPM_IGNORED_BUILDS` class (see dsh-subagent-registry#10). No product change.

### Changed
- **0.2.2-rc.2 wave**: devDeps `@deepseek-ai/*` pins `0.2.2-rc.1` → `0.2.2-rc.2` (`dsh-web` / `dsh-credentials` / `dsh-launch-environment` / `dsh-llm`), package-lock.json re-resolved on registry.npmjs.org. Peer floors unchanged (pre-flight `includePrerelease` already matches 0.2.2-rc.2); CI host resolution is already newest-of(latest,next) with the prerelease-aware compare (release.yml has no host step).
- **New devDep `@deepseek-ai/dsh-error` `0.2.2-rc.2`** — the rc.2 closure's first release of this package; `dsh-web@0.2.2-rc.2`'s `WebError` extends `HarnessError`, which now lives there (re-exported through `dsh-llm`). With the package absent from the dev tree, TS could not resolve the base class signature and every `new WebError(message, code, …)` call site failed `tsc` with TS2554 "Expected 0 arguments". Dev-only, pinned to the closure version per the dev-pin-rides-the-closure precedent. No source change. Verified against the rc.2 dev tree: build/typecheck clean, 14 pass / 0 fail, boot smoke PASS under dsh `0.2.2-rc.2`.
- Switch license from MIT to Apache 2.0-NC (source-available, No Claude exclusion; see LICENSE).

## 0.7.2 (2026-12-15)

### Changed
- **0.3.0-rc.2 wave**: devDependencies exact pins `0.3.0-rc.1` -> `0.3.0-rc.2`; peer ranges unchanged; CI/release host pins and canary PIN moved to `0.3.0-rc.2`; lockfile regenerated from origin/main for the rc.2 closure. Zero runtime/code changes.


## 0.7.0 (2026-11-06)

### Changed
- **0.2.2-rc.1 wave**: devDeps `@deepseek-ai/*` pins `0.2.1-rc.5` → `0.2.2-rc.1` (`dsh-web` / `dsh-credentials` / `dsh-launch-environment`), `@deepseek-ai/cordis` `4.0.5` → `4.1.0` (the 0.2.2-rc.1 packages peer-require `cordis ~4.1.0` — the old pin made `npm` resolution fail ERESOLVE; resolved by the "dev pin follows the host closure" precedent), package-lock.json advanced against registry.npmjs.org. A repo `.npmrc` with `legacy-peer-deps=true` joins per the same precedent, so plain `npm install` no longer auto-installs the closure peers (e.g. `dsh-web`'s `dsh-llm` peer) from the stable tower over the linked closure. the exact-pinned schemastery devDep follows `3.18.5` → `3.19.0` (the rc.1 closure members already nest schemastery 3.19.0 — `dsh-web`'s own dependency — so the family exact pins unify on 3.19.0 and npm dedupes the nested copy out of the tree; the rc.1 peers of these three packages name no schemastery range). Peer floors unchanged (pre-flight `includePrerelease` already matches 0.2.2-rc.1); CI host resolution is already newest-of(latest,next) with the prerelease-aware compare (release.yml has no host step); verified against a scratch 0.2.2-rc.1 closure (the CI install shape): typecheck clean, 14 pass / 0 fail, boot smoke pass.
- **0.2.1-rc.2 wave**: devDeps `@deepseek-ai/*` pins `0.2.0-rc.2` → `0.2.1-rc.2`, `@deepseek-ai/cordis` `4.0.4` → `4.0.5` and `@deepseek-ai/schemastery` `3.18.4` → `3.18.5` (the 0.2.1-rc.2 packages peer-require `cordis ~4.0.5` — the old pins made `npm` resolution fail ERESOLVE — and the host closure ships 4.0.5/3.18.5), package-lock.json advanced against registry.npmjs.org; peer floors unchanged (pre-flight `includePrerelease` already matches 0.2.1-rc.2); CI closure tower restored to newest-of(latest,next) with a prerelease-aware compare (10-17 pin undone); verified against a 0.2.1-rc.2 closure: typecheck clean, 14/0 tests, boot smoke pass.
- **Raise dsh host floor to 0.2.0-rc.2** (peer floors on `dsh-web` / `dsh-credentials` / `dsh-launch-environment`; devDependencies pinned to `0.2.0-rc.2` exactly; lockfile regenerated against registry.npmjs.org; README updated). cordis 4.0.4 / schemastery 3.18.4 pins unchanged. Zero source changes — 0.2.0 is a digestion wave (tests 14 pass / 0 fail).
- **dsh support floor raised to `>= 0.1.7-rc.1`** (peer floors on `dsh-web` / `dsh-credentials` / `dsh-launch-environment`; devDependencies pinned to `0.1.7-rc.1` exactly; README updated). The dev closure rides the 0.1.7-rc.1 line, whose peers force cordis 4.0.4 / schemastery 3.18.4 in devDependencies (peer ranges unchanged). No source changes were needed — typecheck and the full test suite pass against the new closure.
- **Plugin Manager metadata.** Added `icon.svg` and `locale/{en,zh}.json` (`meta.title`/`meta.description` per the official `readPluginMeta` contract); `package.json` now declares the `icon` and ships both in the tarball.

## 0.6.1 (2026-10-26)

### Fixed
- Every `@deepseek-ai` peer is now optional (`peerDependenciesMeta.optional: true`) — npm-class profile installs auto-resolve hard peers from the stable tower, and those exact-pinned copies shadow the host closure so the host pre-flight gate disables the plugin rows (the 10-26 cron 0.6.0 failure class, first seen 10-19). Surfaced by the new peer-meta audit in fan56/dsh-subagent-registry's weekly `e2e install`. No code change.

## [0.4.0] - 2026-09-11

### Changed
- **dsh support floor raised to `>= 0.1.5-rc.2`** (peer floors on `dsh-web` / `dsh-credentials` / `dsh-launch-environment`; READMEs updated). The dev closure rides the 0.1.5-rc.2 line.
- Release: the publish-verify loop polls `npm view` for ~2 min instead of 30s — packument propagation measured ~50s on dsh-dcp v0.11.0 outran the old window and falsely failed a landed publish.

## [0.3.1] - 2026-09-05

### Changed
- Clean-uninstall story, documented and tested: the README gains an Uninstall section (the removal command, the host auto-clean, the no-on-disk-state statement, and the note that the host-owned `TAVILY_API_KEY` credential in `~/.dsh/.credentials.yaml`/env survives uninstall — clean it up there if unwanted), and the boot smoke gains an uninstall leg: after the boot proof it runs `dsh plugin --profile smoke remove` against the scratch profile and asserts the second `--dump-config` no longer contains the plugin entry — removal must reconcile the composed tree back to stock.

## [0.3.0] - 2026-09-03

### Changed
- CI retires the alpha line: the dsh CLI is installed from the rolling rc/stable line — the newest of the `latest`/`next` dist-tags, resolved at runtime (never hand-pinned, never alpha)
- deps: peer floors move to `>=0.1.2-rc.1` and devDependencies pin `0.1.2-rc.1` exactly (cordis/schemastery unchanged)
- README announces RC/stable-only support: the alpha line is no longer supported
- **BREAKING — dsh host floor `>= 0.1.2-alpha.3`, rc-line support dropped**: all `@deepseek-ai` pins move to the 0.1.2-alpha.3 host closure (peers cordis ^4.0.2, schemastery ^3.18.2, dsh-web / dsh-credentials / dsh-launch-environment >=0.1.2-alpha.3; devDependencies exact). No source changes were needed — every import (`credentialRef`, `CredentialRef`, `WebError`, the `WebSearchProvider` surface) is unchanged in alpha.3, proven by typecheck against the closure.

### Added
- Boot smoke (`npm run smoke`, `scripts/smoke-boot.mjs`): mounts the packed plugin into a scratch dsh profile and boots it with the real dsh CLI; CI installs the host from the rolling rc/stable line (newest of the `latest`/`next` dist-tags), links the closure types, and gains a daily schedule

## [0.1.2] - 2026-08-29

### Changed
- npm metadata-only release: add keywords (dsh, dsh-plugin, deepseek-harness, web-search, search, tavily) for registry discoverability; no code changes
