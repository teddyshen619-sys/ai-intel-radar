# 教程更新线索

采集时间 2026-12-15 10:47 UTC。版本与日常线索使用近 72 小时窗口。README 单独核对安装与版本段落。

以下按通用主题汇总只读待审阅素材，不依赖课程数量，也不会生成或改写教程。仅关联 guides/ 下实际存在且文件名或内容命中关键词的 Markdown；无匹配时仅保留主题线索。社区反馈仅代表报告者遇到的情况。

## 地区、支付与订阅

关联教程 · [02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [Building for the next era: Updates to Cloudflare’s Privacy Policy and Subscription Agreements](<https://blog.cloudflare.com/terms-and-privacy-policy-update/>) · Cloudflare Blog · 2026-12-14 · 命中 Subscription
- [Meet the new Gemini agent, built to stay steps ahead](<https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/>) · Google Gemini · 2026-12-14 · 命中 countries

编辑核查 · 核对服务地区、付款入口及续费条件；涉及账户的反馈先找厂商依据。

## 安装与认证

关联教程 · [01-lesson-f7b9543273b0](<../guides/01-lesson-f7b9543273b0.md>)、[02-lesson-657ffec5712f](<../guides/02-lesson-657ffec5712f.md>)、[03-lesson-22ece7536789](<../guides/03-lesson-22ece7536789.md>)、[04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)、[06-lesson-b077feb7f2ab](<../guides/06-lesson-b077feb7f2ab.md>)

- [Codex 官方 README](https://raw.githubusercontent.com/openai/codex/main/README.md) · 安装与版本段落同上次成功采集一致。
  - 摘录 · `curl -fsSL https://chatgpt.com/codex/install.sh | sh`
  - 摘录 · `npm install -g @openai/codex`
  - 摘录 · `brew install --cask codex`
<!-- codex-readme-sha256: 7baf50df44354c4564f2873757181b6bd4b97760684256c4336cd3288167ecf3 -->

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功

- [openai/codex · 0.177.4](<https://github.com/openai/codex/releases/tag/rust-v0.177.4>) · 订阅更新时间 2026-12-12 22:01 UTC。Changelog Full Changelog: rust-v0.177.3...rust-v0.177.4

- [Cline needs Scrollbars in chat area and in thinking area - and a stabile viewing area, which should not jump around](<https://github.com/cline/cline/issues/16108>) · GitHub · cline/cline · 2026-12-14 · 命中 WSL
- [datasette-auth-atproto 0.1](<https://simonwillison.net/2026/Dec/12/datasette-auth-atproto/>) · Simon Willison · 2026-12-12 · 命中 auth

编辑核查 · 核对各工具的安装命令、认证入口与 WSL 排障步骤；版本号变化本身不代表安装命令失效。

## 实战、沙盒与批处理

关联教程 · [04-lesson-b101841fb51f](<../guides/04-lesson-b101841fb51f.md>)、[05-lesson-d8e774cab580](<../guides/05-lesson-d8e774cab580.md>)

**[openai/codex 官方发布](https://github.com/openai/codex/releases.atom)** · 成功

- [openai/codex · 0.177.4](<https://github.com/openai/codex/releases/tag/rust-v0.177.4>) · 订阅更新时间 2026-12-12 22:01 UTC。Changelog Full Changelog: rust-v0.177.3...rust-v0.177.4

**[anthropics/claude-code 官方发布](https://github.com/anthropics/claude-code/releases.atom)** · 成功

- [anthropics/claude-code · v2.1.347](<https://github.com/anthropics/claude-code/releases/tag/v2.1.347>) · 订阅更新时间 2026-12-14 19:55 UTC。What's changed Added /eval-builder (beta on paid Claude plans) to test /code-review on your past pull requests and see if a REVIEW.md change helps Added a prompt to allow an…

**[cline/cline 官方发布](https://github.com/cline/cline/releases.atom)** · 成功 · 无符合条件的条目


**[OpenHands/OpenHands 官方发布](https://github.com/OpenHands/OpenHands/releases.atom)** · 成功

- [OpenHands/OpenHands · v1.54.0](<https://github.com/OpenHands/OpenHands/releases/tag/v1.54.0>) · 订阅更新时间 2026-12-12 19:52 UTC。1.54.0 (2026-12-12) What's Changed Features feat(projects): keep Projects' own profiles out of normal conversations' pickers by @enyst in #20552 feat(git-panel): use the…

- [Quoting Sarah Drasner](<https://simonwillison.net/2026/Dec/14/sarah-drasner/>) · Simon Willison · 2026-12-14 · 命中 sandboxes
- [Workflow pause persistence fails with UploadFileReferenceNotFoundError when runtime state contains a tool-file dify-file-ref](<https://github.com/langgenius/dify/issues/48539>) · GitHub · langgenius/dify · 2026-12-14 · 命中 Workflow
- [How teams across MIXI build software with Codex](<https://openai.com/business/customer-stories/mixi-codex>) · OpenAI News · 2026-12-14 · 命中 Codex
- [At CodeRabbit, a designer turns ideas into software with Codex](<https://openai.com/business/customer-stories/coderabbit-design-production-codex>) · OpenAI News · 2026-12-14 · 命中 Codex
- [Ollive AI keeps agents in check with the Decisions API and Codex](<https://openai.com/business/customer-stories/ollive-ai-decisions-api>) · OpenAI News · 2026-12-14 · 命中 Codex

编辑核查 · 核对沙盒、审批、审查及自动执行示例；区分各工具的适用条件与行为差异。
