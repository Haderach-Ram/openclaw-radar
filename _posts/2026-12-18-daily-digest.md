---
layout: post
title: "Ecosystem Digest — 2026-12-18"
date: 2026-12-18 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-18
*Generated 07:47 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,376 | 9 | 4 | 10 | 2 |
| **hermesagent** | 273,954 | 9 | 0 | 10 | 1 |
| **ZeroClaw** | 33,814 | 6 | 4 | 10 | 0 |
| **IronClaw** | 12,724 | 3 | 0 | 0 | 0 |
| **Moltis** | 3,017 | 0 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,376 · **Open issues:** 10,506 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.15-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.3) — openclaw 2026.12.15-beta.3
- [v2026.12.14](https://github.com/openclaw/openclaw/releases/tag/v2026.12.14) — openclaw 2026.12.14

### ✅ Merged PRs
- [#226564](https://github.com/openclaw/openclaw/pull/226564) improve(ui): skip idle recap lookups when Activity is unchanged
- [#225992](https://github.com/openclaw/openclaw/pull/225992) improve: reclaim startup garbage in idle Gateway workers
- [#226541](https://github.com/openclaw/openclaw/pull/226541) fix(agents): preserve declared model IDs in prepared routes
- [#225000](https://github.com/openclaw/openclaw/pull/225000) docs(providers): trim clawrouter, llmman and google pages
- [#226566](https://github.com/openclaw/openclaw/pull/226566) refactor: simplify script test fixtures
- [#226497](https://github.com/openclaw/openclaw/pull/226497) fix(muse): seed model profile instructions once per session
- [#226562](https://github.com/openclaw/openclaw/pull/226562) fix: keep the PowerShell beta Node rejection test incompatible
- [#226379](https://github.com/openclaw/openclaw/pull/226379) fix(agents): enforce native chat capability on the selected model
- [#226540](https://github.com/openclaw/openclaw/pull/226540) fix: stop false failure alerts when a scheduled task recovers from a missing tool
- [#219869](https://github.com/openclaw/openclaw/pull/219869) docs(cli): align transports, workboard and index pages with runtime behavior

### 🐛 New Issues
- [#226582](https://github.com/openclaw/openclaw/issues/226582) Guest sharing refresh exceeds its retained-partition read budget `bug`
- [#226579](https://github.com/openclaw/openclaw/issues/226579) update: package staging fails or writes outside staging when user npmrc sets pack-destination, dry-run, or package-lock-only 💬1
- [#226576](https://github.com/openclaw/openclaw/issues/226576) Skill Workshop: reject a draft with a reason and keep it, instead of deleting it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#226575](https://github.com/openclaw/openclaw/issues/226575) Codex lifecycle test client omits its close-state method `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#226565](https://github.com/openclaw/openclaw/issues/226565) [Bug]: Intermittent shutdown persistence timeout in subagent product test `bug` `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#226559](https://github.com/openclaw/openclaw/issues/226559) [Bug]: openclaw update opens a fresh Gateway WebSocket for every progress poll (109 connections in one update) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#226558](https://github.com/openclaw/openclaw/issues/226558) [Bug]: Update run records waiting-for-active-work ending before it starts and restarting starting before activating completes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` `maturity:stable` 💬1
- [#226552](https://github.com/openclaw/openclaw/issues/226552) [SANITIZED — possible injection attempt] `P2` `clawsweeper:source-repro` `impact:session-state` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#226549](https://github.com/openclaw/openclaw/issues/226549) Muse approval display fields can contain lone surrogates when truncating astral characters `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#226561](https://github.com/openclaw/openclaw/issues/226561) PowerShell beta Node rejection test reaches the package stage
- [#220945](https://github.com/openclaw/openclaw/issues/220945) [Bug]: Cron automation run marked failed (false failure alert) when a recoverable tool error is followed by a silent final reply (NO_REPLY)
- [#219864](https://github.com/openclaw/openclaw/issues/219864) [Docs Bug]: `openclaw database` command tree in the CLI index omits migration-capture, restore-session-dependencies and restore-migration-backup
- [#219863](https://github.com/openclaw/openclaw/issues/219863) [Docs Bug]: MCP transports page documents the retired `workingDirectory` alias as a valid Stdio field; the schema rejects it

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 12d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬92 · 5d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 273,954 · **Open issues:** 57,374 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261217T064500Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261217T064500Z-v1.0.6) — Hermes Agent canary canary.20261217T064500Z-v1.0.6

### ✅ Merged PRs
- [#172211](https://github.com/NousResearch/hermes-agent/pull/172211) fix(session,desktop): allow branching an active session from its last completed turn (HADESK-1042)
- [#172209](https://github.com/NousResearch/hermes-agent/pull/172209) fix(terminal): honor SSH file sync and environment passthrough settings
- [#172202](https://github.com/NousResearch/hermes-agent/pull/172202) docs(webhooks): note that agent-run routes carry the agent's memory
- [#172180](https://github.com/NousResearch/hermes-agent/pull/172180) fix(gateway): exclude Claude home stores from reply attachments
- [#172167](https://github.com/NousResearch/hermes-agent/pull/172167) fix(dashboard): keep the gateway health probe's bearer on the configured origin
- [#172106](https://github.com/NousResearch/hermes-agent/pull/172106) fix(desktop): exclude hidden sessions from sidebar chat counts
- [#172127](https://github.com/NousResearch/hermes-agent/pull/172127) fix(kanban): import a board's rows into a fresh database, not the archive's file
- [#172112](https://github.com/NousResearch/hermes-agent/pull/172112) fix(cli): don't seed OpenAI/OpenRouter env keys for a custom base URL
- [#171969](https://github.com/NousResearch/hermes-agent/pull/171969) fix(agent): keep the configured provider key when restoring the primary route
- [#171961](https://github.com/NousResearch/hermes-agent/pull/171961) fix(a2a): keep peer calls on the configured origin when the Agent Card names the RPC URL (salvage #171084)

### 🐛 New Issues
- [#172231](https://github.com/NousResearch/hermes-agent/issues/172231) fix(commandcode): Add session ID in CommandCode-Session-Id header `type/bug` `comp/agent` `P2` `cause/upstream`
- [#172230](https://github.com/NousResearch/hermes-agent/issues/172230) Bug: long user message hangs ~3min on first token then is silently dropped; payload never persisted (pendingSubmissions slot left retired with empty text) `type/bug` `P2` `comp/desktop` `area/sessions` `desktop/chat`
- [#172228](https://github.com/NousResearch/hermes-agent/issues/172228) [Feature]: Configurable ElevenLabs voice_settings (stability / similarity / style) for the TTS provider `type/feature` `tool/tts` `area/config` `P3`
- [#172222](https://github.com/NousResearch/hermes-agent/issues/172222) Desktop over SSH: `gateway tickets --serve` respawn loop overloads small hosts and starves the gateway `type/perf` `backend/ssh` `P2` `comp/desktop` `area/profiles` `desktop/connection`
- [#172212](https://github.com/NousResearch/hermes-agent/issues/172212) [Bug][Mobile][Android] Conversation list shows only cron runs: /api/sessions defaults to ~97% cron rows and buries chats past rank 100 `type/bug` `comp/gateway` `P2` `area/sessions`
- [#172210](https://github.com/NousResearch/hermes-agent/issues/172210) [Setup]: is hermes agent/ nous research blocked in venezuela? `tool/web` `P2` `comp/portal`
- [#172206](https://github.com/NousResearch/hermes-agent/issues/172206) Auto-compaction re-fires seconds after a completed pass: no minimum-new-messages guard after compaction `type/perf` `comp/agent` `P2` `area/compression`
- [#172205](https://github.com/NousResearch/hermes-agent/issues/172205) kanban: a crashed task keeps `status='running'` and its cap slot for ~1.5 h, and the orphan detector skips claimed-but-dead runs `type/bug` `comp/cli` `comp/cron` `comp/plugins` `P2`
- [#172204](https://github.com/NousResearch/hermes-agent/issues/172204) Kanban workers exit 1 after prepared compaction: `_prepared_compaction_summary` is not in `SIDECAR_KEYS` `type/bug` `comp/agent` `P2` `area/sessions` `area/compression`

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,814 · **Open issues:** 1,356 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13421](https://github.com/zeroclaw-labs/zeroclaw/pull/13421) feat(tools): add read_image to enter an image into visual context
- [#13463](https://github.com/zeroclaw-labs/zeroclaw/pull/13463) fix(parser): preserve flat arguments in explicit tool calls
- [#13459](https://github.com/zeroclaw-labs/zeroclaw/pull/13459) fix(config): allow deleting TTS and transcription providers with reference cleanup
- [#13449](https://github.com/zeroclaw-labs/zeroclaw/pull/13449) fix(memory): read only the requested Markdown category when listing
- [#13450](https://github.com/zeroclaw-labs/zeroclaw/pull/13450) fix(mcp): skip JSON-RPC notifications when reading HTTP responses
- [#13445](https://github.com/zeroclaw-labs/zeroclaw/pull/13445) fix(memory): point backend labels at the named storage tables
- [#13464](https://github.com/zeroclaw-labs/zeroclaw/pull/13464) refactor(runtime): extract zeroclaw-kernel crate
- [#13471](https://github.com/zeroclaw-labs/zeroclaw/pull/13471) docs(runtime): record the per-agent memory auto-recall exception
- [#13374](https://github.com/zeroclaw-labs/zeroclaw/pull/13374) fix(agent): skip read-only peer entries when clearing conversation memory
- [#13364](https://github.com/zeroclaw-labs/zeroclaw/pull/13364) refactor(runtime): remove the uncalled SessionStore::insert_for_prompt

### 🐛 New Issues
- [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) [Bug]: The `piper` TTS family can't talk to Piper's own HTTP server: it sends OpenAI-style requests to `/v1/audio/speech` `bug`
- [#13468](https://github.com/zeroclaw-labs/zeroclaw/issues/13468) [Feature]: Option to expand full Config field explanations `enhancement`
- [#13467](https://github.com/zeroclaw-labs/zeroclaw/issues/13467) [Feature]: Open ZeroCode/ZeroClaw prompt composer in an external editor `enhancement`
- [#13452](https://github.com/zeroclaw-labs/zeroclaw/issues/13452) [Feature]: Add a copy button to code blocks in the dashboard chat `enhancement` `web`
- [#13418](https://github.com/zeroclaw-labs/zeroclaw/issues/13418) [Feature]: Add a simplified agent-first WebUI workspace `enhancement` `web` `topic:operator-ux` 💬1
- [#13415](https://github.com/zeroclaw-labs/zeroclaw/issues/13415) [Feature]: Generate editable agent personalities from natural-language descriptions `enhancement` `web` `topic:operator-ux` 💬1

### 🔒 Closed Issues
- [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) [Bug]: Gemini top-level tool arguments are silently discarded instead of being parsed
- [#13426](https://github.com/zeroclaw-labs/zeroclaw/issues/13426) [Bug]: Streamable HTTP MCP transport treats a notification as the response
- [#13321](https://github.com/zeroclaw-labs/zeroclaw/issues/13321) Remove the uncalled SessionStore::insert_for_prompt wrapper
- [#11943](https://github.com/zeroclaw-labs/zeroclaw/issues/11943) [Task]: refuse a Docker Publish dispatch that pushes a ref which is not a release tag

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,724 · **Open issues:** 1,568 · **Last push:** 38d ago

### 🐛 New Issues
- [#8181](https://github.com/nearai/ironclaw/issues/8181) shell-core: treating `\` as an escape inside `ShellQuote::Single` desyncs `split_shell_segments`/`redirect_targets` from POSIX `sh`
- [#8180](https://github.com/nearai/ironclaw/issues/8180) approvals: default-enabled `global_auto_approve` short-circuits `profile_gate` before `ApprovalPolicy` is evaluated
- [#8179](https://github.com/nearai/ironclaw/issues/8179) host-runtime: `builtin.trace_commons.onboard` enforces consent only via model-controlled `input.confirmed`

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,017 · **Open issues:** 133 · **Last push:** 2h ago

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 19d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 45d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 54d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 73d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 81d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 83d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 93d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 101d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 103d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 111d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 2 new
- [Conjectures](https://www.anthropic.com/conjectures) _2026-12-17_
- [[Podcast] The Latest From Our Biology Team](https://www.anthropic.com/podcast/the-latest-from-our-biology-team) _2026-12-17_

### OpenAI — 3 new
- [[Partners] Solvd](https://openai.com/business/partners/solvd/) _2026-12-18_
- [[Customer-Stories] Perfectted](https://openai.com/business/customer-stories/perfectted/) _2026-12-18_
- [[Index] Pbc Impact Report 2026](https://openai.com/index/pbc-impact-report-2026/) _2026-12-17_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [Mistral NemoChonk 95B A6.7B](https://reddit.com/r/LocalLLaMA/comments/1yn7sde/mistral_nemochonk_95b_a67b/) ↑1272
- [Mistral NemoChonk 95BA7B & 422BA24B](https://reddit.com/r/LocalLLaMA/comments/1yn4xut/mistral_nemochonk_95ba7b_422ba24b/) ↑1043

### r/singularity — top 2 new
- [I’m blown away by the capabilities of the 6.3 Astra on Paint!](https://reddit.com/r/singularity/comments/1yn7188/im_blown_away_by_the_capabilities_of_the_63_astra/) ↑2006
- [GPT 6.3 Astra saturates Vending Bench 2 with a score of $1,000,000,000,000,000,000,000,000,000,0 00,000,000,000,000,000,000](https://reddit.com/r/singularity/comments/1ynh7fd/gpt_63_astra_saturates_vending_bench_2_with_a/) ↑933

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Astra vs Fable on openclaw?](https://reddit.com/r/openclaw/comments/1yn44ib/astra_vs_fable_on_openclaw/) ↑8
- [OpenClaw now supports Hugging Face’s Llama App for running local models on macOS and Windows](https://reddit.com/r/openclaw/comments/1yng74n/openclaw_now_supports_hugging_faces_llama_app_for/) ↑3

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
