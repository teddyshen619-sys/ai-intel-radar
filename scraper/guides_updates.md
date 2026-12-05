# 教程更新线索

采集时间 2026-12-05 13:57 UTC。版本与日常线索使用近 72 小时窗口。README 单独核对安装与版本段落。

以下按通用主题汇总只读待审阅素材，不依赖课程数量，也不会生成或改写教程。仅关联 guides/ 下实际存在且文件名或内容命中关键词的 Markdown；无匹配时仅保留主题线索。社区反馈仅代表报告者遇到的情况。

本轮部分来源降级 · Import AI（降级 · https://importai.substack.com/feed：HTTP Error 403: Forbidden）

## 地区、支付与订阅

关联教程 · [02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [OpenAI’s annualized revenue reportedly hovers at $50B](<https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/>) · TechCrunch AI · 2026-12-05 · 命中 billing
- [Connect tools to your Site \| Getting Started with ChatGPT Sites · Ep. 3](<https://www.youtube.com/watch?v=Y0TCFh57s2A>) · YouTube · OpenAI · 2026-12-04 · 命中 payments
- [Add AI to your Site \| Getting Started with ChatGPT Sites · Ep. 4](<https://www.youtube.com/watch?v=7WAElql7uJM>) · YouTube · OpenAI · 2026-12-04 · 命中 billing
- [Google rolling out free access to Gemini Tasks around the world](<https://9to5google.com/2026/12/02/gemini-tasks-free-world/>) · 9to5Google · 2026-12-02 · 命中 countries

编辑核查 · 核对服务地区、付款入口及续费条件；涉及账户的反馈先找厂商依据。

## 安装与认证

关联教程 · [01-lesson-f7b9543273b0](<../guides/01-lesson-f7b9543273b0.md>)、[02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [Codex 官方 README](https://raw.githubusercontent.com/openai/codex/main/README.md) · 安装与版本段落同上次成功采集一致。
  - 摘录 · `curl -fsSL https://chatgpt.com/codex/install.sh | sh`
  - 摘录 · `npm install -g @openai/codex`
  - 摘录 · `brew install --cask codex`
<!-- codex-readme-sha256: 7baf50df44354c4564f2873757181b6bd4b97760684256c4336cd3288167ecf3 -->

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功 · 无符合条件的条目


- [\[Bug\] Fresh pip install openhands-ai is broken out of the box: import openhands.sdk crashes with No module named 'acp.helpers'](<https://github.com/OpenHands/OpenHands/issues/20315>) · GitHub · OpenHands/OpenHands · 2026-12-04 · 命中 install
- [AsyncPostgresStore.setup() raises "Invalid index\_type for pgvector: flat" while PostgresStore.setup() works](<https://github.com/langchain-ai/langgraph/issues/10015>) · GitHub · langchain-ai/langgraph · 2026-12-04 · 命中 setup
- [issue: built-in desktop / computer use exhausts the provider's per-request image limit within a few screenshots](<https://github.com/open-webui/open-webui/issues/35594>) · GitHub · open-webui/open-webui · 2026-12-03 · 命中 Installation

编辑核查 · 核对各工具的安装命令、认证入口与 WSL 排障步骤；版本号变化本身不代表安装命令失效。

## 实战、沙盒与批处理

关联教程 · [04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功 · 无符合条件的条目


**[anthropics/claude-code 官方发布](https://github.com/anthropics/claude-code/releases.atom)** · 成功

- [anthropics/claude-code · v2.1.337](<https://github.com/anthropics/claude-code/releases/tag/v2.1.337>) · 订阅更新时间 2026-12-04 19:25 UTC。What's changed Added overflowY="scroll" for a mod's pane, unbound chords in ui.key , a spinner for a running Progress , and clickable file paths in a mod's Markdown Added /plugin…
- [anthropics/claude-code · v2.1.336](<https://github.com/anthropics/claude-code/releases/tag/v2.1.336>) · 订阅更新时间 2026-12-03 20:16 UTC。What's changed Added hooks and a status line to the settings that Claude Code applies from an organization managed in Anthropic's Enterprise Admin Console, including hooks already…

**[cline/cline 官方发布](https://github.com/cline/cline/releases.atom)** · 成功 · 无符合条件的条目


**[OpenHands/OpenHands 官方发布](https://github.com/OpenHands/OpenHands/releases.atom)** · 成功

- [OpenHands/OpenHands · v1.49.0](<https://github.com/OpenHands/OpenHands/releases/tag/v1.49.0>) · 订阅更新时间 2026-12-05 02:22 UTC。1.49.0 (2026-12-03) What's Changed Features feat(automations): select multiple events with searchable provider labels by @ak684 in #19462 Bug Fixes fix(settings): stop combobox…
- [OpenHands/OpenHands · v1.48.0](<https://github.com/OpenHands/OpenHands/releases/tag/v1.48.0>) · 订阅更新时间 2026-12-02 20:48 UTC。1.48.0 (2026-12-02) What's Changed Features feat(automations): hide factory automations from the list by @jpshackelford in #20074 feat(factories): add several automations from a…

- [November sponsors-only newsletter](<https://simonwillison.net/2026/Dec/4/november/>) · Simon Willison · 2026-12-04 · 命中 sandboxing
- [Sierra completes 3 months of work in 2 days with Codex](<https://openai.com/business/customer-stories/sierra-internal-ai-codex>) · OpenAI News · 2026-12-04 · 命中 Codex
- [Amazon bans AI toys that taught kids about bondage and finding knives](<https://www.theverge.com/tech/1049434/amazon-ai-chatbot-toys-removed-safety-concerns>) · The Verge AI · 2026-12-03 · 命中 approval
- [Intuit and OpenAI build NightFalcon to secure complex workflows](<https://openai.com/business/customer-stories/intuit>) · OpenAI News · 2026-12-03 · 命中 workflows
- [Closing the Agentic Loop — Kent C. Dodds](<https://www.youtube.com/watch?v=Zo4hSRXD1Ww>) · YouTube · AI Engineer · 2026-12-02 · 命中 workflow

编辑核查 · 核对沙盒、审批、审查及自动执行示例；区分各工具的适用条件与行为差异。
