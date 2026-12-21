### 觉得好用？[去 GitHub 点个 Star](https://github.com/fan56/dsh-web-search-tavily/stargazers) · 关注作者的[小红书主页](https://xhslink.cn/o/Qf1iWPJZiM)

![功能预览](preview.zh.svg)

通过 Tavily 搜索 API 为 dsh 提供网页搜索——一次搜索一个普通 REST 请求，替代一整次辅助模型调用。

## 亮点

- **一次搜索 = 一次 REST 调用。** `basic` 深度 1 个 credit，不耗模型 token；自带的 DeepSeek 搜索每次搜索要花一整次辅助模型调用。
- **即插即用。** 以 `tavily` 之名注册进官方 `ctx.web` seam——模型照旧调用同一个 `web_search` 工具，引用格式、结果数上限、超时预算全部不变。
- **密钥留在宿主管理的存储里。** 每次搜索时从 `~/.dsh/.credentials.yaml` 或启动环境解析；绝不写进配置文件。
- **报错报得清楚。** 缺 key、key 被拒（HTTP 401）、provider 故障、取消，各自抛独立的具名错误；`available()` 不发网络请求。
- **配置可调。** 搜索深度（`basic` / `advanced` / `fast` / `ultra-fast`）、主题（`general` / `news` / `finance`）、结果数、Tavily 生成的答案。
- **卸载干净。** 不留任何磁盘状态；卸载不碰你的 API key。

## 安装

需要 dsh >= 0.3.0-rc.1 和一个 Tavily API key（有免费额度）。一条命令：

```bash
dsh plugin --profile <名字> add @aiwayds/dsh-web-search-tavily
```

装完重启 dsh。provider 立即注册，但存好 key 之前不会被选中。

## 开启

| 步骤 | 做什么 |
|---|---|
| 存密钥 | 把 `TAVILY_API_KEY: tvly-…` 写进 `~/.dsh/.credentials.yaml` 的 `refs:` 下——或在启动环境里 export |
| 选中 provider | 在 patch 层（`cordis.patch.yml`）给 `web` 插件的配置加 `searchProvider: tavily` |
| 验证 | `dsh --profile <名字> --dump-config` 在 web 插件下显示 `searchProvider: tavily` |

搜索深度、主题、结果数、生成的答案都可配置——完整配置表见[配置参考](https://github.com/fan56/dsh-web-search-tavily/blob/main/docs/configuration.zh.md)。
