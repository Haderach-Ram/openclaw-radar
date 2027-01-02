---
layout: post
title: "Ecosystem Digest — 2027-01-02"
date: 2027-01-02 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2027-01-02
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 397,268 | 9 | 6 | 10 | 3 |
| **hermesagent** | 278,819 | 6 | 6 | 3 | 3 |
| **ZeroClaw** | 33,994 | 5 | 5 | 10 | 0 |
| **IronClaw** | 12,727 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,046 | 1 | 0 | 1 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 397,268 · **Open issues:** 9,761 · **Last push:** <1h ago

### 🚀 New Releases
- [v2027.1.1-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2027.1.1-beta.1) — openclaw 2027.1.1-beta.1
- [v2026.12.27](https://github.com/openclaw/openclaw/releases/tag/v2026.12.27) — openclaw 2026.12.27
- [v2026.12.26](https://github.com/openclaw/openclaw/releases/tag/v2026.12.26) — openclaw 2026.12.26

### ✅ Merged PRs
- [#238856](https://github.com/openclaw/openclaw/pull/238856) fix: use a team's tool limits in Teams threads
- [#238019](https://github.com/openclaw/openclaw/pull/238019) perf(ios): avoid portrait drawer chat pane updates and unused slide anchors
- [#238129](https://github.com/openclaw/openclaw/pull/238129) fix: keep failed replies readable as the next queued message starts
- [#237890](https://github.com/openclaw/openclaw/pull/237890) fix(logging): keep the Gateway responsive when stdout or stderr is redirected to a log file
- [#217649](https://github.com/openclaw/openclaw/pull/217649) fix(codex): show why a background process failed in cron warnings
- [#238845](https://github.com/openclaw/openclaw/pull/238845) fix(automations): pause automations while their owner has no access
- [#226921](https://github.com/openclaw/openclaw/pull/226921) test(android): share Gateway handshake fixtures across JVM tests
- [#236687](https://github.com/openclaw/openclaw/pull/236687) fix: skip unused image providers when the model can read a screenshot
- [#226210](https://github.com/openclaw/openclaw/pull/226210) fix: keep Stop working when session reads are busy
- [#235223](https://github.com/openclaw/openclaw/pull/235223) fix: keep streamed chat text in place when a tool starts or a reply is saved

### 🐛 New Issues
- [#238862](https://github.com/openclaw/openclaw/issues/238862) Agent settings browser test misses the automatic save after reconnecting `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` 💬1
- [#238858](https://github.com/openclaw/openclaw/issues/238858) Chat Context browser test expects the controls to disappear when only the report is missing `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#238855](https://github.com/openclaw/openclaw/issues/238855) [Bug]: Browser Talk on Gemini Live hides the agent's final answer, even when the call ended before it was spoken `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` `status: ⏳ waiting on maintainer` 💬1
- [#238853](https://github.com/openclaw/openclaw/issues/238853) Dependency checks flag the embedded runner’s Codex harness ID as an unused export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#238852](https://github.com/openclaw/openclaw/issues/238852) [Bug]: Control UI rewind loses the message when clicked twice, or when you type, while the reply is pending `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#238850](https://github.com/openclaw/openclaw/issues/238850) Production export check flags the theme font table used by the iOS generator `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#238844](https://github.com/openclaw/openclaw/issues/238844) Note: browser profile isolation is unclear when the same site is signed in across profiles `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#238831](https://github.com/openclaw/openclaw/issues/238831) [Bug]: Teams DM announcements arrive but delivery stays unknown, causing recurring watchers to repeat alerts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` `status: ⏳ waiting on maintainer` 💬1
- [#238830](https://github.com/openclaw/openclaw/issues/238830) Control UI: Sent message previews take up too much space in chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#238018](https://github.com/openclaw/openclaw/issues/238018) iOS: portrait drawer toggles still trigger chat pane updates and mount unused slide anchors
- [#238128](https://github.com/openclaw/openclaw/issues/238128) Chat briefly shows a recovery card and then loses the error when a queued message starts
- [#237889](https://github.com/openclaw/openclaw/issues/237889) [Bug]: Gateway freezes for seconds at a time when stdout or stderr is redirected to a log file
- [#236686](https://github.com/openclaw/openclaw/issues/236686) Describing a screenshot loads media providers even when the active model handles images
- [#235214](https://github.com/openclaw/openclaw/issues/235214) [Bug]: Chat can repeat streamed text and lose the selection when a tool starts
- [#237540](https://github.com/openclaw/openclaw/issues/237540) [Bug]: A refused reply from an Android notification has to be typed again

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 27d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 278,819 · **Open issues:** 55,559 · **Last push:** <1h ago

### 🚀 New Releases
- [v1.1.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3) — Hermes Agent v1.1.3
- [canary.20270101T192859Z-v1.1.3](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20270101T192859Z-v1.1.3) — Hermes Agent canary canary.20270101T192859Z-v1.1.3
- [canary.20270101T064715Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20270101T064715Z-v1.1.2) — Hermes Agent canary canary.20270101T064715Z-v1.1.2

### ✅ Merged PRs
- [#181372](https://github.com/NousResearch/hermes-agent/pull/181372) feat(stt): voice messages on a Nous subscription move to the free local engine
- [#178486](https://github.com/NousResearch/hermes-agent/pull/178486) feat(market): add Agents marketplace built on profile distributions
- [#181748](https://github.com/NousResearch/hermes-agent/pull/181748) fix(market): follow the plugin catalog for agent plugins

### 🐛 New Issues
- [#181871](https://github.com/NousResearch/hermes-agent/issues/181871) Catalog submission guidance: AuthiChain KeyAI signal-verification plugin
- [#181859](https://github.com/NousResearch/hermes-agent/issues/181859) optional-skills: opencode SKILL.md advertises `opencode pr` PR verbs that defeat gh/git-only no-PR deny floors
- [#181857](https://github.com/NousResearch/hermes-agent/issues/181857) [Bug]: Desktop chained Voice Chat cuts its own replies when the mic hears the speakers (echo barge-in; lowering mic gain fixes it)
- [#181856](https://github.com/NousResearch/hermes-agent/issues/181856) [Feature]: Hermes Light - offer SSH during first-run setup for self-hosted agents
- [#181854](https://github.com/NousResearch/hermes-agent/issues/181854) [Bug]: Desktop - clamped user message flickers on hover (2-line clamp <-> full text, ~32 px jump, ~1 Hz)
- [#181850](https://github.com/NousResearch/hermes-agent/issues/181850) [Bug]: Archiving a canonical "Bot Chat" in the official app irreversibly strips its Bot Chat identity, and Unarchive/Restore cannot undo it

### 🔒 Closed Issues
- [#50913](https://github.com/NousResearch/hermes-agent/issues/50913) [Feature]: File attachments in Hermes Dashboard
- [#146027](https://github.com/NousResearch/hermes-agent/issues/146027) [Bug]: memory tool rejects every call with "Missing required target" — top-level target never reaches the handler
- [#24102](https://github.com/NousResearch/hermes-agent/issues/24102) [Bug]: Hermes-Agent keeps probing non-existent google/gemini-3-flash-preview model when using LM Studio OpenAI-compatible API
- [#102179](https://github.com/NousResearch/hermes-agent/issues/102179) Desktop voice visualizer stays dark in wake-word (backend capture) mode
- [#174387](https://github.com/NousResearch/hermes-agent/issues/174387) [Bug]: Hermes Mobile (iPadOS) — app renders but all buttons are unresponsive on iPad mini (A17 Pro), App Store build
- [#174646](https://github.com/NousResearch/hermes-agent/issues/174646) [Bug]: Mobile app consistently crashes on 4th Gen iPad Pro, OS 27.4

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,994 · **Open issues:** 1,067 · **Last push:** 1h ago

### ✅ Merged PRs
- [#13954](https://github.com/zeroclaw-labs/zeroclaw/pull/13954) fix(release): pass macOS CLI requirements inline to codesign
- [#13948](https://github.com/zeroclaw-labs/zeroclaw/pull/13948) docs(release): add the last three merged changes to the v0.9.2 notes
- [#13939](https://github.com/zeroclaw-labs/zeroclaw/pull/13939) fix(plugins): preserve WASM channel instance during interrupted typing
- [#13882](https://github.com/zeroclaw-labs/zeroclaw/pull/13882) docs(maintainers): add the stability tiers page
- [#13807](https://github.com/zeroclaw-labs/zeroclaw/pull/13807) fix(tools/git): keep spaces in file paths in git_operations diff
- [#13917](https://github.com/zeroclaw-labs/zeroclaw/pull/13917) chore(release): bump version to v0.9.2
- [#13908](https://github.com/zeroclaw-labs/zeroclaw/pull/13908) fix(runtime): localize the local IPC endpoint conflict message
- [#13936](https://github.com/zeroclaw-labs/zeroclaw/pull/13936) fix(web): point the remote reload hint at commands that exist
- [#13922](https://github.com/zeroclaw-labs/zeroclaw/pull/13922) fix(telegram): scope typing refresh to each chat
- [#13916](https://github.com/zeroclaw-labs/zeroclaw/pull/13916) fix(web): prevent sticky save bar from obscuring form controls

### 🐛 New Issues
- [#13946](https://github.com/zeroclaw-labs/zeroclaw/issues/13946) [Feature]: web chat session picker hides channel-backed sessions (Telegram, Slack, ...) `enhancement` `channel` `web` `risk:high`
- [#13942](https://github.com/zeroclaw-labs/zeroclaw/issues/13942) [Feature]: Add opt-in remote KVM microVM backend for CodingCliExecutor (ChronoVM)
- [#13934](https://github.com/zeroclaw-labs/zeroclaw/issues/13934) ci: Advisory scan failed — 2027-01-01 `ci` `security` `risk:high` `type:dependencies`
- [#13927](https://github.com/zeroclaw-labs/zeroclaw/issues/13927) Corporate CLA, Automatio
- [#13924](https://github.com/zeroclaw-labs/zeroclaw/issues/13924) [Tracker]: Follow up on macOS child exits, CLI datasheet history and Windows tests `runtime` `tests` `risk:medium` `type:tracker` `cli`

### 🔒 Closed Issues
- [#13881](https://github.com/zeroclaw-labs/zeroclaw/issues/13881) [Docs]:  stability-tiers page from v1.0.0 checklist in #12712
- [#13896](https://github.com/zeroclaw-labs/zeroclaw/issues/13896) Move the daemon socket-ownership conflict error to Fluent
- [#13522](https://github.com/zeroclaw-labs/zeroclaw/issues/13522) [Bug]: cron_run lacks recursion/self-invocation guard during prompt-cron execution
- [#13898](https://github.com/zeroclaw-labs/zeroclaw/issues/13898) [Bug]: Remote config changes cannot reload the daemon; error points to nonexistent 'zeroclaw reload'
- [#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718) [Bug]: Telegram channel delivers duplicate messages when model emits both tool_call and content

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,727 · **Open issues:** 1,569 · **Last push:** 53d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,046 · **Open issues:** 124 · **Last push:** 2h ago

### ✅ Merged PRs
- [#1434](https://github.com/moltis-org/moltis/pull/1434) feat(agents): add Lumen as an opt-in harness for Moltis

### 🐛 New Issues
- [#1435](https://github.com/moltis-org/moltis/issues/1435) feat(sandbox): ChronoVM bare-metal KVM microVM SandboxBackend (pure Rust, rustls-tls)

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 34d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 60d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 69d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 88d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 96d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 98d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 108d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 116d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 118d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 126d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/singularity — top 2 new
- [What in the actual f*ck is even going on anymore?](https://reddit.com/r/singularity/comments/1yz6lf2/what_in_the_actual_fck_is_even_going_on_anymore/) ↑2239
- [Yann LeCun guesses the AI architecture behind Tesla’s soccer-playing Optimus robots. Elon Musk confirms he’s right and explains how it works.](https://reddit.com/r/singularity/comments/1yz3lih/yann_lecun_guesses_the_ai_architecture_behind/) ↑1103

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Why is openclaw getting hate?](https://reddit.com/r/openclaw/comments/1yyoygu/why_is_openclaw_getting_hate/) ↑11
- [My last PR of 2026 merged 45 minutes before the year ended](https://reddit.com/r/openclaw/comments/1yypxgu/my_last_pr_of_2026_merged_45_minutes_before_the/) ↑7
- [OpenClaw vs Hermes vs Codex: computer use benchmarks](https://reddit.com/r/openclaw/comments/1yz5rlj/openclaw_vs_hermes_vs_codex_computer_use/) ↑3
- [OpenClaw with GPT 6.x is "too safe"](https://reddit.com/r/openclaw/comments/1yz00zy/openclaw_with_gpt_6x_is_too_safe/) ↑3
- [Automnia reimagines OpenClaw orchestration — an entire team at the sound of your voice.](https://reddit.com/r/openclaw/comments/1yz4mzt/automnia_reimagines_openclaw_orchestration_an/) ↑0

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
