# 教程更新线索

采集时间 2026-11-30 14:17 UTC。版本与日常线索使用近 72 小时窗口。README 单独核对安装与版本段落。

以下按通用主题汇总只读待审阅素材，不依赖课程数量，也不会生成或改写教程。仅关联 guides/ 下实际存在且文件名或内容命中关键词的 Markdown；无匹配时仅保留主题线索。社区反馈仅代表报告者遇到的情况。

## 地区、支付与订阅

关联教程 · [02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [Leaked Gemini API Key Could Lead to Entire Google Account Suspension](<https://x.com/edandersen/status/2127012038471987306>) · X · @edandersen · 2026-11-29 · 命中 Payments

编辑核查 · 核对服务地区、付款入口及续费条件；涉及账户的反馈先找厂商依据。

## 安装与认证

关联教程 · [01-lesson-f7b9543273b0](<../guides/01-lesson-f7b9543273b0.md>)、[02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [Codex 官方 README](https://raw.githubusercontent.com/openai/codex/main/README.md) · 安装与版本段落同上次成功采集一致。
  - 摘录 · `curl -fsSL https://chatgpt.com/codex/install.sh | sh`
  - 摘录 · `npm install -g @openai/codex`
  - 摘录 · `brew install --cask codex`
<!-- codex-readme-sha256: 7baf50df44354c4564f2873757181b6bd4b97760684256c4336cd3288167ecf3 -->

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功 · 无符合条件的条目


- [nullfar](<https://www.producthunt.com/products/nullfar>) · Product Hunt · 2026-11-29 · 命中 setup
- [issue: Native Codex chat stops when a subagent completes](<https://github.com/open-webui/open-webui/issues/35226>) · GitHub · open-webui/open-webui · 2026-11-29 · 命中 Installation
- [Task resume can start without its conversation history](<https://github.com/cline/cline/issues/15911>) · GitHub · cline/cline · 2026-11-29 · 命中 installed
- [Qdrant: delete\_by\_metadata\_field ignores group\_id and can delete points from other datasets sharing the collection](<https://github.com/langgenius/dify/issues/47427>) · GitHub · langgenius/dify · 2026-11-29 · 命中 setup
- [perf: the Evaluations leaderboard and the @ model menus download every model image at once](<https://github.com/open-webui/open-webui/issues/35213>) · GitHub · open-webui/open-webui · 2026-11-29 · 命中 Installation

编辑核查 · 核对各工具的安装命令、认证入口与 WSL 排障步骤；版本号变化本身不代表安装命令失效。

## 实战、沙盒与批处理

关联教程 · [04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功 · 无符合条件的条目


**[anthropics/claude-code 官方发布](https://github.com/anthropics/claude-code/releases.atom)** · 成功 · 无符合条件的条目


**[cline/cline 官方发布](https://github.com/cline/cline/releases.atom)** · 成功 · 无符合条件的条目


**[OpenHands/OpenHands 官方发布](https://github.com/OpenHands/OpenHands/releases.atom)** · 成功

- [OpenHands/OpenHands · v1.47.0](<https://github.com/OpenHands/OpenHands/releases/tag/v1.47.0>) · 订阅更新时间 2026-11-29 21:56 UTC。1.47.0 (2026-11-29) What's Changed Features feat(sidebar): swipe right from the chat edge to open the mobile drawer by @ErOr-0 in #19990 Bug Fixes fix(canvas): isolate corrupted…

- [issue: Native Codex chat stops when a subagent completes](<https://github.com/open-webui/open-webui/issues/35226>) · GitHub · open-webui/open-webui · 2026-11-29 · 命中 Codex
- [.clineignore guard hook misses MCP/plugin tools and @ mentions, a failing PreToolUse hook lets calls through, and scheduled runs override auto-approval silently](<https://github.com/cline/cline/issues/15901>) · GitHub · cline/cline · 2026-11-29 · 命中 approval

编辑核查 · 核对沙盒、审批、审查及自动执行示例；区分各工具的适用条件与行为差异。
