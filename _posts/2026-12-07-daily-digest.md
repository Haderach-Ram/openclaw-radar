---
layout: post
title: "Ecosystem Digest — 2026-12-07"
date: 2026-12-07 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-07
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,746 | 15 | 6 | 10 | 1 |
| **hermesagent** | 268,792 | 5 | 2 | 10 | 0 |
| **ZeroClaw** | 33,698 | 5 | 4 | 10 | 0 |
| **IronClaw** | 12,720 | 1 | 0 | 0 | 0 |
| **Moltis** | 2,998 | 4 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,746 · **Open issues:** 9,563 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.4](https://github.com/openclaw/openclaw/releases/tag/v2026.12.4) — openclaw 2026.12.4

### ✅ Merged PRs
- [#214118](https://github.com/openclaw/openclaw/pull/214118) fix: keep the Gateway port when rerunning the Windows installer
- [#214384](https://github.com/openclaw/openclaw/pull/214384) fix(outbound): record a same-chat message-tool send under the run session
- [#214314](https://github.com/openclaw/openclaw/pull/214314) fix: restore automation stale-save CI checks
- [#214275](https://github.com/openclaw/openclaw/pull/214275) fix(steering): offer only human ingress as a collaborative steering caller
- [#214199](https://github.com/openclaw/openclaw/pull/214199) feat(ios): comment on the open image in chat
- [#214395](https://github.com/openclaw/openclaw/pull/214395) fix(gateway): apply a role's agent list in the agent workspace and memory resolvers
- [#214281](https://github.com/openclaw/openclaw/pull/214281) fix: reject vulnerable pnpm in untrusted Crabbox builds
- [#214385](https://github.com/openclaw/openclaw/pull/214385) perf(workers): skip model-profile startup for prepared turns
- [#214382](https://github.com/openclaw/openclaw/pull/214382) fix(ui): preserve the first cloud prompt during placement startup
- [#214383](https://github.com/openclaw/openclaw/pull/214383) fix(workers): keep first turns queued during prepared claims

### 🐛 New Issues
- [#214422](https://github.com/openclaw/openclaw/issues/214422) [Bug]: Side chat answers non-English questions in English (or randomly mixed) because its prompt hardcodes American English `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214419](https://github.com/openclaw/openclaw/issues/214419) Restore separate model and effort controls in the mobile chat composer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214418](https://github.com/openclaw/openclaw/issues/214418) [Bug]: Core OpenAI-compatible speech helper has no isConfiguredAsync, so every Gateway start logs the SpeechProviderPlugin.isConfigured deprecation (OpenRouter, DeepInfra) `bug` `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214417](https://github.com/openclaw/openclaw/issues/214417) [Bug]: Control UI retries cron.acknowledgeFailure for a deleted automation on every connection, forever `bug` `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214412](https://github.com/openclaw/openclaw/issues/214412) [Bug]: Live `session_state` turns are invisible to `sessions.describe` and `sessions.list` because `runInDetachedAsyncContext` drops the Gateway context resolver `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` `clawsweeper:bulk-filed` 💬2
- [#214411](https://github.com/openclaw/openclaw/issues/214411) iOS: Cached history waits for unrelated work when switching chats `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `maturity:stable` `impact:ux-friction` 💬1
- [#214410](https://github.com/openclaw/openclaw/issues/214410) Dependency checks fail on main for an unused process registry export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214409](https://github.com/openclaw/openclaw/issues/214409) Telegram: reactions to the bot's own text replies are dropped in forum topics and land in the base DM session in threaded private chats `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:session-state` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#214407](https://github.com/openclaw/openclaw/issues/214407) [Bug]: Resuming a grandchild returns a private worker's waiting reply instead of its finished review `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#214404](https://github.com/openclaw/openclaw/issues/214404) [Feature]: pass requester into the after_tool_call hook context `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214403](https://github.com/openclaw/openclaw/issues/214403) Update failure: database-schema-preflight (2026.11.2) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#214402](https://github.com/openclaw/openclaw/issues/214402) Mobile model picker loses draft focus after searching and switching tabs `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214400](https://github.com/openclaw/openclaw/issues/214400) iOS cold launch blocks the main thread on EventKit and Keychain reads `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214399](https://github.com/openclaw/openclaw/issues/214399) [Bug]: Skill Workshop learning state pill overlaps hub tab labels on phones in the native apps `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214398](https://github.com/openclaw/openclaw/issues/214398) Bug: queued Discord answers lose their reply link in all mode `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#214117](https://github.com/openclaw/openclaw/issues/214117) Rerunning the Windows installer moves a Gateway off its custom port
- [#155602](https://github.com/openclaw/openclaw/issues/155602) [Bug]: Side chat hardcodes American English instead of following the user’s language
- [#210119](https://github.com/openclaw/openclaw/issues/210119) [Bug]: message-tool progress send to the source conversation is recorded twice (automation-result + delivery-mirror rows), WebChat shows it twice
- [#214405](https://github.com/openclaw/openclaw/issues/214405) [Feature]: message_sent hook: expose all provider message ids for a multi-part reply
- [#214251](https://github.com/openclaw/openclaw/issues/214251) [Feature]: iOS chat: long replies need a reading rhythm
- [#214140](https://github.com/openclaw/openclaw/issues/214140) [Feature]: Comment on the open image in iOS chat

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 1d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬89 · 3d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 268,792 · **Open issues:** 54,493 · **Last push:** <1h ago

### ✅ Merged PRs
- [#165255](https://github.com/NousResearch/hermes-agent/pull/165255) fix(desktop): open Terminal deck on apply and preserve dedicated bottom-row zones (HADESK-461)
- [#164792](https://github.com/NousResearch/hermes-agent/pull/164792) feat(desktop, gateway): surface active work and wait controls during backend updates
- [#165118](https://github.com/NousResearch/hermes-agent/pull/165118) feat(tests): cap vitest workers machine-wide with a shared slot pool
- [#165156](https://github.com/NousResearch/hermes-agent/pull/165156) fix(desktop): keep the Portal composer placeholder off IME preedit (HADESK-431)
- [#165157](https://github.com/NousResearch/hermes-agent/pull/165157) fix(desktop): new chat opens a tab when main already has a chat (HADESK-437)
- [#165173](https://github.com/NousResearch/hermes-agent/pull/165173) fix(desktop): add Screen heading and center preview on agent Overview (HADESK-276)
- [#165174](https://github.com/NousResearch/hermes-agent/pull/165174) fix(desktop): expose all 6 chat text-size presets on Appearance overview (HADESK-306)
- [#165117](https://github.com/NousResearch/hermes-agent/pull/165117) feat(gateway): sessions-only mode for the dashboard relay on-demand gateway
- [#165115](https://github.com/NousResearch/hermes-agent/pull/165115) feat(webapp): open the Webapp on the first try
- [#165116](https://github.com/NousResearch/hermes-agent/pull/165116) feat(cli): show who owns chat sessions in hermes doctor and hermes status

### 🐛 New Issues
- [#165262](https://github.com/NousResearch/hermes-agent/issues/165262) [Bug]: Desktop New session ignores the selected profile when a default profile is set `type/bug` `P2` `comp/desktop` `area/sessions` `area/profiles` `desktop/settings` `desktop/sessions`
- [#165251](https://github.com/NousResearch/hermes-agent/issues/165251) [Bug]: kanban stop-guard false protocol_violation after context compression prunes the terminal handoff call `type/bug` `comp/agent` `tool/file` `P2` `area/sessions` `area/compression`
- [#165247](https://github.com/NousResearch/hermes-agent/issues/165247) [Bug]: Reconnect defect class on dashboard/desktop: 40 s single-strike keepalive kills, 45 s path-loss blind window, multi-round-trip re-handshake, no 304s (measured; fix in #156305) `type/perf` `comp/cli` `comp/gateway` `P2` `area/sessions` `comp/tui-gateway` `area/webapp`
- [#165241](https://github.com/NousResearch/hermes-agent/issues/165241) [Bug]: Desktop redesign — agent Memory and Instructions pages have no reliable way back `type/bug` `P2` `comp/desktop` `area/webapp`
- [#165240](https://github.com/NousResearch/hermes-agent/issues/165240) [Feature/compatibility] Responses API client-owned tool loop for Codex Desktop: HTTP 400 on function_call_output `type/feature` `comp/gateway` `P2`

### 🔒 Closed Issues
- [#165066](https://github.com/NousResearch/hermes-agent/issues/165066) [Bug]: Gateway fails to start — bundled Git's GNU whoami.exe shadows Windows whoami
- [#149408](https://github.com/NousResearch/hermes-agent/issues/149408) [Bug]: Desktop — a bot's Bot Chat row shows "finished — unread" when another of its sessions advanced

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,698 · **Open issues:** 1,255 · **Last push:** 4h ago

### ✅ Merged PRs
- [#13053](https://github.com/zeroclaw-labs/zeroclaw/pull/13053) feat(web): show memory backend selector state in the agent drawer 
- [#13034](https://github.com/zeroclaw-labs/zeroclaw/pull/13034) fix(web): keep scheduled tasks usable when deletion fails
- [#13033](https://github.com/zeroclaw-labs/zeroclaw/pull/13033) fix(update): respect release version precedence
- [#13032](https://github.com/zeroclaw-labs/zeroclaw/pull/13032) fix(zerocode): clean active clipboard files in both panes on disconnect
- [#13027](https://github.com/zeroclaw-labs/zeroclaw/pull/13027) fix(zerocode): fit file browser paths without splitting Unicode
- [#13026](https://github.com/zeroclaw-labs/zeroclaw/pull/13026) fix(memory): bind PostgreSQL recall dates as text
- [#13025](https://github.com/zeroclaw-labs/zeroclaw/pull/13025) fix(memory): handle unlimited SQLite recall results
- [#13024](https://github.com/zeroclaw-labs/zeroclaw/pull/13024) fix(web): keep stopped SOP runs out of the active list
- [#13023](https://github.com/zeroclaw-labs/zeroclaw/pull/13023) fix(zerocode): preserve attachments after an invalid detach index
- [#13021](https://github.com/zeroclaw-labs/zeroclaw/pull/13021) fix(web): ignore stale agent Skills reloads

### 🐛 New Issues
- [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119) [Bug]: channel breadcrumb record stays `true` after the first history row stops being the trim marker `bug`
- [#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116) [Bug]: glob_search skips its absolute-pattern gate for ~/… and drive-letter (C:\…) patterns
- [#13107](https://github.com/zeroclaw-labs/zeroclaw/issues/13107) [Feature]: Retire `runtime.kind = "cloudflare"` and refuse unknown runtime kinds `enhancement`
- [#13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094) [Bug]: Tool schema cleaning drops constraints beside anyOf and oneOf `bug` `provider` 💬1
- [#13088](https://github.com/zeroclaw-labs/zeroclaw/issues/13088) [Feature]: Telegram: topic-only trusted_groups entries `enhancement` 💬2

### 🔒 Closed Issues
- [#12969](https://github.com/zeroclaw-labs/zeroclaw/issues/12969) [Feature]: Clarify memory backend labels for inert per-agent selectors
- [#12746](https://github.com/zeroclaw-labs/zeroclaw/issues/12746) [Bug]: Chat message box doesn't get focus back when a turn ends after the page reconnected
- [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956) [Bug]: An empty skill directory left by a stopped attempt blocks that skill name for good
- [#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) [Bug]: An empty channel section in a config with no schema_version becomes a broken default alias

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,720 · **Open issues:** 1,576 · **Last push:** 27d ago

### 🐛 New Issues
- [#8176](https://github.com/nearai/ironclaw/issues/8176) feat: add OpenAny as a built-in OpenAI-compatible LLM provider

---
## Moltis (`moltis-org/moltis`)
**Stars:** 2,998 · **Open issues:** 140 · **Last push:** <1h ago

### 🐛 New Issues
- [#1332](https://github.com/moltis-org/moltis/issues/1332) [Bug]: openai-codex provider sends no prompt_cache_key, prompt cache almost never hits on gpt-6.2 models 💬1
- [#1326](https://github.com/moltis-org/moltis/issues/1326) MCP client only speaks protocol 2024-11-05; servers requiring 2025-06-18+ reject initialize (e.g. Basecamp)
- [#1303](https://github.com/moltis-org/moltis/issues/1303) [SANITIZED — possible injection attempt]
- [#245](https://github.com/moltis-org/moltis/issues/245) fix(tls): h2 in ALPN breaks WebSocket — browser negotiates h2, WS upgrade returns 405 💬2

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 8d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 34d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 43d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 62d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 70d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 72d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 82d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 90d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 92d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 100d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [[Release] Qwen4 35B A3B GSQ-RCO](https://reddit.com/r/LocalLLaMA/comments/1ye58hn/release_qwen4_35b_a3b_gsqrco/) ↑946
- [Which Qwen4-35B-A3B should you run? I tested BF16, FP8, Strata and a Unsloth GGUF on the same benchmarks](https://reddit.com/r/LocalLLaMA/comments/1yedmpg/which_qwen435ba3b_should_you_run_i_tested_bf16/) ↑450

### r/singularity — top 5 new
- [If AI is already creating this much leverage in 2026, I genuinely can't imagine where we'll be by the end of 2027](https://reddit.com/r/singularity/comments/1ye7hxf/if_ai_is_already_creating_this_much_leverage_in/) ↑1026
- [Tencent solves 65 unsolved math problems with open-weight models and traces](https://reddit.com/r/singularity/comments/1yeg2u8/tencent_solves_65_unsolved_math_problems_with/) ↑609
- [Axios: The US Government Is Already Secretly Heavily Regulating AI, And Has Already Blocked The Release Of Several Models](https://reddit.com/r/singularity/comments/1yeibh4/axios_the_us_government_is_already_secretly/) ↑569
- [Dario Amodei Predicted AI Will Compress 50-100 Years Of Scientific Progress Into The Next 5-10 Years. AI Has Already Compressed 25 Years Of Progress In Math Into Just 6 Months](https://reddit.com/r/singularity/comments/1ye6yr9/dario_amodei_predicted_ai_will_compress_50100/) ↑417
- [Three days after asking OpenAI and Anthropic to pause cryptography work, the NSA is now considering mandatory security clearances for AI staff and first access to code-breaking findings (Reuters)](https://reddit.com/r/singularity/comments/1yelu8c/three_days_after_asking_openai_and_anthropic_to/) ↑388

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw
_No new posts since the last digest. Most recent:_
- [How did you get OpenClaw to actually listen to you?](https://reddit.com/r/openclaw/comments/1yd15ly/how_did_you_get_openclaw_to_actually_listen_to_you/) ↑3

### X — @openclaw
- [frictionless claw](https://x.com/openclaw/status/2129423427564192022) ↑0 🔁0 · recent
- [Tencent joins the OpenClaw Foundation's growing list of donors. We thank them for their continued support of open-source](https://x.com/openclaw/status/2129415357131845854) ↑0 🔁0 · recent


### X — @steipete
_No new tweets since the last digest. Most recent:_
- [bitter lesson strikes again. Latest gen models don’t need my clis anymore, they just crack open sqlite without issues.](https://x.com/steipete/status/2129344796506657146)
---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
