<div align="center">
  <img src="icon.svg" width="72" height="72" alt="dsh-web-search-tavily icon">

  # dsh-web-search-tavily

  **Web search for [DeepSeek Harness (dsh)](https://github.com/deepseek-ai/deepseek-harness) through the [Tavily Search API](https://tavily.com) — a plain REST call instead of a full auxiliary model call.**

  [![npm version](https://img.shields.io/npm/v/@aiwayds/dsh-web-search-tavily.svg?label=npm)](https://www.npmjs.com/package/@aiwayds/dsh-web-search-tavily)
  [![requires dsh](https://img.shields.io/badge/dsh-%3E%3D0.3.0--rc.1-2A7BFF.svg)](https://github.com/deepseek-ai/deepseek-harness)

  [English](README.md) | [简体中文](README.zh.md)
</div>

<div align="center">
  <h3>Found it useful? <a href="https://github.com/fan56/dsh-web-search-tavily/stargazers">Give it a Star on GitHub</a><br>Follow the author on <a href="https://xhslink.cn/o/Qf1iWPJZiM">Xiaohongshu</a></h3>
</div>

## Highlights

- **One search = one REST call.** The shipped DeepSeek search spends a full auxiliary model call per search (the `web_search_20250305` server tool); Tavily answers a plain HTTPS request — 1 credit at `basic` depth, no model tokens.
- **Drop-in provider.** Registers as `tavily` with the official `ctx.web` seam: the model still calls the same `web_search` tool, with the same citation formatting, result bound and timeout budget. Only how the harness reaches the web changes.
- **Your key stays in host-owned storage.** The API key lives in `~/.dsh/.credentials.yaml` (or the launching environment), resolved per search, never written to config files. A literal config key is supported for local tests but discouraged.
- **Fail loud, not weird.** Missing key, rejected key (HTTP 401), provider errors and cancellation each surface as a distinct, named error; `available()` is a local check that never touches the network.
- **Tuned by config.** Search depth (`basic` / `advanced` / `fast` / `ultra-fast`), topic (`general` / `news` / `finance`), result count and Tavily's generated answer are all configurable; result counts clamp to Tavily's 20-result cap.
- **Clean uninstall.** `dsh plugin remove` splices everything out. The plugin keeps no on-disk state and never touches your API key.

## Install

Requires dsh >= 0.3.0-rc.1 (the plugin's peer range pins the dsh 0.3.0-rc closure) and a Tavily API key ([free tier available](https://tavily.com)).

```sh
dsh plugin --profile <name> add @aiwayds/dsh-web-search-tavily
```

Restart dsh after installing. The provider is registered but **not selected yet**: Tavily needs a key before it can serve a search, so — unlike the anysearch sibling plugin — this one never claims the `web_search` default on install.

## Turn it on

| Step | What to do |
|---|---|
| 1. Store the key | Put `TAVILY_API_KEY: tvly-…` under `refs:` in `~/.dsh/.credentials.yaml` — or export it in the launching environment |
| 2. Select the provider | Add `searchProvider: tavily` to the `web` plugin's config in a patch layer (`cordis.patch.yml`) |
| 3. Verify | `dsh --profile <name> --dump-config \| grep -A3 'id: web$'` shows `searchProvider: tavily` |

The pin is what makes multi-provider setups deterministic. When `tavily` is the only registered search provider, the harness picks it without a pin; with the shipped DeepSeek search also registered, an unpinned setup is ambiguous and needs `searchProvider: tavily`.

## More details

- **Full config table, credential resolution order, provider-selection rules, the behavior contract, troubleshooting and development** — [English](docs/configuration.md) · [简体中文](docs/configuration.zh.md)

<div align="center">
  <h3>Found it useful? <a href="https://github.com/fan56/dsh-web-search-tavily/stargazers">Give it a Star on GitHub</a><br>Follow the author on <a href="https://xhslink.cn/o/Qf1iWPJZiM">Xiaohongshu</a></h3>
</div>

---

Licensed under the [Apache 2.0-NC License](./LICENSE) (identifier: LicenseRef-Apache-2.0-NC; NC = No Claude, not Non-Commercial). Source-available, not OSI-approved open source. The license text comes from [try-works/apachenc](https://github.com/try-works/apachenc) with its optional automated-agent notice removed. Copyright 2026 fan56.
