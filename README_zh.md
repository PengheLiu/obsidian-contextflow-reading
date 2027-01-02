# ContextFlow Reading（笺流阅读回顾）

[English](./README.md) | 简体中文

在 Obsidian 内直接回顾你用 [ContextFlow 笺流](https://pengheliu.github.io/ContextFlow/) 收集的网页高亮、原位批注与 AI 解释——支持一键精准跳回浏览器原文句段，并在每天自动浮现值得回看的旧阅读笔记。

完整支持 **桌面端（macOS、Windows、Linux）** 与 **移动端（iOS、Android）**，无需云账号、无外部服务器、零遥测。

## 核心功能

- **今日阅读回响（Daily Reading Flashbacks）**：按日历天确定性浮现高价值阅读记录（当天结果稳定、次日自动换新），优先展示你写过批注或保存过 AI 解释的段落。
- **一键精准回跳网页原文**：每条高亮与批注自动生成浏览器文本片段锚点链接（`#:~:text=...`），点击 **Jump to web passage ↗** 即可在 Chrome、Edge、Arc、Brave、Safari 或 Firefox 中打开原网页并直接滚动定位到高亮句段。
- **可即时筛选的阅读库**：在 Obsidian 右侧栏按标题、高亮原文、个人批注或 AI 解释即时检索所有由 ContextFlow 笺流同步的网页阅读笔记。
- **命令面板模糊速搜**：通过命令面板运行 **Open annotated web article**，快速跳转至任意一篇已同步的网页精读笔记。
- **一键插入今日回响到日记**：运行 **Insert today's reading flashback into active note**，在当前光标处插入带双链 `[[wikilink]]` 与原文回跳链接的引用块（Callout）。
- **实时监听同步刷新**：当浏览器扩展向配置目录写入或增量更新批注时，Obsidian 阅读工作台自动刷新。

## 两步开始使用（v2.0+ 免装桌面端即可实时同步）

1. 在 [Chrome 应用商店](https://chromewebstore.google.com/detail/contextflow/aemncphfnlpbhlddifhohpgegejjejfm) 或 [Microsoft Edge Add-ons 商店（国内免梯子直装）](https://microsoftedge.microsoft.com/addons/detail/ccfceamocjajbcjaaghhkelkhimhgfnb) 安装免费开源的 **ContextFlow 笺流** 浏览器扩展（支持 Chrome / Edge / Arc / Brave），也可以先在[在线互动沙盒](https://pengheliu.github.io/ContextFlow/try.html)零安装体验。
2. 在扩展设置页直接通过浏览器文件夹授权绑定你的 Obsidian 本地笔记库目录（默认子目录为 `ContextFlow/`）——**无需安装桌面端**即可开启单文件持续增量同步与离线 **Vault Radar** 旧笔记自动共鸣；也支持通过 `obsidian://new` / Markdown 导出写入，或按需选配桌面端解锁本地 Claude Code / Codex 等 CLI Agent。

## 可用命令

- **Open reading dashboard**：在右侧栏打开或聚焦 ContextFlow 阅读回顾面板。
- **Open annotated web article**：打开模糊搜索弹窗，快速定位任意已批注网页笔记。
- **Insert today's reading flashback into active note**：在当前笔记光标位置插入今日精选阅读回响。

## 设置项

- **Reading notes folder**：扫描 ContextFlow 笔记的库内目录（默认为 `ContextFlow`；留空则扫描整个笔记库）。
- **Daily flashback count**：每日展示的阅读回响条数（范围 1–10，默认 3）。

## 支持的 Markdown 笔记格式

原生兼容 ContextFlow 笺流生成的中文与英文 Markdown 笔记，包括：

- 单文件增量同步生成的笔记：包含 `<!-- cf:art ... -->` / `<!-- cf:article ... -->` 标记及 YAML Frontmatter（`url:` 或 `source:`）。
- 直接导出的 Markdown 与 `obsidian://new` 笔记：包含来源链接（`> 来源：<https://...>` 或 `> Source: <https://...>`）及 ContextFlow 标题（`## 高亮` / `## Highlights`、`## 批注` / `## Annotations`、`## 解释` / `## Explanations`、`## 速览` / `## Overview` / `## Summaries`、`## 翻译` / `## Translations`）。

你在同步笔记中手工补充的个人章节会被完整保留，绝不覆盖。

## 隐私与本地优先设计

- 仅通过 Obsidian 原生 Vault API 读取你笔记库内的 Markdown 文件。
- 零网络请求、零云端上传、零遥测埋点。
- 外部原网页链接仅在你主动点击时打开，并严格校验 `http://` 与 `https://` 协议。

## 本地开发

```bash
npm install
npm test
npm run typecheck
npm run build
```

## 开源协议

MIT License — 详见 [LICENSE](./LICENSE)。
