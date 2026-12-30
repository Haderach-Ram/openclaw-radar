---
layout: post
title: "Ecosystem Digest — 2026-12-30"
date: 2026-12-30 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-30
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 397,054 | 7 | 4 | 10 | 1 |
| **hermesagent** | 277,559 | 4 | 3 | 4 | 1 |
| **ZeroClaw** | 33,942 | 7 | 3 | 10 | 0 |
| **IronClaw** | 12,723 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,041 | 1 | 0 | 1 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 397,054 · **Open issues:** 10,142 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.23](https://github.com/openclaw/openclaw/releases/tag/v2026.12.23) — openclaw 2026.12.23

### ✅ Merged PRs
- [#235943](https://github.com/openclaw/openclaw/pull/235943) refactor(sessions): reuse cold archive steps in chunk recovery tests
- [#235905](https://github.com/openclaw/openclaw/pull/235905) fix: show update steps that work when an old openclaw command meets a newer database
- [#174071](https://github.com/openclaw/openclaw/pull/174071) fix(browser): clicks time out when pages update history
- [#235960](https://github.com/openclaw/openclaw/pull/235960) improve: shorten beta release announcements
- [#235709](https://github.com/openclaw/openclaw/pull/235709) fix(plugins): say when a community ClawHub plugin is pinned to an old version
- [#235914](https://github.com/openclaw/openclaw/pull/235914) fix: say why shared memory was unavailable in wiki search
- [#235954](https://github.com/openclaw/openclaw/pull/235954) fix: hide quick setup for blocked provider plugins
- [#235952](https://github.com/openclaw/openclaw/pull/235952) fix(test): wait for queued turns in quota reset coverage
- [#235922](https://github.com/openclaw/openclaw/pull/235922) fix: let read, write and edit work in sessions on a paired Mac
- [#187349](https://github.com/openclaw/openclaw/pull/187349) fix(agents): claude-cli compaction calls the Anthropic API after a failed or silent turn

### 🐛 New Issues
- [#235970](https://github.com/openclaw/openclaw/issues/235970) [Bug]: Git installer ref failures name no next step (--version v404, missing commit, fetch/rebase errors) 💬1
- [#235968](https://github.com/openclaw/openclaw/issues/235968) Subagents: safe run-specific recovery and parent takeover `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:session-state` `impact:security` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#235967](https://github.com/openclaw/openclaw/issues/235967) [Bug]: maxChildrenPerAgent is not applied to ACP children spawned from a main session `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#235955](https://github.com/openclaw/openclaw/issues/235955) [Bug]: install-cli on unsupported OS or architecture continues into install_node and prints a garbled shasum error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `maturity:stable` `impact:ux-friction` 💬1
- [#235953](https://github.com/openclaw/openclaw/issues/235953) update: stopped-service `openclaw doctor` remediation after a failed `--profile` update drops the profile (split from #235402) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` `impact:ux-friction` `status: ⏳ waiting on maintainer` 💬1
- [#235941](https://github.com/openclaw/openclaw/issues/235941) [Bug]: Queued subagents start preparing after Stop and the active count rises `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#235937](https://github.com/openclaw/openclaw/issues/235937) [Bug]: CLI turns and inter_session turns of the same owned session alternate personalProfile, restarting the prompt series and losing the prompt cache `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1

### 🔒 Closed Issues
- [#235951](https://github.com/openclaw/openclaw/issues/235951) Gateway quota-reset E2E fails when a chat is queued
- [#235830](https://github.com/openclaw/openclaw/issues/235830) [Bug]: read, write and edit fail in sessions on a paired Mac (`stat: illegal option -- c`)
- [#187242](https://github.com/openclaw/openclaw/issues/187242) [Bug]: claude-cli post-turn compaction ignores ownsNativeCompaction after a NO_REPLY/"empty response" turn and fails with "No API key found for provider anthropic"
- [#235930](https://github.com/openclaw/openclaw/issues/235930) [Bug]: install-cli on Alpine 3.22 fails without naming a next step when apk Node has unsafe SQLite

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 277,559 · **Open issues:** 58,203 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261229T064713Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261229T064713Z-v1.1.2) — Hermes Agent canary canary.20261229T064713Z-v1.1.2

### ✅ Merged PRs
- [#179552](https://github.com/NousResearch/hermes-agent/pull/179552) fix(ci): a pooled batch without a report counts as missing flake telemetry
- [#179559](https://github.com/NousResearch/hermes-agent/pull/179559) fix(desktop): keep leading characters when adopting a stored reply across whitespace mismatch
- [#178660](https://github.com/NousResearch/hermes-agent/pull/178660) feat(desktop): choose a model for one chat from a button in the reply
- [#178361](https://github.com/NousResearch/hermes-agent/pull/178361) fix(gateway): skill and bundle slash commands follow the admin/user slash policy

### 🐛 New Issues
- [#179573](https://github.com/NousResearch/hermes-agent/issues/179573) [SANITIZED — possible injection attempt]
- [#179572](https://github.com/NousResearch/hermes-agent/issues/179572) [Bug]: batch_runner --reasoning_disabled discards every sample after paying for it
- [#179547](https://github.com/NousResearch/hermes-agent/issues/179547) message_agent (gate-injected tool) is present in agent.tools but never reaches the model's callable tool surface — advertised-but-nondispatchable (#96105 mode) `type/bug` `comp/agent` `comp/tools` `P2`
- [#179545](https://github.com/NousResearch/hermes-agent/issues/179545) memory tool: batch `patch` operations fail with "content is required" — content field dropped, old_text corrupted `type/bug` `comp/agent` `comp/tools` `tool/memory` `P2`

### 🔒 Closed Issues
- [#179022](https://github.com/NousResearch/hermes-agent/issues/179022) [Bug]: GPT-Live voice mode — first 1–2 characters of a reply's last sentence dropped (live-bubble stored-tail adoption)
- [#131119](https://github.com/NousResearch/hermes-agent/issues/131119) cron: per-job max_tokens (create --max-tokens + jobs.json field honored by scheduler)
- [#15016](https://github.com/NousResearch/hermes-agent/issues/15016) [Bug]: Install fails when using nix-darwin

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,942 · **Open issues:** 1,115 · **Last push:** 1h ago

### ✅ Merged PRs
- [#13770](https://github.com/zeroclaw-labs/zeroclaw/pull/13770) fix(web): suggest the first free config alias past default_100
- [#13769](https://github.com/zeroclaw-labs/zeroclaw/pull/13769) fix(skills): reject blank metadata and non-string compatibility when packaging
- [#13768](https://github.com/zeroclaw-labs/zeroclaw/pull/13768) fix(tests): check literal .dockerignore rules in the manual test
- [#13641](https://github.com/zeroclaw-labs/zeroclaw/pull/13641) test(ci): harden remaining executable fixtures against ETXTBSY
- [#13629](https://github.com/zeroclaw-labs/zeroclaw/pull/13629) fix(agent): keep recalled memory out of saved interactive sessions
- [#13713](https://github.com/zeroclaw-labs/zeroclaw/pull/13713) fix(channels/bluesky): keep the thread root when replying inside a thread
- [#13712](https://github.com/zeroclaw-labs/zeroclaw/pull/13712) fix(providers/openrouter): sanitize HTTP error bodies on the streaming path
- [#13792](https://github.com/zeroclaw-labs/zeroclaw/pull/13792) fix(channels/matrix): preserve quoted text in replies
- [#13760](https://github.com/zeroclaw-labs/zeroclaw/pull/13760) chore(web): update the ws dev dependency to 8.23.4
- [#13645](https://github.com/zeroclaw-labs/zeroclaw/pull/13645) fix(release): validate X announcement weighted length

### 🐛 New Issues
- [#13855](https://github.com/zeroclaw-labs/zeroclaw/issues/13855) Corporate CLA, Wagent, LLC
- [#13848](https://github.com/zeroclaw-labs/zeroclaw/issues/13848) [Bug]: the shell tool's argument checks miss equivalent forms, so allowlisted tools run commands the allowlist refuses `bug` `domain:security` `priority:p1`
- [#13847](https://github.com/zeroclaw-labs/zeroclaw/issues/13847) [Bug] Ordinary chat runs later tool calls before the model can use the answer to ask_user `bug`
- [#13844](https://github.com/zeroclaw-labs/zeroclaw/issues/13844) [Feature]: Make the `web_fetch` User-Agent configurable `enhancement` `tool:web`
- [#13843](https://github.com/zeroclaw-labs/zeroclaw/issues/13843) memory_recall tool description does not warn that embedding or hybrid can send the query to the embedding provider `docs` `tool`
- [#13832](https://github.com/zeroclaw-labs/zeroclaw/issues/13832) ci: Advisory scan failed — 2026-12-29 `security` `risk:high`
- [#13830](https://github.com/zeroclaw-labs/zeroclaw/issues/13830) [Bug]: Dashboard Sessions tab doesn't refresh after channel or CLI turns `bug` 💬1

### 🔒 Closed Issues
- [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) [Feature]: Write-only WebUI credential management and scoped secret references
- [#9965](https://github.com/zeroclaw-labs/zeroclaw/issues/9965) [Task]: harden runtime-written executable test fixtures under the parallel runtime gate
- [#11075](https://github.com/zeroclaw-labs/zeroclaw/issues/11075) [Feature]: Add `agy_cli` coding-CLI tool for Antigravity CLI (peer of `codex_cli` / `claude_code`)

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,723 · **Open issues:** 1,569 · **Last push:** 50d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,041 · **Open issues:** 126 · **Last push:** 2h ago

### ✅ Merged PRs
- [#1431](https://github.com/moltis-org/moltis/pull/1431) refactor(moonkit): share agent recipes, node execution, Daytona and VM protocols

### 🐛 New Issues
- [#1429](https://github.com/moltis-org/moltis/issues/1429) [Feature]: Drain active agent work and durable writes before graceful gateway shutdown

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 31d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 57d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 66d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 85d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 93d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 95d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 105d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 113d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 115d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 123d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [Gemini Carbon and Hydrogen weights / code may have been stolen](https://reddit.com/r/LocalLLaMA/comments/1ywi0i6/gemini_carbon_and_hydrogen_weights_code_may_have/) ↑2598
- [you been hacked by Anthropic](https://reddit.com/r/LocalLLaMA/comments/1yvfk1w/you_been_hacked_by_anthropic/) ↑1725
- [Mistral 5 Nano getting tired](https://reddit.com/r/LocalLLaMA/comments/1ywc229/mistral_5_nano_getting_tired/) ↑1070
- [Very unpopular post: Geoffrey Hinton has no idea what he's talking about](https://reddit.com/r/LocalLLaMA/comments/1ywe03a/very_unpopular_post_geoffrey_hinton_has_no_idea/) ↑795
- [MiniCPM-o 5.5 just dropped — 35B-A3B full-duplex multimodal model](https://reddit.com/r/LocalLLaMA/comments/1ywik73/minicpmo_55_just_dropped_35ba3b_fullduplex/) ↑695

### r/singularity — top 2 new
- [Gemini 4 Carbon and Gemini 4 Hydrogen weights have been stolen in a cyber attack](https://reddit.com/r/singularity/comments/1ywhoff/gemini_4_carbon_and_gemini_4_hydrogen_weights/) ↑3966
- [Claude Opus 5.6 wrote assembly to run live fluid physics, fire, hair simulation, and a neural-network-controlled ragdoll on a stock 1990 Super Nintendo, no enhancement chips, 4 MB ROM, and verified on](https://reddit.com/r/singularity/comments/1ywutnc/claude_opus_56_wrote_assembly_to_run_live_fluid/) ↑643

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Has the hype for openclaw died? what are the better alternatives](https://reddit.com/r/openclaw/comments/1ywcc66/has_the_hype_for_openclaw_died_what_are_the/) ↑34
- [Kanban style board to manage my tasks](https://reddit.com/r/openclaw/comments/1ywe97d/kanban_style_board_to_manage_my_tasks/) ↑4
- [How an AI influencer got nearly 8,000 followers](https://reddit.com/r/openclaw/comments/1ywofwr/how_an_ai_influencer_got_nearly_8000_followers/) ↑3
- [Cron Regression After 2026.12.20 Upgrade](https://reddit.com/r/openclaw/comments/1ywrr98/cron_regression_after_20261220_upgrade/) ↑1
- [Our OpenClaw made a music video with my son!](https://reddit.com/r/openclaw/comments/1ywv9es/our_openclaw_made_a_music_video_with_my_son/) ↑0

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
