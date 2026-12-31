---
layout: post
title: "Ecosystem Digest — 2026-12-31"
date: 2026-12-31 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-31
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 397,150 | 9 | 5 | 10 | 0 |
| **hermesagent** | 278,266 | 9 | 4 | 10 | 1 |
| **ZeroClaw** | 33,953 | 6 | 2 | 10 | 0 |
| **IronClaw** | 12,724 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,041 | 1 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 397,150 · **Open issues:** 10,093 · **Last push:** <1h ago

### ✅ Merged PRs
- [#236723](https://github.com/openclaw/openclaw/pull/236723) fix: keep read-only update checks from changing agent database files
- [#234591](https://github.com/openclaw/openclaw/pull/234591) fix(ios): keep daily TestFlight builds coming while Apple reviews an older one
- [#218940](https://github.com/openclaw/openclaw/pull/218940) fix: keep replies working when an unrelated channel reloads
- [#236711](https://github.com/openclaw/openclaw/pull/236711) fix(ai): trim baseUrl in resolveOpenAIClientBaseUrl
- [#231752](https://github.com/openclaw/openclaw/pull/231752) fix(config): resolve role model policy aliases for mixed-case source agents
- [#233375](https://github.com/openclaw/openclaw/pull/233375) fix: keep the latest session model when an earlier run finishes
- [#200759](https://github.com/openclaw/openclaw/pull/200759) fix: keep memory notes that start with a CR or CRLF line break exactly as written
- [#236725](https://github.com/openclaw/openclaw/pull/236725) fix(ios): wait for a usable keyboard in chat screenshot tests
- [#233150](https://github.com/openclaw/openclaw/pull/233150) fix(telegram): keep incoming voice note durations in chat history
- [#232286](https://github.com/openclaw/openclaw/pull/232286) fix: `openclaw agent` turns no longer stop after six minutes of memory flush

### 🐛 New Issues
- [#236746](https://github.com/openclaw/openclaw/issues/236746) Exact-build CI for PR revisions times out during real-Gateway UI tests `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#236744](https://github.com/openclaw/openclaw/issues/236744) [Bug]: Extension relay port is fixed at controlPort+8; a squatted port permanently breaks the Chrome extension and a cdpPort pin needs re-pairing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` `status: ⏳ waiting on maintainer` 💬1
- [#236739](https://github.com/openclaw/openclaw/issues/236739) Worker prompt pin E2E test fails when Project Memory recall is slow `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#236735](https://github.com/openclaw/openclaw/issues/236735) openclaw gateway suspend accepts malformed gateway.suspend.prepare replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` `maturity:stable` 💬1
- [#236731](https://github.com/openclaw/openclaw/issues/236731) Reopening chat downloads an unchanged photo preview again `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#236730](https://github.com/openclaw/openclaw/issues/236730) [Bug]: Android chat stands still for up to a minute when the connection dies silently `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` `status: ⏳ waiting on maintainer` 💬2
- [#236722](https://github.com/openclaw/openclaw/issues/236722) [Bug]: The managed Linux desktop is slow to follow the mouse and keyboard because XFCE display compositing stays on `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬1
- [#236719](https://github.com/openclaw/openclaw/issues/236719) [Bug]: Reload-safe plugin updates still stall on a continuously busy Gateway after #234264 `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬1
- [#236716](https://github.com/openclaw/openclaw/issues/236716) iOS downloads unchanged feature lists when reconnecting `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1

### 🔒 Closed Issues
- [#218910](https://github.com/openclaw/openclaw/issues/218910) [Bug]: A retired channel can block replies through another live channel
- [#233374](https://github.com/openclaw/openclaw/issues/233374) [Bug]: Finishing an earlier model check can undo a newer session choice
- [#236709](https://github.com/openclaw/openclaw/issues/236709) bug(ai): resolveOpenAIClientBaseUrl returns untrimmed baseUrl strings
- [#231968](https://github.com/openclaw/openclaw/issues/231968) [Bug]: CLI agent deletion retains 100 SQLite file descriptors and 69.92 MiB after emptying the trash
- [#227763](https://github.com/openclaw/openclaw/issues/227763) [Bug]: Blank usage-footer messages posted when a follow-up turn yields silently

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 278,266 · **Open issues:** 57,921 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261230T064714Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261230T064714Z-v1.1.2) — Hermes Agent canary canary.20261230T064714Z-v1.1.2

### ✅ Merged PRs
- [#179804](https://github.com/NousResearch/hermes-agent/pull/179804) fix(desktop): project chats can be dragged onto Pinned, removed pins stay removed, and pins keep their order
- [#180430](https://github.com/NousResearch/hermes-agent/pull/180430) fix(quick-entry): buffer state pushes until the quick renderer subscribes
- [#180426](https://github.com/NousResearch/hermes-agent/pull/180426) chore(pm): update signed Windows engine artifact hashes
- [#180470](https://github.com/NousResearch/hermes-agent/pull/180470) fix(ci): PRs no longer stay blocked when the catalog approval check runs out of API budget
- [#180438](https://github.com/NousResearch/hermes-agent/pull/180438) fix(stt): transcribing with only installed tools never starts an ffmpeg download
- [#179829](https://github.com/NousResearch/hermes-agent/pull/179829) fix(desktop): chat tabs can be moved, archived chats offer Unarchive, and tab menus act on the right chat
- [#179524](https://github.com/NousResearch/hermes-agent/pull/179524) fix(ci): an unloadable conftest counts as missing flake telemetry
- [#175560](https://github.com/NousResearch/hermes-agent/pull/175560) fix(approval): forced git checkout, switch and mirror pushes ask first
- [#120926](https://github.com/NousResearch/hermes-agent/pull/120926) fix(approval): ask a person every time before erasing or formatting a disk
- [#179934](https://github.com/NousResearch/hermes-agent/pull/179934) fix(desktop): Market lists every update, the welcome screen waits while you type, and five more small fixes

### 🐛 New Issues
- [#180476](https://github.com/NousResearch/hermes-agent/issues/180476) [Feature]: Support one-click rollback to a specified chat turn in Hermes Agent Desktop, including restoring modified files
- [#180475](https://github.com/NousResearch/hermes-agent/issues/180475) [Feature]: Project-local Markdown slash commands (.hermes/commands and .agents/commands)
- [#180473](https://github.com/NousResearch/hermes-agent/issues/180473) photon: adapter drops the sidecar 503 {"outcome":"hung"} verdict, so the presence watchdog respawn depends on a timeout race
- [#180467](https://github.com/NousResearch/hermes-agent/issues/180467) iOS voice mode: downlink playout delay grows monotonically through a call (~20s after 5 min) — audio-session clock skew vs <audio> element buffer
- [#180463](https://github.com/NousResearch/hermes-agent/issues/180463) [Bug]: apps/mobile renders fenced diff +/- lines in plain default text in both Dark and Light Mode
- [#180462](https://github.com/NousResearch/hermes-agent/issues/180462) [Feature] Desktop Edge TTS voice picker: dynamic catalog grouped by locale
- [#180450](https://github.com/NousResearch/hermes-agent/issues/180450) [Bug]: a running real-profile copy-browser is re-attached without the cookie-purge check — reported "ready" while signed out (Windows, Chrome app-bound cookies) 💬1
- [#180449](https://github.com/NousResearch/hermes-agent/issues/180449) [Bug]: real-profile launch reports "Chromium exited with code 0 during startup" while the copy-browser is up and serving CDP (Windows, Chrome) 💬1
- [#180445](https://github.com/NousResearch/hermes-agent/issues/180445) [Bug]: Redaction masks the auth scheme word in Python header dicts ('token ' + tok -> '***' + tok); compaction feeds the broken code back to the model `bug`

### 🔒 Closed Issues
- [#180420](https://github.com/NousResearch/hermes-agent/issues/180420) [Bug]: backup_config reads the newest backup into memory even when its size already differs
- [#180417](https://github.com/NousResearch/hermes-agent/issues/180417) [Bug]: gateway start hangs when SOUL.md of a served profile is a named pipe
- [#180419](https://github.com/NousResearch/hermes-agent/issues/180419) [Bug]: saving config.yaml searches the whole list for every changed list entry
- [#180418](https://github.com/NousResearch/hermes-agent/issues/180418) [Bug]: expanding ${VAR} in config.yaml takes quadratic time when the braces are not closed

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,953 · **Open issues:** 1,113 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13617](https://github.com/zeroclaw-labs/zeroclaw/pull/13617) refactor(skills): extract crates/zeroclaw-skills from zeroclaw-runtime
- [#13776](https://github.com/zeroclaw-labs/zeroclaw/pull/13776) test(config): verify the exact home path for sandbox deny_read
- [#13772](https://github.com/zeroclaw-labs/zeroclaw/pull/13772) test(channels/discord): verify message splits preserve all content
- [#13767](https://github.com/zeroclaw-labs/zeroclaw/pull/13767) refactor(discord): share the message sender for approvals and gate prompts
- [#13765](https://github.com/zeroclaw-labs/zeroclaw/pull/13765) fix(firmware): discard overlong Arduino serial frames through the delimiter
- [#13661](https://github.com/zeroclaw-labs/zeroclaw/pull/13661) fix(channels): make WeCom health checks side-effect free and errcode-aware
- [#13648](https://github.com/zeroclaw-labs/zeroclaw/pull/13648) feat(observability): fan out process broadcast hooks
- [#13657](https://github.com/zeroclaw-labs/zeroclaw/pull/13657) fix(providers): raise the OpenRouter stream idle bound and name idle timeouts
- [#13640](https://github.com/zeroclaw-labs/zeroclaw/pull/13640) feat(zerocode): parse initialize capabilities and gate the SOP tab
- [#13662](https://github.com/zeroclaw-labs/zeroclaw/pull/13662) fix(channels/whatsapp-web): queue a forced reply outside a voice chat

### 🐛 New Issues
- [#13883](https://github.com/zeroclaw-labs/zeroclaw/issues/13883) [Bug]: Bluesky dispatches unread thread messages newest first `bug`
- [#13881](https://github.com/zeroclaw-labs/zeroclaw/issues/13881) [Docs]:  stability-tiers page from v1.0.0 checklist in #12712 `docs` `type:docs`
- [#13878](https://github.com/zeroclaw-labs/zeroclaw/issues/13878) [Feature]: API key and custom CA support for the external memory reranker
- [#13867](https://github.com/zeroclaw-labs/zeroclaw/issues/13867) [Bug]: SOP Runs page (/runs) is missing page padding `bug`
- [#13865](https://github.com/zeroclaw-labs/zeroclaw/issues/13865) [Bug]: Telegram: broadcast channel posts (`channel_post` updates) are silently dropped `bug` `channel:telegram`
- [#13863](https://github.com/zeroclaw-labs/zeroclaw/issues/13863) ci: Advisory scan failed — 2026-12-30 `security` `risk:high`

### 🔒 Closed Issues
- [#9665](https://github.com/zeroclaw-labs/zeroclaw/issues/9665) fix(channels): make WeCom health checks side-effect free
- [#11539](https://github.com/zeroclaw-labs/zeroclaw/issues/11539) [Bug]: Firejail sandbox fails with Error: Error: invalid --nowheel command line option

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,724 · **Open issues:** 1,570 · **Last push:** 51d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,041 · **Open issues:** 127 · **Last push:** 17h ago

### 🐛 New Issues
- [#1433](https://github.com/moltis-org/moltis/issues/1433) [Bug]: Cron jobs ignore `payload.timeout_secs` `bug`

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 32d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 58d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 67d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 86d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 94d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 96d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 106d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 114d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 116d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 124d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [Kimi K3.2 Is A 335B MoE Model](https://reddit.com/r/LocalLLaMA/comments/1yxjjo8/kimi_k32_is_a_335b_moe_model/) ↑920
- [China Is Reinventing Local AI With a 13W Chip That Packs 24GB of Memory: Should NVIDIA Be Worried?](https://reddit.com/r/LocalLLaMA/comments/1yx803x/china_is_reinventing_local_ai_with_a_13w_chip/) ↑767
- [Meet Unsloth Creative Studio](https://reddit.com/r/LocalLLaMA/comments/1yxc53x/meet_unsloth_creative_studio/) ↑352
- [GLM-5.4 on 8 sparks - Inferact/GLM-5.4-MXFP4-FP8](https://reddit.com/r/LocalLLaMA/comments/1yx8s4l/glm54_on_8_sparks_inferactglm54mxfp4fp8/) ↑269
- [Mistral Vibe Desktop phones home even with fully local inference using Nano](https://reddit.com/r/LocalLLaMA/comments/1yxdobj/mistral_vibe_desktop_phones_home_even_with_fully/) ↑161

### r/singularity — top 2 new
- [Anthropic removes spyware, immediately adds new spyware.](https://reddit.com/r/singularity/comments/1yxbm3l/anthropic_removes_spyware_immediately_adds_new/) ↑7547
- [Anthropic researcher who predicts AI will make nearly everyone permanently unemployable shrugs off public backlash: "We live in a bubble. I won't meet those people."](https://reddit.com/r/singularity/comments/1yxhprp/anthropic_researcher_who_predicts_ai_will_make/) ↑1966

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [OpenClaw won the 2026 FrontierHarness Pioneer Award for making agents proactive](https://reddit.com/r/openclaw/comments/1yxjjv9/openclaw_won_the_2026_frontierharness_pioneer/) ↑31
- [Searching X, LinkedIn and Reddit with OpenClaw](https://reddit.com/r/openclaw/comments/1yxek4e/searching_x_linkedin_and_reddit_with_openclaw/) ↑7
- [Setting up a new project and feeling lost](https://reddit.com/r/openclaw/comments/1yweh5p/setting_up_a_new_project_and_feeling_lost/) ↑4
- [Openclaw for video generation](https://reddit.com/r/openclaw/comments/1yw4d1b/openclaw_for_video_generation/) ↑4
- [How can we safely recover an OpenClaw run that finished its work but was interrupted before closeout? Also reported as bug](https://reddit.com/r/openclaw/comments/1yxmwyy/how_can_we_safely_recover_an_openclaw_run_that/) ↑1

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
