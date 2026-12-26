# 配置与参考

`@aiwayds/dsh-web-search-tavily` 技术参考：全部配置项、密钥解析、provider 选择、行为契约、错误码、卸载、排障与开发。事实与远端 `main` 分支一致（核实于 2026-12-21）。

## 环境要求

- dsh >= 0.3.0-rc.1——对 `@deepseek-ai/dsh-web` / `@deepseek-ai/dsh-credentials` / `@deepseek-ai/dsh-launch-environment` 的 peer 范围是 `>=0.3.0-rc.1 <0.4.0`。更老的宿主上，插件行会被宿主的 peer 预检禁用。
- Node `^24.22.3 || >=26.13.1`（`package.json` 的 `engines`）。
- 一个 Tavily API key（`tvly-…`，[有免费额度](https://tavily.com)）。

## 插件配置

所有字段可选；通过 patch 层写到 `web-search-tavily` 插件条目上（bundle patch 的 `- insert` 创建该条目，见下方示例）。schema 在 `src/index.ts`；provider 在每次搜索开始时快照一次选项，单次搜索不会混用两代配置。改完 patch 层后重启 dsh。

| 字段 | 默认值 | 说明 |
|---|---|---|
| `apiKeyEnv` | `TAVILY_API_KEY` | 每次搜索时解析的凭证引用（schema role `credential-ref`） |
| `apiKey` | 未设置 | 明文 key——设置后优先于引用。schema role `secret`；仅建议本地测试用 |
| `baseURL` | `https://api.tavily.com` | 端点基址；自动追加 `/search`。环境变量回退（config 优先）：`TAVILY_BASE_URL` |
| `searchDepth` | `basic` | `basic` / `advanced`（2 credits）/ `fast` / `ultra-fast`——作为 API 的 `search_depth` 发送 |
| `topic` | `general` | `general` / `news` / `finance` |
| `maxResults` | `8` | 仅当请求未带结果数上限时使用；schema 范围 [1, 20]；自动夹到 Tavily 的 20 条硬上限 |
| `includeAnswer` | `true` | Tavily 生成的答案作为结果的 `content` |

## 密钥解析

每次搜索时解析，取第一个非空来源（`src/index.ts` 的 `resolveOptions` + `src/provider.ts` 的 `resolveApiKey`）：

1. 配置里的明文 `apiKey`（若设置）。
2. 凭证服务中 `apiKeyEnv` 引用名下的值（默认 `TAVILY_API_KEY`）——存放在 dsh 托管的凭证文档 `~/.dsh/.credentials.yaml`：
   ```yaml
   version: 1
   refs:
     TAVILY_API_KEY: tvly-xxxxxxxx
   ```
3. 启动环境中的 `TAVILY_API_KEY`——凭证 seam 缺席时的回退层。

缺 key 时搜索以 `WEB_PROVIDER_CREDENTIAL_MISSING` 失败，并指名引用名。卸载不会碰密钥——见[卸载](#卸载)。

## 选中 provider

provider 以 `tavily` 之名注册进 `ctx.web` seam。选择规则来自宿主 web seam 源码（`packages/web/web/src/index.ts`）：

- 配置了 `web.searchProvider` 时，配置值永远赢。加到 patch 层：
  ```yaml
  - id: web
    config:
      searchProvider: tavily
  ```
- 不 pin + 恰好一个可用 provider → 用它（没配 key 的 Tavily 不可用）。
- 不 pin + 多个可用 provider → 搜索以 `WEB_PROVIDER_AMBIGUOUS` 失败——seam 没有隐藏的优先级链。
- 不 pin + 没有可用 provider → `WEB_PROVIDER_UNAVAILABLE`。
- 启动环境里的 `$DSH_WEB_SEARCH_PROVIDER` 等价于 `searchProvider` 配置。

可选：彻底停用自带的 DeepSeek 搜索插件：

```yaml
- id: web-search-deepseek
  disabled: true
```

带插件配置的 patch 条目示例：

```yaml
- insert:
    - id: web-search-tavily
      name: '@aiwayds/dsh-web-search-tavily'
      config:
        searchDepth: advanced
        topic: news
```

验证合成后的配置树：

```sh
dsh --profile <名字> --dump-config | grep -A3 'id: web$'   # searchProvider: tavily
```

**回滚：** 删掉 patch 条目并重启。此后 `web_search` 按上文选择规则解析——若只剩自带的 DeepSeek 搜索在注册表里，harness 会自动选它；刚卸载本插件的话，记得把 `searchProvider: tavily` 一并删掉，别 pin 在一个已不存在的 provider 上。

## 行为

- 映射：`results[].content` → 可移植的 `snippet`；Tavily 的 `answer` → 结果的 `content`；Tavily 响应不带发布日期，`publishedAt` 永不设置；没有 URL 的条目被丢弃；`truncated` 恒为 `false`（最终截断由 web 服务负责）。
- 请求形态：`POST {baseURL}/search`，`Authorization: Bearer <key>`，JSON body 带 `query`、`search_depth`、`topic`、`max_results`（夹到 [1, 20]）与 `include_answer`。HTTP 重定向被拒绝（`redirect: 'error'`），按 provider 错误抛出。
- seam 契约：取消 → `WEB_ABORTED`；缺 key → `WEB_PROVIDER_CREDENTIAL_MISSING`（指名引用）；provider 故障 → `WEB_PROVIDER_ERROR` 并带上 Tavily 自己的错误详情；key 被拒时消息为 `Tavily rejected the API key (HTTP 401)`。
- `available()` 只做本地检查（凭证来源存在、baseURL 可解析）——不发任何网络请求。
- 工具侧的 `searchMaxResults` 上限在 provider 的夹取之外继续生效（宿主 tool-web）。

## 卸载

```sh
dsh plugin --profile <名字> remove @aiwayds/dsh-web-search-tavily
```

宿主自动清理安装：从 profile 的 `package.json` 拆掉 bundles 条目、移除依赖、patch 层随包一起消失。

插件不留任何磁盘状态。Tavily API key 存在宿主管理的存储里——`~/.dsh/.credentials.yaml` 的 `TAVILY_API_KEY` 引用或启动环境——卸载不会碰它；不想要了就手动删。加过 `searchProvider: tavily` patch 条目的话也一并删掉。

## 排障

| 症状 | 含义 / 处理 |
|---|---|
| `WEB_PROVIDER_CREDENTIAL_MISSING` 并指名 `TAVILY_API_KEY` | 凭证文档、环境、配置里都没解析到 key——存一个（见[密钥解析](#密钥解析)） |
| `Tavily rejected the API key (HTTP 401)` | key 无效或已吊销——更新 `~/.dsh/.credentials.yaml` 里的引用 |
| `WEB_PROVIDER_AMBIGUOUS` | 注册了多个搜索 provider 且没 pin——设置 `searchProvider: tavily` |
| `WEB_PROVIDER_UNAVAILABLE` | 没有可用 provider——检查 key 来源，以及 `baseURL` 能否解析为 URL |
| `WEB_PROVIDER_ERROR` 且带 Tavily 详情 | Tavily 侧错误原样透出（配额、credits、深度不合法…）——消息里带 Tavily 自己的 `detail` |
| `Tavily search aborted` | `WEB_ABORTED`——调用方取消了搜索，不是 provider 故障 |

## 开发

```sh
npm install
npm run check   # tsc --noEmit
npm test        # build + node --test（14 个测试）+ 打包升级回归
npm run smoke   # 在临时 dsh profile 里启动打包后的插件
```

改完 `src/` 后跑 `npm run build` 并重启 dsh——插件从 `lib/` 加载。单测覆盖响应映射、可用性、请求形态，以及用 mock `fetch` 的 HTTP/取消/凭证错误分支。

## 边界

- 本插件是纯搜索 provider：无设置页、无斜杠命令、无 UI。一切配置走 patch 层；插件只注册进 `web` seam，从不拥有它。
- 自带 DeepSeek 搜索的每次搜索成本（"一整次辅助模型调用"）与 `web_search_20250305` server tool 是宿主自己的文档行为（`packages/web/web-search-deepseek`）；Tavily 的 credit 成本（`basic` 1 个、`advanced` 2 个）出自本仓源码注释。
- `@deepseek-ai/*` 包刻意作为 peer 依赖：必须解析到 profile 的唯一共享 dsh 闭包。写进 `dependencies` 会装出第二个 cordis 实例并让 loader 崩溃（这也是每个 peer 都标 optional 的原因——恰好钉死的副本遮蔽闭包时，宿主预检会禁用插件行）。

---

本项目基于 [Apache 2.0-NC 许可证](../LICENSE) 发布（标识：LicenseRef-Apache-2.0-NC；NC 指 No Claude，不是 Non-Commercial）。该许可证为 source-available 许可，不是 OSI 认可的开源许可证。许可证文本取自 [try-works/apachenc](https://github.com/try-works/apachenc)，仅删去了其中可选的自动化代理提示段。Copyright 2026 fan56。
