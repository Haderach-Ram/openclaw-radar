---
layout: post
title: "Ecosystem Digest — 2026-12-27"
date: 2026-12-27 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-27
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,876 | 7 | 5 | 10 | 0 |
| **hermesagent** | 276,468 | 6 | 1 | 4 | 2 |
| **ZeroClaw** | 33,923 | 2 | 2 | 10 | 0 |
| **IronClaw** | 12,725 | 1 | 0 | 0 | 0 |
| **Moltis** | 3,038 | 1 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,876 · **Open issues:** 10,311 · **Last push:** <1h ago

### ✅ Merged PRs
- [#233782](https://github.com/openclaw/openclaw/pull/233782) fix(ui): stop open Control UI tabs from getting stuck on the old version after an update
- [#233775](https://github.com/openclaw/openclaw/pull/233775) fix(test): keep the sidebar reload check from blocking itself
- [#233770](https://github.com/openclaw/openclaw/pull/233770) fix: keep an on-exit automation's working directory when you edit its command
- [#233734](https://github.com/openclaw/openclaw/pull/233734) fix: show one Notifications row per person when several messages wait for review
- [#232605](https://github.com/openclaw/openclaw/pull/232605) fix: apply new A2A agent routes without a Gateway restart
- [#233685](https://github.com/openclaw/openclaw/pull/233685) fix: keep cron announcements and background model usage in their traces
- [#233545](https://github.com/openclaw/openclaw/pull/233545) fix: show command output recovered after a restart as a collapsed, readable block
- [#233326](https://github.com/openclaw/openclaw/pull/233326) fix: let Windows contributors check docs formatting without exceeding the command line limit
- [#233715](https://github.com/openclaw/openclaw/pull/233715) fix: keep plugin data from before a compaction in subagent forks
- [#233741](https://github.com/openclaw/openclaw/pull/233741) fix(test): wait for iOS gateway setup to close before checking touch readiness

### 🐛 New Issues
- [#233796](https://github.com/openclaw/openclaw/issues/233796) ACP turn cancelled at the 300-second timeout while the backend was still active `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬1
- [#233792](https://github.com/openclaw/openclaw/issues/233792) [Docs Bug]: Open WebUI setup leaves out the settings that stop it from filling OpenClaw with extra chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#233791](https://github.com/openclaw/openclaw/issues/233791) [Bug]: On a phone, Back leaves your chat instead of closing the menu, and the menu stays open `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#233790](https://github.com/openclaw/openclaw/issues/233790) [Bug]: /v1/chat/completions adds the whole conversation again with every message in a continued chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#233789](https://github.com/openclaw/openclaw/issues/233789) [Bug]: A picture sent through /v1/chat/completions shows the question twice in the chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#233788](https://github.com/openclaw/openclaw/issues/233788) [Bug]: Search shows an excerpt that stops before the word you searched for `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#233766](https://github.com/openclaw/openclaw/issues/233766) [Bug]: PostgreSQL sessions of a Gateway that lost its network stay idle in transaction for about 2 hours `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1

### 🔒 Closed Issues
- [#233774](https://github.com/openclaw/openclaw/issues/233774) Scheduled CI: dashboard sidebar reload check can time out
- [#232579](https://github.com/openclaw/openclaw/issues/232579) [Bug]: A2A keeps routing with old bindings after a config hot reload until a Gateway restart
- [#233684](https://github.com/openclaw/openclaw/issues/233684) [Bug]: Background model usage and cron announcements can appear outside the run that caused them
- [#233740](https://github.com/openclaw/openclaw/issues/233740) iOS release qualification can fail during gateway setup dismissal
- [#214973](https://github.com/openclaw/openclaw/issues/214973) Scheduled dependency checks report five unused exports on main

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 21d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 276,468 · **Open issues:** 59,226 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261226T205946Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T205946Z-v1.1.1) — Hermes Agent canary canary.20261226T205946Z-v1.1.1
- [canary.20261226T064437Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T064437Z-v1.1.1) — Hermes Agent canary canary.20261226T064437Z-v1.1.1

### ✅ Merged PRs
- [#176907](https://github.com/NousResearch/hermes-agent/pull/176907) refactor(compaction): retire micro-compaction (compression.micro_compact)
- [#176915](https://github.com/NousResearch/hermes-agent/pull/176915) refactor(compaction): collapse attempt/budget/window/tail/durable/refill into agent.compaction.attempt
- [#176913](https://github.com/NousResearch/hermes-agent/pull/176913) refactor(compaction): collapse handoff, handoff drive and replay cleanup into assembly
- [#176800](https://github.com/NousResearch/hermes-agent/pull/176800) fix(hud): deliver the HUD mode note on Desktop so the agent prefers computer_use

### 🐛 New Issues
- [#177046](https://github.com/NousResearch/hermes-agent/issues/177046) [Bug][Mobile Android]: Choose Workspace omits existing folderless Projects when starting a new chat `type/bug` `P2`
- [#177045](https://github.com/NousResearch/hermes-agent/issues/177045) Secret redaction masks the values of secret-keyword-named assignments in source code written via write_file/execute_code, corrupting files on disk `type/bug` `comp/agent` `tool/file` `tool/code-exec` `P2`
- [#177044](https://github.com/NousResearch/hermes-agent/issues/177044) Delivery failure classifier treats HTTP 503 Service Unavailable as unknown `type/bug` `comp/gateway` `P2`
- [#177043](https://github.com/NousResearch/hermes-agent/issues/177043) Relay adapter drops permanent and retry_after when converting send results `type/bug` `comp/gateway` `P2`
- [#177037](https://github.com/NousResearch/hermes-agent/issues/177037) [Bug]: Auth health monitor re-sends a rejected Codex refresh token every 2 minutes `type/bug` `comp/cli` `provider/openai` `area/auth` `P2`
- [#177023](https://github.com/NousResearch/hermes-agent/issues/177023) [Bug][Mobile iOS]: Markdown italic is stripped and unstyled when chat font is SF Rounded (no italic face) `type/bug` `P3` 💬2

### 🔒 Closed Issues
- [#169310](https://github.com/NousResearch/hermes-agent/issues/169310) [Bug]: HUD surface note never reaches the model on desktop sessions — gateway path misses the deferred-tools fix from #127701

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,923 · **Open issues:** 1,073 · **Last push:** 3h ago

### ✅ Merged PRs
- [#13704](https://github.com/zeroclaw-labs/zeroclaw/pull/13704) fix(tools): show response header values in http_request output
- [#10430](https://github.com/zeroclaw-labs/zeroclaw/pull/10430) feat(channels): Gemini speech-to-speech broker channel (PR1: daemon-side core)
- [#13718](https://github.com/zeroclaw-labs/zeroclaw/pull/13718) fix(runtime): honor tool_status_mode off for per-tool progress lines
- [#13703](https://github.com/zeroclaw-labs/zeroclaw/pull/13703) fix(channels): skip iMessage tapback rows when polling chat.db
- [#13705](https://github.com/zeroclaw-labs/zeroclaw/pull/13705) fix(channels): reload workspace files on /new
- [#13716](https://github.com/zeroclaw-labs/zeroclaw/pull/13716) fix(tools): count web_fetch/text_browser max_response_size in bytes
- [#13715](https://github.com/zeroclaw-labs/zeroclaw/pull/13715) fix(tools): rank tool_search keyword matches by the words that matter
- [#13356](https://github.com/zeroclaw-labs/zeroclaw/pull/13356) feat(daemon): apply bounded numeric file edits without a reload
- [#12136](https://github.com/zeroclaw-labs/zeroclaw/pull/12136) fix(config)!: forbid /mnt,/media,/run/media and Windows drive/UNC defaults
- [#13386](https://github.com/zeroclaw-labs/zeroclaw/pull/13386) feat(gateway): hand off a running loopback port

### 🐛 New Issues
- [#13738](https://github.com/zeroclaw-labs/zeroclaw/issues/13738) fix(whatsapp-web): persist inbound document attachments to workspace and inject content markers `bug` `channel:whatsapp`
- [#13728](https://github.com/zeroclaw-labs/zeroclaw/issues/13728) [Bug]: Bedrock repeats user text when an [IMAGE: marker is not closed `bug` `provider:bedrock`

### 🔒 Closed Issues
- [#13673](https://github.com/zeroclaw-labs/zeroclaw/issues/13673) [Bug]: tool_search counts "the" and "a" like any other word, so keyword searches return the wrong tools
- [#12134](https://github.com/zeroclaw-labs/zeroclaw/issues/12134) [Bug]: default forbidden_paths cover neither `/mnt` (WSL drive mounts) on Linux nor the system drive root, `C:\Users`, other drives and UNC paths on Windows

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,725 · **Open issues:** 1,570 · **Last push:** 47d ago

### 🐛 New Issues
- [#8184](https://github.com/nearai/ironclaw/issues/8184) Private channel needed to report a security issue (1.4.1)

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,038 · **Open issues:** 124 · **Last push:** 1d ago

### 🐛 New Issues
- [#1427](https://github.com/moltis-org/moltis/issues/1427) [Bug]: MCP tools are unavailable to subagents spawned via `spawn_agent` `bug`

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 28d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 54d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 63d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 82d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 90d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 92d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 102d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 110d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 112d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 120d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [Qwen Flash Next ruined me.](https://reddit.com/r/LocalLLaMA/comments/1yud70d/qwen_flash_next_ruined_me/) ↑208
- [Claude pro just blocked my prompt for asking  to convert pounds to kilograms](https://reddit.com/r/LocalLLaMA/comments/1yugfpu/claude_pro_just_blocked_my_prompt_for_asking_to/) ↑89

### r/singularity — top 5 new
- [Do you agree with this take?](https://reddit.com/r/singularity/comments/1yu2z71/do_you_agree_with_this_take/) ↑815
- [Everything you're about to see is a real, playable game, not a render. Built in one week with Opus 5.6 and Astra 6.3.](https://reddit.com/r/singularity/comments/1yu9v56/everything_youre_about_to_see_is_a_real_playable/) ↑802
- [Clever asshole.](https://reddit.com/r/singularity/comments/1ytztsh/clever_asshole/) ↑718
- [I f*cking replaced myself](https://reddit.com/r/singularity/comments/1yu5nco/i_fcking_replaced_myself/) ↑500
- [Claude really cooked this one. iPhone as TV Game Motion Controller](https://reddit.com/r/singularity/comments/1ytxgcr/claude_really_cooked_this_one_iphone_as_tv_game/) ↑303

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Happy New Year, OpenClaw community! 🦞🎉](https://reddit.com/r/openclaw/comments/1yu3h88/happy_new_year_openclaw_community/) ↑11
- [landline (free MIT open source): local mac + iphone bridge for personal agents](https://reddit.com/r/openclaw/comments/1yu4afm/landline_free_mit_open_source_local_mac_iphone/) ↑1
- [Give your OpenClaw a social media calendar: one Monday prompt plans the week, on your own server (open source)](https://reddit.com/r/openclaw/comments/1yu25rf/give_your_openclaw_a_social_media_calendar_one/) ↑1
- [I built a team of agents on top of OpenClaw, for me and for companies (open source)](https://reddit.com/r/openclaw/comments/1yu14kx/i_built_a_team_of_agents_on_top_of_openclaw_for/) ↑0

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
