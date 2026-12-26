# Configuration and reference

Technical reference for `@aiwayds/dsh-web-search-tavily`: every config key, credential resolution, provider selection, the behavior contract, error codes, uninstall, troubleshooting and development. Facts match the remote `main` branch (verified 2026-12-21).

## Requirements

- dsh >= 0.3.0-rc.1 — the peer range on `@deepseek-ai/dsh-web` / `@deepseek-ai/dsh-credentials` / `@deepseek-ai/dsh-launch-environment` is `>=0.3.0-rc.1 <0.4.0`. On an older host the plugin row is gated off by the host's peer pre-flight.
- Node `^24.22.3 || >=26.13.1` (`package.json` `engines`).
- A Tavily API key (`tvly-…`, [free tier available](https://tavily.com)).

## Plugin config

All fields optional; set through a patch layer on the `web-search-tavily` plugin entry (the bundle patch `- insert` creates it — see the example below). The schema lives in `src/index.ts`; the provider snapshots its options at the start of each search, so one search never mixes two config generations. Restart dsh after changing the patch layer.

| Field | Default | Notes |
|---|---|---|
| `apiKeyEnv` | `TAVILY_API_KEY` | Credential reference resolved per search (schema role `credential-ref`) |
| `apiKey` | unset | Literal key — wins over the reference when set. Schema role `secret`; supported for local tests, discouraged everywhere else |
| `baseURL` | `https://api.tavily.com` | Endpoint base; `/search` is appended. Env fallback (config wins): `TAVILY_BASE_URL` |
| `searchDepth` | `basic` | `basic` / `advanced` (2 credits) / `fast` / `ultra-fast` — sent as the API's `search_depth` |
| `topic` | `general` | `general` / `news` / `finance` |
| `maxResults` | `8` | Used only when the request carries no bound; schema range [1, 20]; clamped to Tavily's hard cap of 20 |
| `includeAnswer` | `true` | Tavily's generated answer becomes the result's `content` |

## Credential resolution

Resolved per search, first non-empty source wins (`src/index.ts` `resolveOptions` + `src/provider.ts` `resolveApiKey`):

1. Literal `apiKey` config, when set.
2. The credentials service under the `apiKeyEnv` ref (default `TAVILY_API_KEY`) — stored in dsh's managed credentials document `~/.dsh/.credentials.yaml`:
   ```yaml
   version: 1
   refs:
     TAVILY_API_KEY: tvly-xxxxxxxx
   ```
3. `TAVILY_API_KEY` in the launching environment — the fallback plane when the credentials seam is absent.

A missing key fails the search as `WEB_PROVIDER_CREDENTIAL_MISSING`, naming the ref. Uninstall never touches the key — see [Uninstall](#uninstall).

## Selecting the provider

The provider registers with id `tavily` into the `ctx.web` seam. Selection rules come from the host's web seam (`packages/web/web/src/index.ts`):

- A configured `web.searchProvider` always wins. Add it to a patch layer:
  ```yaml
  - id: web
    config:
      searchProvider: tavily
  ```
- No pin + exactly one usable provider → that provider is used (a keyless Tavily is not usable).
- No pin + multiple usable providers → searches fail `WEB_PROVIDER_AMBIGUOUS` — the seam has no hidden priority chain.
- No pin + no usable provider → `WEB_PROVIDER_UNAVAILABLE`.
- `$DSH_WEB_SEARCH_PROVIDER` in the launching environment is equivalent to the `searchProvider` config.

Optionally retire the shipped DeepSeek search plugin entirely:

```yaml
- id: web-search-deepseek
  disabled: true
```

Example patch entry with plugin config:

```yaml
- insert:
    - id: web-search-tavily
      name: '@aiwayds/dsh-web-search-tavily'
      config:
        searchDepth: advanced
        topic: news
```

Verify the composed tree:

```sh
dsh --profile <name> --dump-config | grep -A3 'id: web$'   # searchProvider: tavily
```

**Rollback:** delete the patch entries and restart. `web_search` then resolves per the selection rules above — with only the shipped DeepSeek search registered, the harness picks it automatically; remove `searchProvider: tavily` so it is not pinned at a provider you just uninstalled.

## Behavior

- Mapping: `results[].content` → the portable `snippet`; Tavily's `answer` → the result's `content`; the Tavily response carries no publication dates, so `publishedAt` is never set; entries without a URL are dropped; `truncated` is always `false` (the web service owns final truncation).
- Request shape: `POST {baseURL}/search` with `Authorization: Bearer <key>`, JSON body carrying `query`, `search_depth`, `topic`, `max_results` (clamped to [1, 20]) and `include_answer`. HTTP redirects are rejected (`redirect: 'error'`) and surface as provider errors.
- Seam contract: cancellation → `WEB_ABORTED`; missing key → `WEB_PROVIDER_CREDENTIAL_MISSING` (names the ref); provider failures → `WEB_PROVIDER_ERROR` with Tavily's own error detail; a rejected key reads `Tavily rejected the API key (HTTP 401)`.
- `available()` is a local check only (credential source present, base URL parseable) — it never makes network calls.
- The tool's own `searchMaxResults` bound applies on top of the provider's clamp (host tool-web).

## Uninstall

```sh
dsh plugin --profile <name> remove @aiwayds/dsh-web-search-tavily
```

The host auto-cleans the install: the bundles entry is spliced out of the profile's `package.json`, the dependency is removed, and the plugin's patch layer drops with the package.

The plugin keeps no on-disk state. Your Tavily API key lives in host-owned storage — the `TAVILY_API_KEY` ref in `~/.dsh/.credentials.yaml` or the launching environment — and uninstall never touches it; remove it by hand if you no longer want it. Also remove the `searchProvider: tavily` patch entry if you added one.

## Troubleshooting

| Symptom | Meaning / fix |
|---|---|
| `WEB_PROVIDER_CREDENTIAL_MISSING` naming `TAVILY_API_KEY` | No key resolved from credentials doc, environment or config — store one (see [Credential resolution](#credential-resolution)) |
| `Tavily rejected the API key (HTTP 401)` | Key invalid or revoked — refresh the ref in `~/.dsh/.credentials.yaml` |
| `WEB_PROVIDER_AMBIGUOUS` | Multiple search providers registered and no pin — set `searchProvider: tavily` |
| `WEB_PROVIDER_UNAVAILABLE` | No usable provider — check the key source and that `baseURL` parses as a URL |
| `WEB_PROVIDER_ERROR` with Tavily's detail | Tavily-side error surfaced verbatim (quota, credits, bad depth…) — the message carries Tavily's own `detail` |
| `Tavily search aborted` | `WEB_ABORTED` — the caller cancelled the search, not a provider failure |

## Development

```sh
npm install
npm run check   # tsc --noEmit
npm test        # build + node --test (14 tests) + the packaged-upgrade regression
npm run smoke   # boots the packed plugin in a scratch dsh profile
```

After editing `src/`, run `npm run build` and restart dsh — the plugin loads from `lib/`. Unit tests cover response mapping, availability, the request shape, and the HTTP/abort/credential error branches with mocked `fetch`.

## Boundaries

- This plugin is a pure search provider: no settings page, no slash commands, no UI. Everything is configured through patch layers; the plugin registers into the `web` seam and never owns it.
- The per-search cost of the shipped DeepSeek search ("a full auxiliary model call") and the `web_search_20250305` server tool are the host's own documented behavior (`packages/web/web-search-deepseek`); Tavily credit costs (1 at `basic`, 2 at `advanced`) are noted in this repo's source comments.
- `@deepseek-ai/*` packages are peer dependencies by design: they must resolve to the profile's single shared dsh closure. Putting them in `dependencies` installs a second cordis instance and crashes the loader (that is also why every peer is marked optional — exact-pinned copies shadowing the closure would get the plugin row disabled by the host pre-flight).

---

Licensed under the [Apache 2.0-NC License](../LICENSE) (identifier: LicenseRef-Apache-2.0-NC; NC = No Claude, not Non-Commercial). Source-available, not OSI-approved open source. The license text comes from [try-works/apachenc](https://github.com/try-works/apachenc) with its optional automated-agent notice removed. Copyright 2026 fan56.
