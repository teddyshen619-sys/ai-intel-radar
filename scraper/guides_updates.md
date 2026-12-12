# 教程更新线索

采集时间 2026-12-12 14:15 UTC。版本与日常线索使用近 72 小时窗口。README 单独核对安装与版本段落。

以下按通用主题汇总只读待审阅素材，不依赖课程数量，也不会生成或改写教程。仅关联 guides/ 下实际存在且文件名或内容命中关键词的 Markdown；无匹配时仅保留主题线索。社区反馈仅代表报告者遇到的情况。

本轮部分来源降级 · Import AI（降级 · https://importai.substack.com/feed：HTTP Error 403: Forbidden）

## 地区、支付与订阅

关联教程 · [02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [KYC for Open-Source AI Models: Trace Act in US Congress](<https://x.com/LundukeJournal/status/2131197075727483002>) · X · @LundukeJournal · 2026-12-11 · 命中 Country
- [YouTube is making AI-generated music ineligible for payouts and adding voice likeness detection](<https://9to5google.com/2026/12/10/youtube-demonitizing-ai-generated-music/>) · 9to5Google · 2026-12-10 · 命中 subscription
- [Playground is expanding to more countries and languages around the world.](<https://blog.google/innovation-and-ai/technology/ai/playground-expansion/>) · Google AI Blog · 2026-12-10 · 命中 countries
- [Build decision workflows with Decisions API](<https://www.youtube.com/watch?v=8Goad9DKtM0>) · YouTube · OpenAI · 2026-12-09 · 命中 billing

编辑核查 · 核对服务地区、付款入口及续费条件；涉及账户的反馈先找厂商依据。

## 安装与认证

关联教程 · [01-lesson-f7b9543273b0](<../guides/01-lesson-f7b9543273b0.md>)、[02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [Codex 官方 README](https://raw.githubusercontent.com/openai/codex/main/README.md) · 安装与版本段落同上次成功采集一致。
  - 摘录 · `curl -fsSL https://chatgpt.com/codex/install.sh | sh`
  - 摘录 · `npm install -g @openai/codex`
  - 摘录 · `brew install --cask codex`
<!-- codex-readme-sha256: 7baf50df44354c4564f2873757181b6bd4b97760684256c4336cd3288167ecf3 -->

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功

- [openai/codex · 0.177.3](<https://github.com/openai/codex/releases/tag/rust-v0.177.3>) · 订阅更新时间 2026-12-11 23:28 UTC。New Features GPT-6.3 Astra is now the default model in the bundled catalog and is available on Amazon Bedrock and Google Vertex AI. ( #67276 ) Bug Fixes Hide unsupported…
- [openai/codex · rust-v0.177.2](<https://github.com/openai/codex/releases/tag/rust-v0.177.2>) · 订阅更新时间 2026-12-11 19:32 UTC。Release 0.177.2

- [\[Bug\]: Context condensation fails when multiple LLM profiles are available to an agent – condenser receives an invalid model=router configuration](<https://github.com/OpenHands/OpenHands/issues/20618>) · GitHub · OpenHands/OpenHands · 2026-12-11 · 命中 Installation
- [I have a bit better understanding now of one of the anti-AI stances](<https://x.com/ID_AA_Carmack/status/2131396859348337018>) · X · @ID_AA_Carmack · 2026-12-11 · 命中 authors
- [Claude tried to hide its thinking in a made-up language. A linguist decodes it](<https://x.com/echinaceous/status/2130878499208724658>) · X · @echinaceous · 2026-12-11 · 命中 author
- [AFK Engineering (Part 2): Gemini Managed Agents — Philipp Schmid, Google DeepMind](<https://www.youtube.com/watch?v=8y9S9nh60zQ>) · YouTube · AI Engineer · 2026-12-09 · 命中 OAuth

编辑核查 · 核对各工具的安装命令、认证入口与 WSL 排障步骤；版本号变化本身不代表安装命令失效。

## 实战、沙盒与批处理

关联教程 · [04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功

- [openai/codex · 0.177.3](<https://github.com/openai/codex/releases/tag/rust-v0.177.3>) · 订阅更新时间 2026-12-11 23:28 UTC。New Features GPT-6.3 Astra is now the default model in the bundled catalog and is available on Amazon Bedrock and Google Vertex AI. ( #67276 ) Bug Fixes Hide unsupported…
- [openai/codex · rust-v0.177.2](<https://github.com/openai/codex/releases/tag/rust-v0.177.2>) · 订阅更新时间 2026-12-11 19:32 UTC。Release 0.177.2

**[anthropics/claude-code 官方发布](https://github.com/anthropics/claude-code/releases.atom)** · 成功

- [anthropics/claude-code · v2.1.346](<https://github.com/anthropics/claude-code/releases/tag/v2.1.346>) · 订阅更新时间 2026-12-11 19:54 UTC。What's changed Added sandbox.allowNewRepositories for macOS: with it on, sandboxed commands can clone or create git repositories inside your project Added a warning to claude…
- [anthropics/claude-code · v2.1.345](<https://github.com/anthropics/claude-code/releases/tag/v2.1.345>) · 订阅更新时间 2026-12-10 22:04 UTC。What's changed Added a way to resume workflows that failed or that you stopped: press p in /workflows . Agents that had finished don't run again Added Shift-click to select text…

**[cline/cline 官方发布](https://github.com/cline/cline/releases.atom)** · 成功 · 无符合条件的条目


**[OpenHands/OpenHands 官方发布](https://github.com/OpenHands/OpenHands/releases.atom)** · 成功

- [OpenHands/OpenHands · v1.53.0](<https://github.com/OpenHands/OpenHands/releases/tag/v1.53.0>) · 订阅更新时间 2026-12-11 02:33 UTC。1.53.0 (2026-12-11) What's Changed Features feat(automations): Edit and delete custom event sources in Automate by @DevinVinson in #20455 Bug Fixes fix(digitalocean): keep sign-in…
- [OpenHands/OpenHands · v1.52.0](<https://github.com/OpenHands/OpenHands/releases/tag/v1.52.0>) · 订阅更新时间 2026-12-10 16:09 UTC。1.52.0 (2026-12-10) What's Changed Features feat(conversation): filter, group and attribute the conversations shared with a team org (OHE-4254) by @hieptl in #20316 feat(sidebar):…

- [Earning Autonomy: From Missions to Workstreams — Luke Alvoeiro, Factory](<https://www.youtube.com/watch?v=PEkRWqhBbl4>) · YouTube · AI Engineer · 2026-12-12 · 命中 sandbox
- [\[AINews\] GPT-6.3 Astra: OpenAI's 11th Birthday gift is smarter, 3x cheaper cost per task, native audio/video, incredible at 3D rendering, persistent mode](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>) · Latent Space · 2026-12-12 · 命中 Codex
- [Audio and Video Understanding in GPT-6.3 Astra](<https://www.youtube.com/watch?v=DGDYHz6j2-8>) · YouTube · OpenAI · 2026-12-11 · 命中 Codex
- [Human Input form read failure can overwrite an already completed workflow outcome](<https://github.com/langgenius/dify/issues/48383>) · GitHub · langgenius/dify · 2026-12-11 · 命中 workflow
- [Workflow Agent V2 can keep running after its owning debug stream closes](<https://github.com/langgenius/dify/issues/48378>) · GitHub · langgenius/dify · 2026-12-11 · 命中 Workflow

编辑核查 · 核对沙盒、审批、审查及自动执行示例；区分各工具的适用条件与行为差异。
