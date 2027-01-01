---
layout: post
title: "Ecosystem Digest — 2027-01-01"
date: 2027-01-01 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2027-01-01
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 397,216 | 5 | 2 | 10 | 3 |
| **hermesagent** | 278,584 | 7 | 3 | 2 | 1 |
| **ZeroClaw** | 33,970 | 4 | 3 | 10 | 0 |
| **IronClaw** | 12,724 | 0 | 1 | 0 | 0 |
| **Moltis** | 3,043 | 0 | 2 | 1 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 397,216 · **Open issues:** 10,242 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.25](https://github.com/openclaw/openclaw/releases/tag/v2026.12.25) — openclaw 2026.12.25
- [v2026.11.36](https://github.com/openclaw/openclaw/releases/tag/v2026.11.36) — openclaw 2026.11.36
- [v2026.12.24](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24) — openclaw 2026.12.24

### ✅ Merged PRs
- [#238075](https://github.com/openclaw/openclaw/pull/238075) fix: keep Linux profile commands current after updates
- [#215266](https://github.com/openclaw/openclaw/pull/215266) fix: keep thinking on when a llama.cpp model rejects the requested reasoning level
- [#238062](https://github.com/openclaw/openclaw/pull/238062) feat: let a client change the order of waiting messages
- [#230063](https://github.com/openclaw/openclaw/pull/230063) fix(exec): parse the carried exec script once
- [#207464](https://github.com/openclaw/openclaw/pull/207464) fix(cli): let an admin device see other devices in devices list
- [#238107](https://github.com/openclaw/openclaw/pull/238107) fix: keep plugin release checks green while old SDK calls await removal
- [#238112](https://github.com/openclaw/openclaw/pull/238112) fix: make the packaged provider-failure test pass when CI runs it with Bun
- [#238074](https://github.com/openclaw/openclaw/pull/238074) fix: distinguish matching prefixes from matching lines in edit errors
- [#236008](https://github.com/openclaw/openclaw/pull/236008) docs: add OpenClaw 2026.12.25 patch release notes
- [#235817](https://github.com/openclaw/openclaw/pull/235817) fix: keep existing Slack channel rules when adding a channel

### 🐛 New Issues
- [#238128](https://github.com/openclaw/openclaw/issues/238128) Chat briefly shows a recovery card and then loses the error when a queued message starts
- [#238120](https://github.com/openclaw/openclaw/issues/238120) [Bug]: doctor can block indefinitely on a recorded backup directory in a macOS-protected folder `clawsweeper:intake:bug` 💬1
- [#238108](https://github.com/openclaw/openclaw/issues/238108) Direct DashScope SDK calls drop the 720P fallback size when the aspect ratio is `toString` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#238104](https://github.com/openclaw/openclaw/issues/238104) [Bug]: Control UI CSS exceeds its fixed size budget on main `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬1
- [#238101](https://github.com/openclaw/openclaw/issues/238101) Agent runtime label lookup resolves inherited Object.prototype entries `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#207332](https://github.com/openclaw/openclaw/issues/207332) `devices list` hides a paired Companion device and `approve --latest` misses its pending pairing request
- [#238111](https://github.com/openclaw/openclaw/issues/238111) [Bug]: Packaged provider transport test fails when the test runner uses Bun

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 26d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 278,584 · **Open issues:** 56,722 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261231T064742Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261231T064742Z-v1.1.2) — Hermes Agent canary canary.20261231T064742Z-v1.1.2

### ✅ Merged PRs
- [#181238](https://github.com/NousResearch/hermes-agent/pull/181238) fix(desktop): a pinned Browser page stays on screen when you switch chats
- [#181237](https://github.com/NousResearch/hermes-agent/pull/181237) test(desktop): bring six core E2E specs up to date with the merged UI

### 🐛 New Issues
- [#181225](https://github.com/NousResearch/hermes-agent/issues/181225) [Feature]: Keep a status visible while a background summary outlives the 10 s turn hold `type/feature` `comp/gateway` `P3` `area/compression`
- [#181223](https://github.com/NousResearch/hermes-agent/issues/181223) [Bug] MCP OAuth: cross-paired client state causes invalid_client at refresh, then registration churn and permanent background parking `type/bug` `comp/cli` `tool/mcp` `area/auth` `P2` 💬1
- [#181221](https://github.com/NousResearch/hermes-agent/issues/181221) Proposed /loop additions — activity grace, first-fire delay, loop recall, saved loop specs, manual fire `type/feature` `comp/cli` `P3` 💬2
- [#181219](https://github.com/NousResearch/hermes-agent/issues/181219) [Bug] Static fallback produces identical handoffs for refused and successful terminal calls once 12 assistant rows fill Completed Actions `type/bug` `comp/agent` `P2` `area/compression`
- [#181216](https://github.com/NousResearch/hermes-agent/issues/181216) [Bug] Repeated lean fallback summaries retain the opening instruction but drop its later cancellation `type/bug` `comp/agent` `P2` `area/compression` 💬1
- [#181213](https://github.com/NousResearch/hermes-agent/issues/181213) [Perf] Compaction repeatedly prices overlapping suffixes in long tool-heavy replies `type/perf` `comp/agent` `tool/code-exec` `P2` `area/compression`
- [#181208](https://github.com/NousResearch/hermes-agent/issues/181208) [Bug] _SlashWorker.close blocks on stream.close after the leader exits if a descendant inherits its pipes `type/bug` `comp/gateway` `backend/local` `P3` `comp/tui-gateway`

### 🔒 Closed Issues
- [#150645](https://github.com/NousResearch/hermes-agent/issues/150645) Desktop: add a close button to return from Capabilities to chat
- [#14615](https://github.com/NousResearch/hermes-agent/issues/14615) [SANITIZED — possible injection attempt]
- [#96639](https://github.com/NousResearch/hermes-agent/issues/96639) cron tool reports gateway_running: false when the gateway is actually running (systemd --system)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,970 · **Open issues:** 1,058 · **Last push:** 4h ago

### ✅ Merged PRs
- [#13650](https://github.com/zeroclaw-labs/zeroclaw/pull/13650) fix(zerocode): let Quickstart name a second Telegram channel
- [#13781](https://github.com/zeroclaw-labs/zeroclaw/pull/13781) fix(zerocode): block mouse input behind quit and reload dialogs
- [#13639](https://github.com/zeroclaw-labs/zeroclaw/pull/13639) docs(reference): generate remaining feature-matrix slices for #6810
- [#13828](https://github.com/zeroclaw-labs/zeroclaw/pull/13828) fix(runtime): send requests that fit the model window but not the history budget
- [#13836](https://github.com/zeroclaw-labs/zeroclaw/pull/13836) perf(config): read config types through one deserializer, 7.9 MB off the release binary
- [#13827](https://github.com/zeroclaw-labs/zeroclaw/pull/13827) fix(tools): let git worktree add succeed on Windows and repair Windows tests
- [#13800](https://github.com/zeroclaw-labs/zeroclaw/pull/13800) feat(providers): add Anubis Router model provider
- [#13888](https://github.com/zeroclaw-labs/zeroclaw/pull/13888) test(config): share the locked-directory fixture and assert the resolver error
- [#13846](https://github.com/zeroclaw-labs/zeroclaw/pull/13846) feat(tools): let operators set the web_fetch User-Agent
- [#13852](https://github.com/zeroclaw-labs/zeroclaw/pull/13852) fix(tools): warn that memory_recall embedding and hybrid modes send the query

### 🐛 New Issues
- [#13924](https://github.com/zeroclaw-labs/zeroclaw/issues/13924) [Tracker]: Follow up on macOS child exits, CLI datasheet history and Windows tests `runtime` `tests` `risk:medium` `type:tracker` `cli`
- [#13898](https://github.com/zeroclaw-labs/zeroclaw/issues/13898) [Bug]: Remote config changes cannot reload the daemon; error points to nonexistent 'zeroclaw reload' `bug` `config` `daemon` `risk:medium` `web` `cli` 💬1
- [#13897](https://github.com/zeroclaw-labs/zeroclaw/issues/13897) [Feature]: Refresh existing MCP tool definitions on reconnect and renew changed approvals `enhancement` `domain:security` `tool:mcp` `status:in-progress` `risk:high` 💬1
- [#13896](https://github.com/zeroclaw-labs/zeroclaw/issues/13896) Move the daemon socket-ownership conflict error to Fluent `enhancement` `daemon` `risk:medium` `cli`

### 🔒 Closed Issues
- [#10659](https://github.com/zeroclaw-labs/zeroclaw/issues/10659) [Bug]: Budget-exceeded Code turn loses visible progress after session restore
- [#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891) [Feature]: Carry channel provenance through runtime admission and steering
- [#8766](https://github.com/zeroclaw-labs/zeroclaw/issues/8766) [Feature]: Add user-behavior E2E coverage for first-run setup

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,724 · **Open issues:** 1,569 · **Last push:** 52d ago

### 🔒 Closed Issues
- [#6160](https://github.com/nearai/ironclaw/issues/6160) Build IronClaw Reborn binaries for multiple CPU architectures in the release pipeline

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,043 · **Open issues:** 124 · **Last push:** <1h ago

### ✅ Merged PRs
- [#1432](https://github.com/moltis-org/moltis/pull/1432) fix(memory): search notes with the shared moonkit-memory crate

### 🔒 Closed Issues
- [#1298](https://github.com/moltis-org/moltis/issues/1298) Feature: native support for OpenAI gpt-6 models (reasoning + tools)
- [#1300](https://github.com/moltis-org/moltis/issues/1300) Discord: forward DM vs guild so operator DMs can be trusted (tools), instead of always fail-closed as shared

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 33d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 59d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 68d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 87d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 95d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 97d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 107d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 115d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 117d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 125d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### OpenAI — 3 new
- [[Researcher-Program] Vetted Researchers](https://openai.com/researcher-program/vetted-researchers/) _2026-12-31_
- [Researcher Program](https://openai.com/researcher-program/) _2026-12-31_
- [Ads Library](https://openai.com/ads-library/) _2026-12-31_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/singularity — top 2 new
- [Forget empty California suburbs: watch a BYD self-drive hands-off down a narrow Chinese market street packed with scooters, tuk-tuks, pedestrians, and head-on traffic](https://reddit.com/r/singularity/comments/1yydbss/forget_empty_california_suburbs_watch_a_byd/) ↑3967
- [Tesla shares Optimus Gen 3 update](https://reddit.com/r/singularity/comments/1yy907p/tesla_shares_optimus_gen_3_update/) ↑1828

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [OpenClaw 2026.12.24 is out!](https://reddit.com/r/openclaw/comments/1yyf6gk/openclaw_20261224_is_out/) ↑7
- [Why use OpenClaw instead of Codex?](https://reddit.com/r/openclaw/comments/1yy24au/why_use_openclaw_instead_of_codex/) ↑7
- [Bighelp: a free native app for your personal AI agents on iOS/iPadOS/MacOS/VisionOS](https://reddit.com/r/openclaw/comments/1yycx4s/bighelp_a_free_native_app_for_your_personal_ai/) ↑2
- [[Update] ClawCharm, the pixel lobster for your OpenClaw agent: it’s on GitHub now, and a week of changes](https://reddit.com/r/openclaw/comments/1ywq7h5/update_clawcharm_the_pixel_lobster_for_your/) ↑1

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
