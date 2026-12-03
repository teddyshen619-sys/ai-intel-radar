# 教程更新线索

采集时间 2026-12-03 15:12 UTC。版本与日常线索使用近 72 小时窗口。README 单独核对安装与版本段落。

以下按通用主题汇总只读待审阅素材，不依赖课程数量，也不会生成或改写教程。仅关联 guides/ 下实际存在且文件名或内容命中关键词的 Markdown；无匹配时仅保留主题线索。社区反馈仅代表报告者遇到的情况。

本轮部分来源降级 · Import AI（降级 · https://importai.substack.com/feed：HTTP Error 403: Forbidden）

## 地区、支付与订阅

关联教程 · [02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [Google rolling out free access to Gemini Tasks around the world](<https://9to5google.com/2026/12/02/gemini-tasks-free-world/>) · 9to5Google · 2026-12-02 · 命中 countries
- [Week Progress](<https://simonwillison.net/2026/Nov/30/week-progress/>) · Simon Willison · 2026-11-30 · 命中 subscription

编辑核查 · 核对服务地区、付款入口及续费条件；涉及账户的反馈先找厂商依据。

## 安装与认证

关联教程 · [01-lesson-f7b9543273b0](<../guides/01-lesson-f7b9543273b0.md>)、[02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [Codex 官方 README](https://raw.githubusercontent.com/openai/codex/main/README.md) · 安装与版本段落同上次成功采集一致。
  - 摘录 · `curl -fsSL https://chatgpt.com/codex/install.sh | sh`
  - 摘录 · `npm install -g @openai/codex`
  - 摘录 · `brew install --cask codex`
<!-- codex-readme-sha256: 7baf50df44354c4564f2873757181b6bd4b97760684256c4336cd3288167ecf3 -->

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功 · 无符合条件的条目


- [issue: HEIC photos silently fail to attach under a Content-Security-Policy](<https://github.com/open-webui/open-webui/issues/35580>) · GitHub · open-webui/open-webui · 2026-12-03 · 命中 Installation
- [Fortnite is now available on Linux through Proton](<https://x.com/FortniteStatus/status/2128130519758234032>) · X · @FortniteStatus · 2026-12-02 · 命中 Install
- [Instagram cracks down on undisclosed realistic AI-generated content](<https://techcrunch.com/2026/12/02/instagram-cracks-down-on-undisclosed-realistic-ai-generated-content/>) · TechCrunch AI · 2026-12-02 · 命中 authentic
- [\[Bug\]: LLM profile form always saves stream: true, ignoring its Stream switch](<https://github.com/OpenHands/OpenHands/issues/20224>) · GitHub · OpenHands/OpenHands · 2026-12-02 · 命中 Installation

编辑核查 · 核对各工具的安装命令、认证入口与 WSL 排障步骤；版本号变化本身不代表安装命令失效。

## 实战、沙盒与批处理

关联教程 · [04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功 · 无符合条件的条目


**[anthropics/claude-code 官方发布](https://github.com/anthropics/claude-code/releases.atom)** · 成功

- [anthropics/claude-code · v2.1.335](<https://github.com/anthropics/claude-code/releases/tag/v2.1.335>) · 订阅更新时间 2026-12-03 00:17 UTC。What's changed Added claude mcp add --web to add a remote MCP server as a claude.ai connector from your terminal, on paid plans Added Tab completion for /model , /effort , /mcp ,…
- [anthropics/claude-code · v2.1.334](<https://github.com/anthropics/claude-code/releases/tag/v2.1.334>) · 订阅更新时间 2026-12-01 22:12 UTC。What's changed Added a search box to /model when the list has more than 25 models, matching names and model IDs; press ↓ for s and number keys ( #99239 ) ( #107237 ) Windows:…

**[cline/cline 官方发布](https://github.com/cline/cline/releases.atom)** · 成功 · 无符合条件的条目


**[OpenHands/OpenHands 官方发布](https://github.com/OpenHands/OpenHands/releases.atom)** · 成功

- [OpenHands/OpenHands · v1.48.0](<https://github.com/OpenHands/OpenHands/releases/tag/v1.48.0>) · 订阅更新时间 2026-12-02 20:48 UTC。1.48.0 (2026-12-02) What's Changed Features feat(automations): hide factory automations from the list by @jpshackelford in #20074 feat(factories): add several automations from a…

- [Finding real vulnerabilities with NightFalcon: Intuit + OpenAI](<https://www.youtube.com/shorts/QJC_-z-UkeU>) · YouTube · OpenAI · 2026-12-03 · 命中 workflows
- [Intuit and OpenAI build NightFalcon to secure complex workflows](<https://openai.com/business/customer-stories/intuit>) · OpenAI News · 2026-12-03 · 命中 workflows
- [Cloud: platform moderation receives the raw JSON body instead of the text, so workflow apps get rejected](<https://github.com/langgenius/dify/issues/47724>) · GitHub · langgenius/dify · 2026-12-03 · 命中 workflow
- [Building Pico Cam with Codex](<https://www.youtube.com/watch?v=RF7Tv4AF4tU>) · YouTube · OpenAI · 2026-12-03 · 命中 Codex
- [Unleash your creativity with Codex](<https://www.youtube.com/watch?v=NXDwvNO4_HI>) · YouTube · OpenAI · 2026-12-02 · 命中 Codex

编辑核查 · 核对沙盒、审批、审查及自动执行示例；区分各工具的适用条件与行为差异。
