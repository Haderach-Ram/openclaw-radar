---
layout: post
title: "Ecosystem Digest — 2026-12-19"
date: 2026-12-19 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-19
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,413 | 9 | 3 | 10 | 2 |
| **hermesagent** | 274,286 | 9 | 2 | 6 | 2 |
| **ZeroClaw** | 33,819 | 3 | 4 | 10 | 0 |
| **IronClaw** | 12,722 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,019 | 3 | 0 | 3 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,413 · **Open issues:** 10,591 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.18-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18-beta.1) — openclaw 2026.12.18-beta.1
- [v2026.12.15](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15) — openclaw 2026.12.15

### ✅ Merged PRs
- [#227642](https://github.com/openclaw/openclaw/pull/227642) fix(ci): align actor rollback checks with committed preimages
- [#227657](https://github.com/openclaw/openclaw/pull/227657) fix(tests): match the memory publication binding fields
- [#226161](https://github.com/openclaw/openclaw/pull/226161) fix(memory): stop memory forget from deleting past plain Session ID blocks
- [#226187](https://github.com/openclaw/openclaw/pull/226187) fix(reset): keep workspaces and agent databases when clearing credentials and sessions
- [#225160](https://github.com/openclaw/openclaw/pull/225160) fix: stop image edit from overwriting its own input file
- [#223449](https://github.com/openclaw/openclaw/pull/223449) fix(chat): refresh the open full-message reader on history replacement
- [#227652](https://github.com/openclaw/openclaw/pull/227652) refactor(ai): share replay fixtures in Chat Completions reasoning tests
- [#227582](https://github.com/openclaw/openclaw/pull/227582) fix: avoid redundant summaries when long chats need history compaction
- [#227649](https://github.com/openclaw/openclaw/pull/227649) chore: remove redundant 1Password test checks
- [#227581](https://github.com/openclaw/openclaw/pull/227581) fix: avoid missing-history warnings when compaction recovers the full conversation

### 🐛 New Issues
- [#227668](https://github.com/openclaw/openclaw/issues/227668) [Feature]: Let administrators replace the built-in participation guidance in group chats (including `room_event` turns) `enhancement` `clawsweeper:intake:feature` 💬1
- [#227667](https://github.com/openclaw/openclaw/issues/227667) Update failure: outcome (2026.12.14) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` `impact:security` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#227665](https://github.com/openclaw/openclaw/issues/227665) [Bug]: browser CLI rejects UTF-8 BOM-prefixed JSON files for batch and fill `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#227660](https://github.com/openclaw/openclaw/issues/227660) [Bug]: agents list reports no explicit routing rules when a bound channel plugin is unavailable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#227658](https://github.com/openclaw/openclaw/issues/227658) [Bug]: Incognito memory-fork privacy check fails after communication binding changes `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` 💬1
- [#227647](https://github.com/openclaw/openclaw/issues/227647) apply_patch silently appends at EOF when an implicit update starts with blank context `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:data-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#227643](https://github.com/openclaw/openclaw/issues/227643) cron.runs returns main history when an explicit agent ID cannot be normalized `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#227637](https://github.com/openclaw/openclaw/issues/227637) models list --local omits local endpoints with a trailing DNS root dot `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#227633](https://github.com/openclaw/openclaw/issues/227633) Control UI startup JavaScript exceeds its build budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1

### 🔒 Closed Issues
- [#226159](https://github.com/openclaw/openclaw/issues/226159) memory forget --session silently deletes all subsequent content to EOF after a plain Session ID line
- [#226166](https://github.com/openclaw/openclaw/issues/226166) [Bug]: Default reset can erase the workspace or agent database inside the credentials directory
- [#225159](https://github.com/openclaw/openclaw/issues/225159) [Bug]: infer image edit silently overwrites its input file when --output is adjusted

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 13d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬92 · 6d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 274,286 · **Open issues:** 57,732 · **Last push:** <1h ago

### 🚀 New Releases
- [v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7) — Hermes Agent v1.0.7
- [canary.20261218T064609Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261218T064609Z-v1.0.6) — Hermes Agent canary canary.20261218T064609Z-v1.0.6

### ✅ Merged PRs
- [#172921](https://github.com/NousResearch/hermes-agent/pull/172921) fix(gateway): keep Codex home files out of replies and uploads
- [#172898](https://github.com/NousResearch/hermes-agent/pull/172898) fix(verify): use the standard child environment for project commands
- [#172854](https://github.com/NousResearch/hermes-agent/pull/172854) Give the desktop updater the Loading Hermes wing
- [#172858](https://github.com/NousResearch/hermes-agent/pull/172858) feat(desktop): tint background artwork with preset and custom accent colors
- [#172792](https://github.com/NousResearch/hermes-agent/pull/172792) fix(desktop): put the primary button on the far right across Redesign and onboarding (HADESK-1084)
- [#170737](https://github.com/NousResearch/hermes-agent/pull/170737) fix(agent): share network checks and stagger retries when a route recovers

### 🐛 New Issues
- [#172941](https://github.com/NousResearch/hermes-agent/issues/172941) [Bug]: Discord clarify ignores multi_select — buttons resolve on first click `type/bug` `comp/plugins` `tool/file` `platform/discord` `P2`
- [#172932](https://github.com/NousResearch/hermes-agent/issues/172932) [Bug]: Directory plugin loader fails on Desktop/dashboard-only plugins without __init__.py (cron-bulletin, subagent-viewer) `type/bug` `comp/cli` `comp/plugins` `P2`
- [#172931](https://github.com/NousResearch/hermes-agent/issues/172931) [Feature]: Hermes Mobile — scan a QR from the desktop to connect (and carry all reachable addresses + failover) `type/feature` `area/auth` `P3` `comp/dashboard` `area/webapp`
- [#172927](https://github.com/NousResearch/hermes-agent/issues/172927) [Bug]: CJK text renders bold across Webapp & Desktop — weight tokens assume the Latin variable font and the body stack lacks CJK faces `type/bug` `P2` `comp/desktop` `desktop/chat` `area/webapp`
- [#172925](https://github.com/NousResearch/hermes-agent/issues/172925) hermes sessions list skips app-native room/chat sessions — 0 of 3 shown, 1 of 3 with --all `type/bug` `comp/cli` `P2` `area/sessions` 💬1
- [#172918](https://github.com/NousResearch/hermes-agent/issues/172918) [Feature]: kanban.notifications.deliver_artifacts to turn off artifact uploads per platform `type/feature` `comp/gateway` `area/config` `P3`
- [#172917](https://github.com/NousResearch/hermes-agent/issues/172917) [Feature]: pre_command directives for opted-in built-in commands (command middleware) `type/feature` `comp/gateway` `area/config` `P3`
- [#172915](https://github.com/NousResearch/hermes-agent/issues/172915) [Bug]: computer_use in a sandbox loses element clicks and foreground input with cua-driver 0.77.0+ (hardcoded `cua-driver mcp`) `type/bug` `backend/ssh` `comp/tools` `tool/mcp` `P2` `backend/other`
- [#172914](https://github.com/NousResearch/hermes-agent/issues/172914) How can an installation owner authorize selected specialist profiles to independently manage up to two temporary, tool-free, non-recursive subagents, without granting delegation privileges to every pr `type/feature` `comp/agent` `tool/delegate` `P3` `area/profiles`

### 🔒 Closed Issues
- [#172938](https://github.com/NousResearch/hermes-agent/issues/172938) probe
- [#172881](https://github.com/NousResearch/hermes-agent/issues/172881) Auto-decomposer spec-passes triage cards a worker parked on needs_input (block-loop escalation burns a worker run per cycle)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,819 · **Open issues:** 1,337 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13476](https://github.com/zeroclaw-labs/zeroclaw/pull/13476) docs(runtime): extend the cron binding exception to output withholding
- [#13366](https://github.com/zeroclaw-labs/zeroclaw/pull/13366) fix(providers): honor configured Bedrock timeout_secs
- [#13474](https://github.com/zeroclaw-labs/zeroclaw/pull/13474) docs(runtime): record scoped config validation exception
- [#13230](https://github.com/zeroclaw-labs/zeroclaw/pull/13230) fix(web): reset stale run state on navigation and guard SOP run actions
- [#13228](https://github.com/zeroclaw-labs/zeroclaw/pull/13228) fix(web): show retry instead of empty state when operator agents list fails to load
- [#13086](https://github.com/zeroclaw-labs/zeroclaw/pull/13086) fix(web): keep memory search usable while results load
- [#12735](https://github.com/zeroclaw-labs/zeroclaw/pull/12735) docs(memory): explain query prefixes for embedding recall
- [#12383](https://github.com/zeroclaw-labs/zeroclaw/pull/12383) fix(tools): make browser delegate task URL scanning case-insensitive
- [#13489](https://github.com/zeroclaw-labs/zeroclaw/pull/13489) fix(zerocode): stop stale path-link checks from forcing redraws
- [#13483](https://github.com/zeroclaw-labs/zeroclaw/pull/13483) fix(memory): sanitize client session_id in memory RPC handlers

### 🐛 New Issues
- [#13495](https://github.com/zeroclaw-labs/zeroclaw/issues/13495) [Bug]: Prune memory audit records by elapsed time across UTC offsets
- [#13494](https://github.com/zeroclaw-labs/zeroclaw/issues/13494) The RSVP handoff says verification passed even though the saved script is broken
- [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) ZeroClaw says a scheduled reminder will reach my chat when it has no delivery destination

### 🔒 Closed Issues
- [#13486](https://github.com/zeroclaw-labs/zeroclaw/issues/13486) [Bug]: zerocode 0.9.1 sustained ~150% CPU from transcript path-link probing (zc-path-exists thread churn)
- [#13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395) [Bug]: Memory stored over RPC with a dotted session_id is not found by that ID after SQLite reopens
- [#10665](https://github.com/zeroclaw-labs/zeroclaw/issues/10665) [Feature]: Make ZeroCode's per-pane session limit configurable
- [#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) [Bug]: Live Logs stays empty after a failed first page until a manual refresh

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,722 · **Open issues:** 1,568 · **Last push:** 39d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,019 · **Open issues:** 135 · **Last push:** 10h ago

### ✅ Merged PRs
- [#1399](https://github.com/moltis-org/moltis/pull/1399) feat(desktop): add a local Knowledge vault and reviewed chat capture
- [#1397](https://github.com/moltis-org/moltis/pull/1397) feat(desktop): add standalone Moonframe settings preview
- [#1396](https://github.com/moltis-org/moltis/pull/1396) feat(desktop): add private virtual Mac control and in-memory Watch previews

### 🐛 New Issues
- [#1401](https://github.com/moltis-org/moltis/issues/1401) Desktop (Linux/Wayland): main chat window has no minimize/maximize/close controls
- [#1400](https://github.com/moltis-org/moltis/issues/1400) [Model]: Meeting minutes get wrong deadlines: one day late, or a date that nobody set
- [#1398](https://github.com/moltis-org/moltis/issues/1398) [Model]: Agent says it updated my tracker file, but no edit was made

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 20d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 46d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 55d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 74d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 82d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 84d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 94d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 102d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 104d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 112d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 4 new
- [[Legal] Uk Tax Strategy](https://www.anthropic.com/legal/uk-tax-strategy) _2026-12-18_
- [[News] Expanding Safeguards Ai Research](https://www.anthropic.com/news/expanding-safeguards-ai-research) _2026-12-19_
- [[Research] Progress On Flashprove](https://www.anthropic.com/research/progress-on-flashprove) _2026-12-18_
- [[Working-Papers] 2026 05](https://www.anthropic.com/research/working-papers/2026-05) _2026-12-18_

### OpenAI — 3 new
- [[Index] Faster Inference With Etched](https://openai.com/index/faster-inference-with-etched/) _2026-12-19_
- [[Customer-Stories] Abundance Wealth Counselors](https://openai.com/business/customer-stories/abundance-wealth-counselors/) _2026-12-19_
- [[Customers] Loveholidays](https://openai.com/ads/customers/loveholidays/)

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [DeepSeek-V4.1-Flash-1214 have been released.](https://reddit.com/r/LocalLLaMA/comments/1ykl0uz/deepseekv41flash1214_have_been_released/) ↑2324
- [🧲 Save it.](https://reddit.com/r/LocalLLaMA/comments/1yi9qw5/save_it/) ↑2320
- [Guys, for the Love of God, Stop Advertising Running Deepseek-v4.1-Flash with 12 or 16GB Cards! You Know that's a Pile of BS!](https://reddit.com/r/LocalLLaMA/comments/1ylirh7/guys_for_the_love_of_god_stop_advertising_running/) ↑1763
- [So when ChatGPT assists a school shooter, giving advice on when it's best to strike and to avoid seeking professional help, OpenAI seeks to have legal actions dismissed arguing AI chats are protected ](https://reddit.com/r/LocalLLaMA/comments/1yiz57j/so_when_chatgpt_assists_a_school_shooter_giving/) ↑1620
- [DommyMommy-12B - Gemma 4 12B that gives orders](https://reddit.com/r/LocalLLaMA/comments/1yiui63/dommymommy12b_gemma_4_12b_that_gives_orders/) ↑1618

### r/singularity — top 5 new
- [GPT-6.3 Astra Reconstructed 4 Shredded Documents in Just 20 Minutes](https://reddit.com/r/singularity/comments/1ylpzz6/gpt63_astra_reconstructed_4_shredded_documents_in/) ↑30086
- [6.3 Astra spent 72 hours studying cutting-edge fluid dynamics research and implementing it in code. The result is this incredible real-time water simulation running in a browser. It’s open source.](https://reddit.com/r/singularity/comments/1ylz3lg/63_astra_spent_72_hours_studying_cuttingedge/) ↑8841
- [Lets go!](https://reddit.com/r/singularity/comments/1ynt24g/lets_go/) ↑2679
- [The Engine.AI humanoid robot does a triple flip in one jump](https://reddit.com/r/singularity/comments/1yo4jg4/the_engineai_humanoid_robot_does_a_triple_flip_in/) ↑992
- [Gemini Helium is out](https://reddit.com/r/singularity/comments/1ynzupz/gemini_helium_is_out/) ↑787

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Meet Bitty! All your AI agents on your wrist, self-hosted and open source](https://reddit.com/r/openclaw/comments/1yo8jrg/meet_bitty_all_your_ai_agents_on_your_wrist/) ↑10
- [I tested OpenClaw with Apify using Meta Muse Ember 1.1](https://reddit.com/r/openclaw/comments/1ymxkk2/i_tested_openclaw_with_apify_using_meta_muse/) ↑3
- [OpenClaw v2026.12.15 — Auto-retry on rate limits, download local models in Settings, and deeper ACP agent support](https://reddit.com/r/openclaw/comments/1yobe55/openclaw_v20261215_autoretry_on_rate_limits/) ↑2
- [Files-first memory engine for OpenClaw / Hermes / Claude Code — per-channel Markdown projections + Node 22 SQLite MCP (MIT, zero deps)](https://reddit.com/r/openclaw/comments/1yna1t6/filesfirst_memory_engine_for_openclaw_hermes/) ↑2
- [Using OpenClaw alongside other harnesses](https://reddit.com/r/openclaw/comments/1yocbom/using_openclaw_alongside_other_harnesses/) ↑1

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
