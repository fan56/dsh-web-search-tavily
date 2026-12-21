### Found it useful? [Give it a Star on GitHub](https://github.com/fan56/dsh-web-search-tavily/stargazers) · Follow the author on [Xiaohongshu](https://xhslink.cn/o/Qf1iWPJZiM)

![Example feature preview](preview.svg)

Web search for dsh through the Tavily Search API — one plain REST call per search instead of a full auxiliary model call.

## Highlights

- **One search = one REST call.** 1 credit at `basic` depth, no model tokens; the shipped DeepSeek search spends a full auxiliary model call per search.
- **Drop-in provider.** Registers as `tavily` with the official `ctx.web` seam — the model keeps calling the same `web_search` tool with the same citations, result bound and timeout budget.
- **Key stays in host-owned storage.** Resolved per search from `~/.dsh/.credentials.yaml` or the launching environment; never written to config files.
- **Fail loud, not weird.** Missing key, rejected key (HTTP 401), provider errors and cancellation each surface as a distinct, named error; `available()` never touches the network.
- **Tuned by config.** Search depth (`basic` / `advanced` / `fast` / `ultra-fast`), topic (`general` / `news` / `finance`), result count and Tavily's generated answer.
- **Clean uninstall.** No on-disk state; your API key survives uninstall untouched.

## Install

Requires dsh >= 0.3.0-rc.1 and a Tavily API key (free tier available). One command:

```bash
dsh plugin --profile <name> add @aiwayds/dsh-web-search-tavily
```

Restart dsh after installing. The provider registers immediately but is not selected until a key is stored.

## Turn it on

| Step | What to do |
|---|---|
| Store the key | `TAVILY_API_KEY: tvly-…` under `refs:` in `~/.dsh/.credentials.yaml` — or export it in the launching environment |
| Select the provider | Add `searchProvider: tavily` to the `web` plugin's config in a patch layer (`cordis.patch.yml`) |
| Verify | `dsh --profile <name> --dump-config` shows `searchProvider: tavily` under the web plugin |

Search depth, topic, result count and the generated answer are configurable — the full table lives in the [configuration reference](https://github.com/fan56/dsh-web-search-tavily/blob/main/docs/configuration.md).
