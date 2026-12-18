# 教程更新线索

采集时间 2026-12-18 17:56 UTC。版本与日常线索使用近 72 小时窗口。README 单独核对安装与版本段落。

以下按通用主题汇总只读待审阅素材，不依赖课程数量，也不会生成或改写教程。仅关联 guides/ 下实际存在且文件名或内容命中关键词的 Markdown；无匹配时仅保留主题线索。社区反馈仅代表报告者遇到的情况。

## 地区、支付与订阅

关联教程 · [02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [llm-openai-via-codex 0.1a1](<https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/>) · Simon Willison · 2026-12-18 · 命中 subscription
- [OpenQodex](<https://www.producthunt.com/products/openqodex>) · Product Hunt · 2026-12-17 · 命中 subscription
- [Gemini agent is widely rolling out in 4 countries for free](<https://9to5google.com/2026/12/16/gemini-agent-rollout/>) · 9to5Google · 2026-12-16 · 命中 countries

编辑核查 · 核对服务地区、付款入口及续费条件；涉及账户的反馈先找厂商依据。

## 安装与认证

关联教程 · [01-lesson-f7b9543273b0](<../guides/01-lesson-f7b9543273b0.md>)、[02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [Codex 官方 README](https://raw.githubusercontent.com/openai/codex/main/README.md) · 安装与版本段落同上次成功采集一致。
  - 摘录 · `curl -fsSL https://chatgpt.com/codex/install.sh | sh`
  - 摘录 · `npm install -g @openai/codex`
  - 摘录 · `brew install --cask codex`
<!-- codex-readme-sha256: 7baf50df44354c4564f2873757181b6bd4b97760684256c4336cd3288167ecf3 -->

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功

- [openai/codex · 0.179.0](<https://github.com/openai/codex/releases/tag/rust-v0.179.0>) · 订阅更新时间 2026-12-17 22:54 UTC。New Features Press Ctrl+X then o to hide both sidebars and focus on the conversation without losing your draft. ( #68006 ) Use Vim-style motions to copy transcript text and press…

- [bug: pgvector hybrid search: full-text part requires ALL query words (plainto\_tsquery 'simple'), so it returns almost nothing for model-written queries](<https://github.com/open-webui/open-webui/issues/36747>) · GitHub · open-webui/open-webui · 2026-12-18 · 命中 Installation
- [issue: "Enrich Hybrid Search Text" puts the Filename/Source line into the retrieved chunk text that the model sees and the viewer highlights](<https://github.com/open-webui/open-webui/issues/36719>) · GitHub · open-webui/open-webui · 2026-12-18 · 命中 Installation
- [Eric Raymond on Using AI in Open Source Projects](<https://x.com/esrtweet/status/2133715280073244967>) · X · @esrtweet · 2026-12-18 · 命中 authority
- [\[Bug\] OAuth device lookup and login-start rate limits share one Redis key, so lookups can block device login](<https://github.com/langgenius/dify/issues/48747>) · GitHub · langgenius/dify · 2026-12-17 · 命中 OAuth
- [You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers](<https://blog.cloudflare.com/oidc-workers-bindings/>) · Cloudflare Blog · 2026-12-16 · 命中 Authenticate

编辑核查 · 核对各工具的安装命令、认证入口与 WSL 排障步骤；版本号变化本身不代表安装命令失效。

## 实战、沙盒与批处理

关联教程 · [04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功

- [openai/codex · 0.179.0](<https://github.com/openai/codex/releases/tag/rust-v0.179.0>) · 订阅更新时间 2026-12-17 22:54 UTC。New Features Press Ctrl+X then o to hide both sidebars and focus on the conversation without losing your draft. ( #68006 ) Use Vim-style motions to copy transcript text and press…

**[anthropics/claude-code 官方发布](https://github.com/anthropics/claude-code/releases.atom)** · 成功

- [anthropics/claude-code · v2.1.352](<https://github.com/anthropics/claude-code/releases/tag/v2.1.352>) · 订阅更新时间 2026-12-17 18:35 UTC。What's changed Added /code-review --stack to review a branch and those it is stacked on in one run, with findings grouped by branch. With --comment , each finding goes to its own…
- [anthropics/claude-code · v2.1.351](<https://github.com/anthropics/claude-code/releases/tag/v2.1.351>) · 订阅更新时间 2026-12-16 23:15 UTC。What's changed Bug fixes and reliability improvements

**[cline/cline 官方发布](https://github.com/cline/cline/releases.atom)** · 成功

- [cline/cline · v4.1.30](<https://github.com/cline/cline/releases/tag/v4.1.30>) · 订阅更新时间 2026-12-16 20:55 UTC。Fixed Tidied the notice about Cline credits and ClinePass ending. The popup has a smaller title and even spacing, and the refund policy link is now a sentence in the body. The…
- [cline/cline · v4.1.29](<https://github.com/cline/cline/releases/tag/v4.1.29>) · 订阅更新时间 2026-12-16 17:34 UTC。Added Settings has a Local Models tab for running models on this machine with Ollama or LM Studio. It shows your hardware, which runtimes are installed and running, your…

**[OpenHands/OpenHands 官方发布](https://github.com/OpenHands/OpenHands/releases.atom)** · 成功

- [OpenHands/OpenHands · v1.55.0](<https://github.com/OpenHands/OpenHands/releases/tag/v1.55.0>) · 订阅更新时间 2026-12-18 02:59 UTC。1.55.0 (2026-12-18) What's Changed Features feat(digitalocean): let agents with the session key drive DigitalOcean sessions by @enyst in #18707 feat(canvas): pair another device…

- [GPT-Live 1.2 is here](<https://www.youtube.com/watch?v=gTyzGrtjL8Y>) · YouTube · OpenAI · 2026-12-18 · 命中 Codex
- [llm-openai-via-codex 0.1a1](<https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/>) · Simon Willison · 2026-12-18 · 命中 codex
- [What’s new for ChatGPT plugin developers](<https://www.youtube.com/watch?v=bu_S9DR5cjs>) · YouTube · OpenAI · 2026-12-18 · 命中 Codex
- [Show HN: My DeepSeek Harness Plugins: Kanban, Handoff, Sidecar, YAML Workflows](<https://lukstei.com/dsh-plugins/>) · Hacker News · 2026-12-17 · 命中 Workflows
- [Pocket says it has sold 600K devices as it preps to launch an agent for work automation](<https://techcrunch.com/2026/12/17/pocket-says-it-has-sold-600k-devices-as-it-preps-to-launch-an-agent-for-work-automation/>) · TechCrunch AI · 2026-12-17 · 命中 automation

编辑核查 · 核对沙盒、审批、审查及自动执行示例；区分各工具的适用条件与行为差异。
