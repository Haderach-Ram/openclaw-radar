---
layout: post
title: "Ecosystem Digest — 2026-12-21"
date: 2026-12-21 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-21
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,535 | 3 | 2 | 10 | 0 |
| **hermesagent** | 274,907 | 11 | 8 | 10 | 3 |
| **ZeroClaw** | 33,846 | 7 | 2 | 10 | 0 |
| **IronClaw** | 12,727 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,029 | 2 | 1 | 5 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,535 · **Open issues:** 10,682 · **Last push:** <1h ago

### ✅ Merged PRs
- [#229153](https://github.com/openclaw/openclaw/pull/229153) fix: resume waiting recurring automations when idle-only is turned off
- [#229161](https://github.com/openclaw/openclaw/pull/229161) fix(test): settle memory samples before counting timers
- [#229165](https://github.com/openclaw/openclaw/pull/229165) fix(sessions): accept restaged inbound media on redelivery
- [#229139](https://github.com/openclaw/openclaw/pull/229139) fix: keep edits to quoted Discord DMs while replies are batching
- [#229175](https://github.com/openclaw/openclaw/pull/229175) fix(ci): model scoped Browser control status in sidebar test
- [#226263](https://github.com/openclaw/openclaw/pull/226263) improve: stop packaging a second Gateway client for native hooks
- [#228972](https://github.com/openclaw/openclaw/pull/228972) fix(crabbox): keep long-running commands recoverable after the initial wait
- [#228946](https://github.com/openclaw/openclaw/pull/228946) fix: stop reporting a failed script when Codex pauses a turn
- [#228938](https://github.com/openclaw/openclaw/pull/228938) fix: reopen Home after access is restored while offline
- [#228910](https://github.com/openclaw/openclaw/pull/228910) fix: avoid scanning unrelated logs when acknowledging trajectory exports

### 🐛 New Issues
- [#229190](https://github.com/openclaw/openclaw/issues/229190) [Bug]: Deleting a session leaves its sidebar pin, and dead pins eventually block new ones `clawsweeper:intake:bug` 💬1
- [#229180](https://github.com/openclaw/openclaw/issues/229180) [Bug]: Retained Browser sidebar E2E fails on initial empty open `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#229158](https://github.com/openclaw/openclaw/issues/229158) [Feature]: Keep a pinned main-session pane at its split width when opening other sessions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#222269](https://github.com/openclaw/openclaw/issues/222269) Codex: rejected gateway_exec call followed by sessions_yield triggers a false Telegram failure
- [#218408](https://github.com/openclaw/openclaw/issues/218408) Control UI startup requests models through a main session hidden from the signed-in operator

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 15d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬92 · 8d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 274,907 · **Open issues:** 57,946 · **Last push:** <1h ago

### 🚀 New Releases
- [v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8) — Hermes Agent v1.0.8
- [canary.20261220T080916Z-v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261220T080916Z-v1.0.8) — Hermes Agent canary canary.20261220T080916Z-v1.0.8
- [canary.20261220T064359Z-v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261220T064359Z-v1.0.7) — Hermes Agent canary canary.20261220T064359Z-v1.0.7

### ✅ Merged PRs
- [#173741](https://github.com/NousResearch/hermes-agent/pull/173741) fix(desktop): New chat opens even when the saved model cannot use Persistent
- [#173751](https://github.com/NousResearch/hermes-agent/pull/173751) Desktop chat follows your next send after a small scroll up
- [#173746](https://github.com/NousResearch/hermes-agent/pull/173746) Desktop: replies and finished tools stay in order after resuming a corrected chat
- [#170961](https://github.com/NousResearch/hermes-agent/pull/170961) fix(desktop): voice input goes to one chat at a time, across tabs, splits and windows
- [#173713](https://github.com/NousResearch/hermes-agent/pull/173713) fix(desktop): archived chats stay hidden inside projects and in expanded lists
- [#173788](https://github.com/NousResearch/hermes-agent/pull/173788) Desktop draws a reply that ran in a background chat once after the next turn (salvage #162080)
- [#173773](https://github.com/NousResearch/hermes-agent/pull/173773) fix(desktop): fewer SSH retries when a remote gateway is overloaded
- [#172887](https://github.com/NousResearch/hermes-agent/pull/172887) fix(desktop): keep what the agent wrote in view when a turn folds into "Worked for"
- [#161113](https://github.com/NousResearch/hermes-agent/pull/161113) fix(desktop): a pinned SSH machine shows one agent, not one row per remote profile
- [#173739](https://github.com/NousResearch/hermes-agent/pull/173739) fix(files): file search works from the Microsoft Store terminal

### 🐛 New Issues
- [#173895](https://github.com/NousResearch/hermes-agent/issues/173895) `session.info` snapshots and agent-less fallback replies omit `stored_session_id`, forcing clients to guess admission-receipt identity `type/bug` `comp/gateway` `P2` `area/sessions` `comp/tui-gateway`
- [#173887](https://github.com/NousResearch/hermes-agent/issues/173887) [Setup]:  Desktop 1.0.8 macOS plugin installer import error after reinstall `type/bug` `comp/tools` `P2` `os/macos` 💬1
- [#173879](https://github.com/NousResearch/hermes-agent/issues/173879) Feature request: Add an opt-in, agent-writable working notebook `type/feature` `comp/agent` `comp/tools` `tool/file` `tool/memory` `P3`
- [#173878](https://github.com/NousResearch/hermes-agent/issues/173878) Request assembly re-clones and re-sanitizes the entire history in ~10 passes on every API call `type/perf` `comp/agent` `P2`
- [#173874](https://github.com/NousResearch/hermes-agent/issues/173874) Agent-caused data loss: raw SQLite writes to live Chrome Default profile corrupted user's Cookies/sessions `type/bug` `comp/tools` `tool/terminal` `tool/file` `tool/skills` `backend/local` `P2` `area/profiles`
- [#173872](https://github.com/NousResearch/hermes-agent/issues/173872) [Bug]: Group Chat: host-wide 16 MiB event budget fills with no warning, is undocumented, and sits far below the 256 MB per-room limit `type/bug` `comp/gateway` `area/config` `P2`
- [#173871](https://github.com/NousResearch/hermes-agent/issues/173871) Bug: elevenlabs-live voice assistant speaks delegated replies twice in a row `type/bug` `comp/agent` `tool/delegate` `tool/tts` `P3`
- [#173870](https://github.com/NousResearch/hermes-agent/issues/173870) [Feature]: Visibility-gate/consolidate Desktop background polling timers and reduce backdrop-filter GPU overdraw on live chat surfaces `type/feature` `P3` `comp/desktop` `desktop/chat`
- [#173869](https://github.com/NousResearch/hermes-agent/issues/173869) [Feature]: Incremental streaming markdown preprocessing and fast-path for unclosed tail blocks in Desktop `type/feature` `P3` `comp/desktop` `area/streaming` `desktop/chat`
- [#173868](https://github.com/NousResearch/hermes-agent/issues/173868) [Bug]: Desktop mid-session UI freezes caused by synchronous I/O and execFileSync/execSync calls on the Electron main process `type/bug` `P2` `comp/desktop` `os/windows` `desktop/shell`
- [#173866](https://github.com/NousResearch/hermes-agent/issues/173866) hermes update deadlocks at pre-upgrade gate on desktop-managed install: pause marker written to wrong HERMES_HOME, gateway never receives the stop, 'restart still owed' on every update `type/bug` `comp/cli` `P3` `area/install-update` `os/macos`

### 🔒 Closed Issues
- [#173647](https://github.com/NousResearch/hermes-agent/issues/173647) [Bug]: Desktop: New chat refused with invalid_params while the main-pane chat is on Persistent and the saved model pick is another model
- [#140954](https://github.com/NousResearch/hermes-agent/issues/140954) [Bug]: Desktop voice conversation mode listens and submits in all open sessions, not just the focused one
- [#173378](https://github.com/NousResearch/hermes-agent/issues/173378) [Bug]: scrolling
- [#173399](https://github.com/NousResearch/hermes-agent/issues/173399) [Bug]: Desktop: a tool call finished before a correction disappears when the chat is resumed and never comes back
- [#173398](https://github.com/NousResearch/hermes-agent/issues/173398) [Bug]: Desktop: after resuming a chat that had another correction, the earlier reply shows twice and the final answer appears above and below the correction
- [#172434](https://github.com/NousResearch/hermes-agent/issues/172434) [Bug]: Desktop draws a reply that ran in a background tab twice after the next turn
- [#173356](https://github.com/NousResearch/hermes-agent/issues/173356) gateway attach --start --json emits nothing and overruns --timeout under load; desktop retries into a fork storm
- [#172222](https://github.com/NousResearch/hermes-agent/issues/172222) Desktop over SSH: `gateway tickets --serve` respawn loop overloads small hosts and starves the gateway

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,846 · **Open issues:** 1,152 · **Last push:** <1h ago

### ✅ Merged PRs
- [#11403](https://github.com/zeroclaw-labs/zeroclaw/pull/11403) perf(providers): pin Codex prompt-cache affinity to the conversation
- [#13537](https://github.com/zeroclaw-labs/zeroclaw/pull/13537) docs(runtime): propose a placement exception for scheduled dispatch jitter
- [#13527](https://github.com/zeroclaw-labs/zeroclaw/pull/13527) docs(mcp): add optional Health Vietnam public health lookup example
- [#13528](https://github.com/zeroclaw-labs/zeroclaw/pull/13528) feat(tools): add Context.dev as an opt-in keyless web search provider
- [#13531](https://github.com/zeroclaw-labs/zeroclaw/pull/13531) feat(shell): expose Throng 0.6.0 verification evidence
- [#13478](https://github.com/zeroclaw-labs/zeroclaw/pull/13478) feat(providers): add Hopscotch model provider
- [#13298](https://github.com/zeroclaw-labs/zeroclaw/pull/13298) fix(zerocode): deny string_slice and fix two char-boundary panics
- [#13536](https://github.com/zeroclaw-labs/zeroclaw/pull/13536) test(windows): make video fallback and rollback fixtures portable
- [#11869](https://github.com/zeroclaw-labs/zeroclaw/pull/11869) feat(tools): add opt-in task-owned SSH transport reuse
- [#13525](https://github.com/zeroclaw-labs/zeroclaw/pull/13525) docs(runtime): record cron delivery exception

### 🐛 New Issues
- [#13540](https://github.com/zeroclaw-labs/zeroclaw/issues/13540) [Bug]: Channel hot reload drops the resolved data directory
- [#13539](https://github.com/zeroclaw-labs/zeroclaw/issues/13539) [Bug]: Agentic delegate exposes a model switch it cannot apply
- [#13534](https://github.com/zeroclaw-labs/zeroclaw/issues/13534) [Feature]: Chat-first web UI mode, with operator pages one step away
- [#13533](https://github.com/zeroclaw-labs/zeroclaw/issues/13533) [SANITIZED — possible injection attempt]
- [#13521](https://github.com/zeroclaw-labs/zeroclaw/issues/13521) [Bug]: HEARTBEAT_OK is still sent verbatim on wechat heartbeat and prompt-cron delivery 💬1
- [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) ZeroClaw says a scheduled reminder will reach my chat when it has no delivery destination `bug` 💬2
- [#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390) [Bug]: With the Markdown memory backend, `memory list` reads `data_dir` and does not show what the agent stored in its workspace `bug` `topic:memory` 💬1

### 🔒 Closed Issues
- [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) [Feature]: Merge split inbound messages reliably (per-channel debounce and attachment-preserving batches)
- [#12489](https://github.com/zeroclaw-labs/zeroclaw/issues/12489) [Bug]: cron scheduler waits for the whole due batch, so one long agent job delays all other cron jobs

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,727 · **Open issues:** 1,568 · **Last push:** 41d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,029 · **Open issues:** 118 · **Last push:** 6h ago

### ✅ Merged PRs
- [#1412](https://github.com/moltis-org/moltis/pull/1412) fix(ios): keep DigitalOcean onboarding in the app and recover interrupted saves
- [#1411](https://github.com/moltis-org/moltis/pull/1411) fix(ios): prevent DigitalOcean pairing timeouts on cold gateway starts
- [#1409](https://github.com/moltis-org/moltis/pull/1409) feat(ios): harden DigitalOcean cloud-init and add 6-step post-deploy onboarding
- [#1408](https://github.com/moltis-org/moltis/pull/1408) style(website): refresh OpenGraph and Twitter social preview cards
- [#1407](https://github.com/moltis-org/moltis/pull/1407) feat(ios): wire 6-category gateway settings into live app and Demo Mode

### 🐛 New Issues
- [#1413](https://github.com/moltis-org/moltis/issues/1413) One install line points to a PyPI name not owned by the tool (quarantined placeholder)
- [#1410](https://github.com/moltis-org/moltis/issues/1410) [Bug]: Tool call `function.name` replaced by session metadata — "unknown tool: _accept_language" `bug`

### 🔒 Closed Issues
- [#1414](https://github.com/moltis-org/moltis/issues/1414) One install line points to a PyPI name not owned by the tool (quarantined placeholder)

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 22d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 48d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 57d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 76d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 84d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 86d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 96d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 104d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 106d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 114d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [Claude also sabotaged my inference engine, Tintero](https://reddit.com/r/LocalLLaMA/comments/1ypebvq/claude_also_sabotaged_my_inference_engine_tintero/) ↑1328
- [This is how small a TTS can be. Entire model fits in a single QR . It's 9000 numbers or just 2.8 kB](https://reddit.com/r/LocalLLaMA/comments/1ypiq8v/this_is_how_small_a_tts_can_be_entire_model_fits/) ↑1249

### r/singularity — top 5 new
- [Something strange going on on instagram](https://reddit.com/r/singularity/comments/1ypagxa/something_strange_going_on_on_instagram/) ↑8500
- [Timothée Chalamet goes off-script at SNL goodnights and warns of AI threat](https://reddit.com/r/singularity/comments/1yp8oyq/timothée_chalamet_goes_offscript_at_snl/) ↑8389
- [Is that actually true, or is GPT-6.3 Astra wrong?"](https://reddit.com/r/singularity/comments/1yn04zq/is_that_actually_true_or_is_gpt63_astra_wrong/) ↑4079
- [Astra models will be able to read our minds.](https://reddit.com/r/singularity/comments/1ypfhu8/astra_models_will_be_able_to_read_our_minds/) ↑2131
- [Over 550 Github repos adopted MITNC license in under 17 hours](https://reddit.com/r/singularity/comments/1yp89xd/over_550_github_repos_adopted_mitnc_license_in/) ↑1776

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Give your agent access to Linux GUI apps, even on a headless VPS](https://reddit.com/r/openclaw/comments/1ypj4l3/give_your_agent_access_to_linux_gui_apps_even_on/) ↑11
- [My openclaw customizes my iPhone widgets and post updates to it](https://reddit.com/r/openclaw/comments/1ypryh0/my_openclaw_customizes_my_iphone_widgets_and_post/) ↑7
- [Does anyone have a pre-12/16 Intel Mac DMG?](https://reddit.com/r/openclaw/comments/1ypmjm5/does_anyone_have_a_pre1216_intel_mac_dmg/) ↑2
- [Let your OpenClaw post to 11 social networks: my open-source social media server with MCP](https://reddit.com/r/openclaw/comments/1yph6ab/let_your_openclaw_post_to_11_social_networks_my/) ↑2
- [Does giving agents a detailed backstory improve their performance?](https://reddit.com/r/openclaw/comments/1ypk2zj/does_giving_agents_a_detailed_backstory_improve/) ↑0

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
