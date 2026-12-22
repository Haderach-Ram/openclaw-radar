---
layout: post
title: "Ecosystem Digest — 2026-12-22"
date: 2026-12-22 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-22
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,582 | 12 | 1 | 1 | 3 |
| **hermesagent** | 275,237 | 7 | 2 | 10 | 1 |
| **ZeroClaw** | 33,869 | 6 | 6 | 10 | 0 |
| **IronClaw** | 12,728 | 1 | 0 | 0 | 0 |
| **Moltis** | 3,031 | 1 | 0 | 2 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,582 · **Open issues:** 10,025 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.18-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18-beta.3) — openclaw 2026.12.18-beta.3
- [v2026.12.17](https://github.com/openclaw/openclaw/releases/tag/v2026.12.17) — openclaw 2026.12.17
- [v2026.11.34](https://github.com/openclaw/openclaw/releases/tag/v2026.11.34) — openclaw 2026.11.34

### ✅ Merged PRs
- [#229973](https://github.com/openclaw/openclaw/pull/229973) fix(ci): wait for deferred SQLite statistics maintenance

### 🐛 New Issues
- [#229977](https://github.com/openclaw/openclaw/issues/229977) [Bug]: Matrix replies to replies can hide the answer from the agent `bug` `clawsweeper:intake:bug` 💬1
- [#229975](https://github.com/openclaw/openclaw/issues/229975) SQLite planner statistics test fails after a deferred WAL pass `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#229974](https://github.com/openclaw/openclaw/issues/229974) OpenClaw ID v2: late results from automations are not delivered after the run ends `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:needs-live-repro` `impact:session-state` `impact:security` `issue-rating: 🐚 platinum hermit` 💬1
- [#229969](https://github.com/openclaw/openclaw/issues/229969) [Bug] video_generate loses the link to a finished Kie video when it exceeds the media limit `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#229965](https://github.com/openclaw/openclaw/issues/229965) [Bug]: Scheduled main architecture check fails on chat-installed web search setup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#229963](https://github.com/openclaw/openclaw/issues/229963) [Bug]: openclaw onboard --non-interactive OAuth auth choices refuse without naming a command `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#229960](https://github.com/openclaw/openclaw/issues/229960) TUI sends the next draft’s image with the previous message when Enter waits for a paste `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#229959](https://github.com/openclaw/openclaw/issues/229959) [Docs Bug]: Clarify personal Claude account options during multiplayer onboarding `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#229958](https://github.com/openclaw/openclaw/issues/229958) [Docs Bug]: Multiplayer Quick Setup stops before the invitee’s first model turn `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#229956](https://github.com/openclaw/openclaw/issues/229956) [Bug]: Active-memory timeouts at full 15s budget on every ACP-bridge turn; config disable requires Gateway restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#229953](https://github.com/openclaw/openclaw/issues/229953) [Bug]: Cron sends an extra alert to the global webhook when the job uses its report webhook for failures `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:security` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#229950](https://github.com/openclaw/openclaw/issues/229950) [Bug]: amazon-bedrock never sends reasoning effort to OpenAI GPT models, so thinking level is ignored `bug` `no-stale` `bug:behavior` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2

### 🔒 Closed Issues
- [#144164](https://github.com/openclaw/openclaw/issues/144164) Bug: web_search never forwards sandboxed to provider resolution, so the sandboxed trust filter is a no-op

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 16d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬92 · 9d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 275,237 · **Open issues:** 58,211 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261221T065238Z-v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261221T065238Z-v1.0.8) — Hermes Agent canary canary.20261221T065238Z-v1.0.8

### ✅ Merged PRs
- [#173886](https://github.com/NousResearch/hermes-agent/pull/173886) chore(pm): update signed Windows llama.cpp artifact hashes
- [#174349](https://github.com/NousResearch/hermes-agent/pull/174349) fix(plugins): one answer to what a plugin's manifest declares
- [#174211](https://github.com/NousResearch/hermes-agent/pull/174211) ci(desktop): wire advisory nightly/release Desktop perf lane with idle-poll & scroll profiling
- [#174311](https://github.com/NousResearch/hermes-agent/pull/174311) feat(desktop): show each chat task's status and fold its tool activity underneath (HADESK-1189)
- [#172663](https://github.com/NousResearch/hermes-agent/pull/172663) fix(desktop): end the selected remote login on sign-out
- [#174334](https://github.com/NousResearch/hermes-agent/pull/174334) fix(docker): strip sandbox privileges before workspace container removal
- [#174336](https://github.com/NousResearch/hermes-agent/pull/174336) fix(docker): include sandbox files beneath live-only mount paths in cleanup
- [#174305](https://github.com/NousResearch/hermes-agent/pull/174305) fix(desktop): unify narrow-window navigation header across all Portal pages (HADESK-999)
- [#174238](https://github.com/NousResearch/hermes-agent/pull/174238) feat(desktop): offer Connect and Install directly in chat with redesigned cards (HADESK-1188)
- [#174319](https://github.com/NousResearch/hermes-agent/pull/174319) perf(prompt): skip repeat scans of unchanged clean context across sessions

### 🐛 New Issues
- [#174390](https://github.com/NousResearch/hermes-agent/issues/174390) pm: _read_site_packages_distributions re-scans all installed distributions once per workspace member on every CLI launch (~19.5 s of a 22.7 s command) `type/perf` `P2`
- [#174389](https://github.com/NousResearch/hermes-agent/issues/174389) Desktop: every turn starts on a 429-ing fallback model instead of the session's selected model (fallback notice repeats) `type/bug` `area/config` `P2` `comp/desktop` `area/sessions` `desktop/settings` `desktop/chat` `comp/tui-gateway`
- [#174387](https://github.com/NousResearch/hermes-agent/issues/174387) [Bug]: Hermes Mobile (iPadOS) — app renders but all buttons are unresponsive on iPad mini (A17 Pro), App Store build `type/bug` `P2`
- [#174384](https://github.com/NousResearch/hermes-agent/issues/174384) Slash-command output renders as a non-collapsible block pinned to the transcript bottom, with audit-first feedback shape `type/bug` `tool/memory` `P2` `comp/desktop` `desktop/chat` `area/webapp`
- [#174380](https://github.com/NousResearch/hermes-agent/issues/174380) fix(gateway): await a launchd job under another label instead of starting a second gateway `type/bug` `comp/cli` `comp/gateway` `P3` `os/macos`
- [#174371](https://github.com/NousResearch/hermes-agent/issues/174371) [Bug]: Cron run sessions stay "In progress" in Conduit's Sessions tab after the run ends `type/bug` `comp/gateway` `P2` `area/sessions` 💬1
- [#174366](https://github.com/NousResearch/hermes-agent/issues/174366) [Bug]: Status bar silently accepts changes to administrator-managed approvals.mode `type/bug` `area/config` `P2` `comp/desktop` `desktop/settings` `desktop/shell` `area/webapp`

### 🔒 Closed Issues
- [#94276](https://github.com/NousResearch/hermes-agent/issues/94276) apps/shared tests never run in CI: its check script skips them
- [#174363](https://github.com/NousResearch/hermes-agent/issues/174363) Docs and hermes-agent skill show MCP tool names as mcp_<server>_<tool>, the code registers mcp__<server>__<tool>

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,869 · **Open issues:** 1,066 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13546](https://github.com/zeroclaw-labs/zeroclaw/pull/13546) fix(providers): require explicit model for OpenAI TTS
- [#13520](https://github.com/zeroclaw-labs/zeroclaw/pull/13520) fix(cron): expose reminder delivery truth to agents
- [#12844](https://github.com/zeroclaw-labs/zeroclaw/pull/12844) feat(tools): add opt-in Codex backend for web search
- [#12314](https://github.com/zeroclaw-labs/zeroclaw/pull/12314) fix(security)!: stop cmd.exe working-directory command hijack on Windows
- [#13362](https://github.com/zeroclaw-labs/zeroclaw/pull/13362) fix(gateway): announce the scheme the listener actually serves
- [#12796](https://github.com/zeroclaw-labs/zeroclaw/pull/12796) fix(log): sweep orphaned trim and migration temp files when the writer starts
- [#12438](https://github.com/zeroclaw-labs/zeroclaw/pull/12438) feat(ssh): add a native Rust task broker
- [#11670](https://github.com/zeroclaw-labs/zeroclaw/pull/11670) fix(providers): preserve provider total and reasoning token counts
- [#13567](https://github.com/zeroclaw-labs/zeroclaw/pull/13567) test(runtime): make parallel audit and Telegram picker fixtures deterministic
- [#13551](https://github.com/zeroclaw-labs/zeroclaw/pull/13551) fix(runtime): keep install suggestions out of unattended turns

### 🐛 New Issues
- [#13558](https://github.com/zeroclaw-labs/zeroclaw/issues/13558) [Feature]: feat(web_search): add Exa as a search provider `enhancement`
- [#13555](https://github.com/zeroclaw-labs/zeroclaw/issues/13555) Corporate CLA, Foresight Labs
- [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) [Bug]: Channel turns re-prefill the whole conversation on every message: the `[turn-context]` preamble is sent but not persisted, so prefix-cache replay diverges at the  first user message `bug`
- [#13534](https://github.com/zeroclaw-labs/zeroclaw/issues/13534) [Feature]: Chat-first web UI mode, with operator pages one step away 💬1
- [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) [Bug]: The `piper` TTS family can't talk to Piper's own HTTP server: it sends OpenAI-style requests to `/v1/audio/speech` `bug` 💬2
- [#13418](https://github.com/zeroclaw-labs/zeroclaw/issues/13418) [Feature]: Add a simplified agent-first WebUI workspace `enhancement` `web` `topic:operator-ux` 💬2

### 🔒 Closed Issues
- [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) ZeroClaw says a scheduled reminder will reach my chat when it has no delivery destination
- [#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) [Bug]: OpenAI TTS provider falls back to `tts-1`, which OpenAI shuts down on January 6, 2027
- [#12118](https://github.com/zeroclaw-labs/zeroclaw/issues/12118) [Bug]: cmd.exe shell dialect resolves bare commands from the workspace first, so a workspace-written `git.bat` runs as the allowlisted `git`
- [#11613](https://github.com/zeroclaw-labs/zeroclaw/issues/11613) Cost ledger drops the provider's `total_tokens`, so models with hidden reasoning tokens (e.g. Gemini via an OpenAI-compatible provider) are under-counted
- [#13539](https://github.com/zeroclaw-labs/zeroclaw/issues/13539) [Bug]: Agentic delegate exposes a model switch it cannot apply
- [#11255](https://github.com/zeroclaw-labs/zeroclaw/issues/11255) [Feature]: Save inbound WhatsApp Web images to the workspace and mark them like Telegram

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,728 · **Open issues:** 1,568 · **Last push:** 42d ago

### 🐛 New Issues
- [#8182](https://github.com/nearai/ironclaw/issues/8182) feat(extensions): add optional native Context.dev search with a user-provided API key

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,031 · **Open issues:** 121 · **Last push:** 4h ago

### ✅ Merged PRs
- [#1422](https://github.com/moltis-org/moltis/pull/1422) ci: cache Clippy and Test builds, start beta packaging early
- [#1416](https://github.com/moltis-org/moltis/pull/1416) feat: memberships and ACP coding agents from iPhone and Desktop

### 🐛 New Issues
- [#1420](https://github.com/moltis-org/moltis/issues/1420) [Feature]: Session timeline detail — per-category grouping and collapse for chat activity

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 23d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 49d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 58d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 77d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 85d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 87d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 97d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 105d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 107d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 115d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 6 new
- [Claude Opus 5 6 And Sonnet 5 6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) _2026-12-21_
- [[Constitution] V1](https://www.anthropic.com/constitution/v1) _2026-12-21_
- [[News] Piloting A Speed Limit](https://www.anthropic.com/news/piloting-a-speed-limit) _2026-12-22_
- [[News] Updating Claudes Constitution](https://www.anthropic.com/news/updating-claudes-constitution) _2026-12-21_
- [[Research] Ai Changing Ai Research](https://www.anthropic.com/research/ai-changing-ai-research) _2026-12-22_
- [[Research] Aligning Claude](https://www.anthropic.com/research/aligning-claude) _2026-12-21_

### OpenAI — 3 new
- [[Form] Voyager](https://openai.com/form/voyager/) _2026-12-22_
- [[Policies] Chatgpt Business Content Sharing Terms](https://openai.com/policies/chatgpt-business-content-sharing-terms/) _2026-12-22_
- [[Index] Voyager](https://openai.com/index/voyager/)

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/singularity — top 2 new
- [Nothing is real now](https://reddit.com/r/singularity/comments/1yqfx9z/nothing_is_real_now/) ↑2941
- [The vibe today](https://reddit.com/r/singularity/comments/1yqdxuf/the_vibe_today/) ↑1839

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Personal PC vs VPS](https://reddit.com/r/openclaw/comments/1yqe2vm/personal_pc_vs_vps/) ↑4
- [Openbar: answer OpenClaw exec approvals and reply to sessions from one list on your desktop (free, GPL-3.0)](https://reddit.com/r/openclaw/comments/1yq7paa/openbar_answer_openclaw_exec_approvals_and_reply/) ↑1
- [Agent controlls iPhone on Win11](https://reddit.com/r/openclaw/comments/1yqlaji/agent_controlls_iphone_on_win11/) ↑1
- [I feel like my ai is gaslighting me.](https://reddit.com/r/openclaw/comments/1yqneqh/i_feel_like_my_ai_is_gaslighting_me/) ↑0
- [Software is not a religion.](https://reddit.com/r/openclaw/comments/1yqao2i/software_is_not_a_religion/) ↑0

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
