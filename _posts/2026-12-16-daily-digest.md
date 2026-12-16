---
layout: post
title: "Ecosystem Digest — 2026-12-16"
date: 2026-12-16 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-16
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,259 | 10 | 3 | 10 | 2 |
| **hermesagent** | 273,060 | 12 | 3 | 10 | 1 |
| **ZeroClaw** | 33,788 | 14 | 1 | 8 | 0 |
| **IronClaw** | 12,724 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,012 | 1 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,259 · **Open issues:** 10,658 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.15-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.1) — openclaw 2026.12.15-beta.1
- [v2026.12.12](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12) — openclaw 2026.12.12

### ✅ Merged PRs
- [#223590](https://github.com/openclaw/openclaw/pull/223590) feat(anthropic): bind high reasoning for embedded Opus and Sonnet 5
- [#223944](https://github.com/openclaw/openclaw/pull/223944) fix(gateway): report the active work delaying a restart
- [#224002](https://github.com/openclaw/openclaw/pull/224002) fix: cover missing command sources in auto-reply delivery tests and simplify fixtures
- [#223990](https://github.com/openclaw/openclaw/pull/223990) refactor(ui): share diff layout declarations
- [#223986](https://github.com/openclaw/openclaw/pull/223986) refactor(ui): share image layout declarations
- [#223985](https://github.com/openclaw/openclaw/pull/223985) test(backup): trim unused fixture input and duplicate proof
- [#223987](https://github.com/openclaw/openclaw/pull/223987) refactor(ui): share sidebar layout declarations
- [#223625](https://github.com/openclaw/openclaw/pull/223625) feat(qwen): use the Token Plan profile for Qwen4 Max
- [#223993](https://github.com/openclaw/openclaw/pull/223993) fix(test): keep whitespace SSE fixtures independent of publication
- [#223972](https://github.com/openclaw/openclaw/pull/223972) fix: keep early requests when starting a fresh CLI session

### 🐛 New Issues
- [#224015](https://github.com/openclaw/openclaw/issues/224015) [Feature]: `enhancement`
- [#224013](https://github.com/openclaw/openclaw/issues/224013) [Bug]: 2026.12.12 records successful Discord cron-direct announcements as delivery-failed — "platform send returned no delivery identity for part of the delivery batch" despite receipts
- [#224012](https://github.com/openclaw/openclaw/issues/224012) [Bug]: apply_patch silently inserts at the wrong location when a hunk's sole expected blank line is missing 💬1
- [#224008](https://github.com/openclaw/openclaw/issues/224008) improve(ci): scope canonical test inventories to the requested config `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` 💬1
- [#224004](https://github.com/openclaw/openclaw/issues/224004) Avoid repeated compiler projects in export collision checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#223999](https://github.com/openclaw/openclaw/issues/223999) [Bug]: Windows desktop-control node: computer lease not released when the owning run ends on errors/abort, so later runs get COMPUTER_HOST_BUSY until the node restarts `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦐 gold shrimp` 💬1
- [#223995](https://github.com/openclaw/openclaw/issues/223995) [Docs Bug]: Discord voice decryptionFailureTolerance upstream default is documented as 24 but @discordjs/voice@0.19.2 defaults to 36 `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` 💬1
- [#223989](https://github.com/openclaw/openclaw/issues/223989) Host compaction: fixed 160k-character input sampling drops history even with large-context summarizers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `impact:session-state` `clawsweeper:not-repro-on-main` `issue-rating: 🦪 silver shellfish` 💬1
- [#223984](https://github.com/openclaw/openclaw/issues/223984) Control UI intermittently counts archived child chats in the Active sidebar `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#223978](https://github.com/openclaw/openclaw/issues/223978) Codex: owner-only whatsapp_login and transient node_exec availability repeatedly replace native threads in one session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1

### 🔒 Closed Issues
- [#223991](https://github.com/openclaw/openclaw/issues/223991) [Bug]: Scheduled Bun shard stalls in the Chat Completions whitespace SSE fixture
- [#222552](https://github.com/openclaw/openclaw/issues/222552) [Bug]: Chat file editor recovery test can count an extra probe before Reload
- [#223976](https://github.com/openclaw/openclaw/issues/223976) Avoid repeated compiler projects in callsite guards

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 10d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 273,060 · **Open issues:** 56,502 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261215T065603Z-v1.0.4](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261215T065603Z-v1.0.4) — Hermes Agent canary canary.20261215T065603Z-v1.0.4

### ✅ Merged PRs
- [#170123](https://github.com/NousResearch/hermes-agent/pull/170123) plugin-catalog: restore the openshell disclosure line
- [#169507](https://github.com/NousResearch/hermes-agent/pull/169507) Add LintLang changed instruction checks to the plugin catalog
- [#169006](https://github.com/NousResearch/hermes-agent/pull/169006) chore(plugin-catalog): bump supersearch-public to 0.13.1
- [#170724](https://github.com/NousResearch/hermes-agent/pull/170724) fix(pm): recheck config locks and plugin selection after waiting
- [#170236](https://github.com/NousResearch/hermes-agent/pull/170236) plugin-catalog: archytan-lite 0.1.3
- [#170401](https://github.com/NousResearch/hermes-agent/pull/170401) ci(docs): read the microfrontends config through the API under OIDC
- [#168731](https://github.com/NousResearch/hermes-agent/pull/168731) fix(catalog): pin Pushary to 1.0.21
- [#167893](https://github.com/NousResearch/hermes-agent/pull/167893) feat(desktop): add persisted Completion Sound volume setting (HADESK-521)
- [#170167](https://github.com/NousResearch/hermes-agent/pull/170167) fix(tui_gateway): a compute-host reply racing the wait timeout still releases the claim
- [#170702](https://github.com/NousResearch/hermes-agent/pull/170702) chore(plugin-catalog): nvidia-bionemo, nvidia-skills and nvidia-tao-toolkit tier verified

### 🐛 New Issues
- [#170806](https://github.com/NousResearch/hermes-agent/issues/170806) feat(plugins): add allow_fallback, fallback_chain, reasoning_config, and max_retries options to PluginLlm `type/feature` `comp/agent` `P2`
- [#170805](https://github.com/NousResearch/hermes-agent/issues/170805) feat(agent): support configurable hard-stop guardrails, scoped read-only recovery tracking, and i18n/hook halt copy in ToolCallGuardrailController `type/feature` `comp/agent` `area/config` `P2` `area/i18n`
- [#170804](https://github.com/NousResearch/hermes-agent/issues/170804) feat(gateway): defer and coalesce background completion notices while the target session turn is active `type/feature` `comp/gateway` `tool/file` `tool/delegate` `area/config` `P3`
- [#170803](https://github.com/NousResearch/hermes-agent/issues/170803) feat(plugins): enhance transform_llm_output fail-closed mode with custom failure reply, per-callback timeout, caller-thread commit, and optional commentary preservation `type/feature` `comp/cli` `P2` `area/streaming` `area/i18n`
- [#170802](https://github.com/NousResearch/hermes-agent/issues/170802) feat(plugins): add transform_status_output and transform_reset_notice gateway hooks with read-only session facts `type/feature` `comp/cli` `comp/gateway` `comp/plugins` `P3` `area/sessions`
- [#170801](https://github.com/NousResearch/hermes-agent/issues/170801) [SANITIZED — possible injection attempt] `type/feature` `comp/gateway` `P3`
- [#170800](https://github.com/NousResearch/hermes-agent/issues/170800) feat(plugins): add public lifecycle hooks for busy-turn steer preparation, queueing, and draining `type/feature` `comp/cli` `comp/plugins` `P3`
- [#170797](https://github.com/NousResearch/hermes-agent/issues/170797) [Bug]: SSH backend: cache/delegation/live/<id> nests itself recursively through file sync, then every terminal call stalls `type/bug` `backend/ssh` `comp/tools` `tool/delegate` `P2` `os/windows` `backend/other`
- [#170793](https://github.com/NousResearch/hermes-agent/issues/170793) feat(credential-pool): add disabled_providers config to skip validation of deprecated/unavailable providers `type/feature` `comp/agent` `provider/gemini` `area/auth` `area/config` `P3`
- [#170792](https://github.com/NousResearch/hermes-agent/issues/170792) Slack group DMs (mpim) never get sender labels: is_shared_multi_user_session returns False for dm before checking shared_session `type/bug` `comp/gateway` `platform/slack` `P2`
- [#170786](https://github.com/NousResearch/hermes-agent/issues/170786) [Bug]: session.usage makes one fresh Nous portal request per call `type/perf` `comp/cli` `provider/nous` `P2` `comp/portal` `area/billing` 💬1
- [#170785](https://github.com/NousResearch/hermes-agent/issues/170785) [Bug] Skills Guard potentially false-positives on Google's official chrome-extensions skill `type/bug` `comp/tools` `tool/skills` `P2`

### 🔒 Closed Issues
- [#81584](https://github.com/NousResearch/hermes-agent/issues/81584) [Bug]: OpenCode Go deepseek-v4-flash fails with 400 "Model is unavailable" unless x-opencode-session is sent
- [#170770](https://github.com/NousResearch/hermes-agent/issues/170770) Desktop v1: new-chat owner is not deterministic — sidebar New chat / Ctrl+N inherit the viewed chat's connection+agent, context menu and unclaimed Ctrl+N fall back to ambient default or a stale pinned
- [#163365](https://github.com/NousResearch/hermes-agent/issues/163365) [Setup]: How to install on linux which requires SOCKS5H proxy to connect to the internet (no direct connection allowed)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,788 · **Open issues:** 1,366 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13375](https://github.com/zeroclaw-labs/zeroclaw/pull/13375) fix(memory): list all matching SQLite entries instead of the newest 1,000
- [#13391](https://github.com/zeroclaw-labs/zeroclaw/pull/13391) fix(memory): skip stale embedding cache writes after a provider swap
- [#13394](https://github.com/zeroclaw-labs/zeroclaw/pull/13394) fix(memory): measure SQLite content bytes instead of character counts
- [#13411](https://github.com/zeroclaw-labs/zeroclaw/pull/13411) chore(runtime): remove the uncalled DelegateTool::with_originator_chain setter
- [#13370](https://github.com/zeroclaw-labs/zeroclaw/pull/13370) fix(providers): honor configured kilocli timeout_secs
- [#13343](https://github.com/zeroclaw-labs/zeroclaw/pull/13343) feat(docs): check translated examples before tagging catalogues
- [#13409](https://github.com/zeroclaw-labs/zeroclaw/pull/13409) fix(install): stop when the prebuilt download fails
- [#13378](https://github.com/zeroclaw-labs/zeroclaw/pull/13378) feat(rpc): serve device OIDC refresh, sign-out, and pre-save fencing

### 🐛 New Issues
- [#13427](https://github.com/zeroclaw-labs/zeroclaw/issues/13427) [Bug]: Telegram approval callback honors an action never presented on the card
- [#13426](https://github.com/zeroclaw-labs/zeroclaw/issues/13426) [Bug]: Streamable HTTP MCP transport treats a notification as the response
- [#13420](https://github.com/zeroclaw-labs/zeroclaw/issues/13420) [Feature]: Integrate an opt-in Agent Mode switch with QuickStart and the WebUI `enhancement` `web` `quickstart` `topic:operator-ux`
- [#13419](https://github.com/zeroclaw-labs/zeroclaw/issues/13419) [Feature]: Add five per-agent QuickStart controls to the workspace `enhancement` `web` `quickstart` `topic:operator-ux`
- [#13418](https://github.com/zeroclaw-labs/zeroclaw/issues/13418) [Feature]: Add a simplified agent-first WebUI workspace `enhancement` `web` `topic:operator-ux`
- [#13417](https://github.com/zeroclaw-labs/zeroclaw/issues/13417) [Feature]: Introduce Agent Zero as the built-in ZeroClaw setup assistant `enhancement` `web` `quickstart` `topic:operator-ux`
- [#13416](https://github.com/zeroclaw-labs/zeroclaw/issues/13416) [Feature]: Support conversational agent creation with review and confirmation `enhancement` `web` `quickstart` `topic:operator-ux`
- [#13415](https://github.com/zeroclaw-labs/zeroclaw/issues/13415) [Feature]: Generate editable agent personalities from natural-language descriptions `enhancement` `web` `topic:operator-ux`
- [#13414](https://github.com/zeroclaw-labs/zeroclaw/issues/13414) [Feature]: Add an adaptive Mission Control layout for up to four agents `enhancement` `web` `topic:operator-ux`
- [#13413](https://github.com/zeroclaw-labs/zeroclaw/issues/13413) [Tracker]: Agent Mode — Optional simplified WebUI, Agent Zero and Mission Control `web` `quickstart` `type:tracker` `topic:operator-ux`
- [#13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) [Bug]: Concurrent memory stores can exceed `max_entries_per_category` and `max_entries_per_namespace`
- [#13397](https://github.com/zeroclaw-labs/zeroclaw/issues/13397) [Feature]: Support a Podman launcher (remote + pod + storage volume) for the Docker runtime `enhancement`
- [#13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395) [Bug]: Memory stored over RPC with a dotted session_id is not found by that ID after SQLite reopens
- [#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390) [Bug]: With the Markdown memory backend, `memory list` reads `data_dir` and does not show what the agent stored in its workspace

### 🔒 Closed Issues
- [#13410](https://github.com/zeroclaw-labs/zeroclaw/issues/13410) Remove the uncalled DelegateTool::with_originator_chain setter

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,724 · **Open issues:** 1,568 · **Last push:** 36d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,012 · **Open issues:** 132 · **Last push:** 19h ago

### 🐛 New Issues
- [#1395](https://github.com/moltis-org/moltis/issues/1395) [Bug]: Editing a configuration value unexpectedly changes file permissions from 644 to 600 `bug`

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 17d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 43d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 52d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 71d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 79d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 81d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 91d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 99d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 101d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 109d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 12 new
- [[Institute] Scaling Agents](https://www.anthropic.com/institute/scaling-agents) _2026-12-15_
- [[News] Disrupting Deceptive Recruitment Russia](https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia) _2026-12-15_
- [[News] Policy Principles Embedded Evaluators](https://www.anthropic.com/news/policy-principles-embedded-evaluators) _2026-12-15_
- [Physical Ai](https://www.anthropic.com/physical-ai) _2026-12-15_
- [[Physical-Ai] Carnegie Mellon University](https://www.anthropic.com/physical-ai/carnegie-mellon-university) _2026-12-15_
- [[Physical-Ai] Genentech](https://www.anthropic.com/physical-ai/genentech) _2026-12-15_
- [[Physical-Ai] Hhmi Janelia](https://www.anthropic.com/physical-ai/hhmi-janelia) _2026-12-15_
- [[Physical-Ai] Quera Computing](https://www.anthropic.com/physical-ai/quera-computing) _2026-12-15_
- [[Physical-Ai] Tetsuwan Scientific](https://www.anthropic.com/physical-ai/tetsuwan-scientific) _2026-12-15_
- [[Physical-Ai] University Of Washington](https://www.anthropic.com/physical-ai/university-of-washington) _2026-12-15_
- [[Research] Economic Index Data Release December 2026](https://www.anthropic.com/research/economic-index-data-release-december-2026) _2026-12-15_
- [[Research] Economic Index December 2026 Report](https://www.anthropic.com/research/economic-index-december-2026-report) _2026-12-15_

### OpenAI — 2 new
- [[Customer-Stories] Meesho Code Review Codex](https://openai.com/business/customer-stories/meesho-code-review-codex/) _2026-12-16_
- [[Index] Enterprise Ai In 2027](https://openai.com/index/enterprise-ai-in-2027/) _2026-12-16_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [OpenClaw 2026.12.12 brings more reliable agent collaboration, automatic chat summaries for agents and fixes for duplicate notifications](https://reddit.com/r/openclaw/comments/1ylmkbg/openclaw_20261212_brings_more_reliable_agent/) ↑6
- [Need help setting up Siri for instant agent contact](https://reddit.com/r/openclaw/comments/1ylcqug/need_help_setting_up_siri_for_instant_agent/) ↑1

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
