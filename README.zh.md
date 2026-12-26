<div align="center">
  <img src="icon.svg" width="72" height="72" alt="dsh-web-search-tavily 图标">

  # dsh-web-search-tavily

  **通过 [Tavily 搜索 API](https://tavily.com) 为 [DeepSeek Harness (dsh)](https://github.com/deepseek-ai/deepseek-harness) 提供网页搜索——一次普通的 REST 请求，替代一整次辅助模型调用。**

  [![npm version](https://img.shields.io/npm/v/@aiwayds/dsh-web-search-tavily.svg?label=npm)](https://www.npmjs.com/package/@aiwayds/dsh-web-search-tavily)
  [![requires dsh](https://img.shields.io/badge/dsh-%3E%3D0.3.0--rc.1-2A7BFF.svg)](https://github.com/deepseek-ai/deepseek-harness)

  [English](README.md) | [简体中文](README.zh.md)
</div>

<div align="center">
  <h3>觉得好用？<a href="https://github.com/fan56/dsh-web-search-tavily/stargazers">去 GitHub 点个 Star</a><br>关注作者的<a href="https://xhslink.cn/o/Qf1iWPJZiM">小红书主页</a></h3>
</div>

## 亮点

- **一次搜索 = 一次 REST 调用。** 自带的 DeepSeek 搜索每次搜索要花一整次辅助模型调用（`web_search_20250305` server tool）；Tavily 只回一个普通 HTTPS 请求——`basic` 深度 1 个 credit，不耗模型 token。
- **即插即用的 provider。** 以 `tavily` 之名注册进官方 `ctx.web` seam：模型照旧调用同一个 `web_search` 工具，引用格式、结果数上限、超时预算全部不变。变的只是 harness 够到网页的方式。
- **密钥留在宿主管理的存储里。** API key 存在 `~/.dsh/.credentials.yaml`（或启动环境）中，每次搜索时解析，绝不写进配置文件。配置里写明文 key 仅建议本地测试用。
- **报错报得清楚。** 缺 key、key 被拒（HTTP 401）、provider 故障、取消，各自抛独立的具名错误；`available()` 只做本地检查，不发网络请求。
- **配置可调。** 搜索深度（`basic` / `advanced` / `fast` / `ultra-fast`）、主题（`general` / `news` / `finance`）、结果数、Tavily 生成的答案摘要都可配置；结果数自动夹到 Tavily 的 20 条上限。
- **卸载干净。** `dsh plugin remove` 自动拆干净。插件不留任何磁盘状态，也不碰你的 API key。

## 安装

需要 dsh >= 0.3.0-rc.1（插件的 peer 范围钉在 dsh 0.3.0-rc 闭包上）和一个 Tavily API key（[有免费额度](https://tavily.com)）。

```sh
dsh plugin --profile <名字> add @aiwayds/dsh-web-search-tavily
```

装完重启 dsh。provider 会注册进来，但**尚未被选中**：Tavily 没有 key 无法服务搜索，所以与 anysearch 姊妹插件不同，本插件安装时不会抢占 `web_search` 默认位。

## 开启

| 步骤 | 做什么 |
|---|---|
| 1. 存密钥 | 把 `TAVILY_API_KEY: tvly-…` 写进 `~/.dsh/.credentials.yaml` 的 `refs:` 下——或在启动环境里 export |
| 2. 选中 provider | 在 patch 层（`cordis.patch.yml`）给 `web` 插件的配置加 `searchProvider: tavily` |
| 3. 验证 | `dsh --profile <名字> --dump-config \| grep -A3 'id: web$'` 显示 `searchProvider: tavily` |

这个 pin 让多 provider 场景变得确定。当 `tavily` 是唯一注册的搜索 provider 时，harness 不用 pin 也会选它；若自带的 DeepSeek 搜索也在注册表里，不 pin 就是歧义状态，必须写 `searchProvider: tavily`。

## 更多细节

- **完整配置表、密钥解析顺序、provider 选择规则、行为契约、排障与开发**——[English](docs/configuration.md) · [简体中文](docs/configuration.zh.md)

<div align="center">
  <h3>觉得好用？<a href="https://github.com/fan56/dsh-web-search-tavily/stargazers">去 GitHub 点个 Star</a><br>关注作者的<a href="https://xhslink.cn/o/Qf1iWPJZiM">小红书主页</a></h3>
</div>

---

本项目基于 [Apache 2.0-NC 许可证](./LICENSE) 发布（标识：LicenseRef-Apache-2.0-NC；NC 指 No Claude，不是 Non-Commercial）。该许可证为 source-available 许可，不是 OSI 认可的开源许可证。许可证文本取自 [try-works/apachenc](https://github.com/try-works/apachenc)，仅删去了其中可选的自动化代理提示段。Copyright 2026 fan56。
