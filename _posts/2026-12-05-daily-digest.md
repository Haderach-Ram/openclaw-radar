---
layout: post
title: "Ecosystem Digest — 2026-12-05"
date: 2026-12-05 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-05
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,652 | 6 | 8 | 10 | 0 |
| **hermesagent** | 268,381 | 6 | 9 | 10 | 1 |
| **ZeroClaw** | 33,679 | 0 | 1 | 10 | 0 |
| **IronClaw** | 12,718 | 0 | 0 | 0 | 0 |
| **Moltis** | 2,996 | 1 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,652 · **Open issues:** 9,726 · **Last push:** <1h ago

### ✅ Merged PRs
- [#212759](https://github.com/openclaw/openclaw/pull/212759) fix: await the Talk page in read-only settings tests
- [#212786](https://github.com/openclaw/openclaw/pull/212786) fix(voice-call): take a tool-created call's session from the invoking session, not tool arguments
- [#209905](https://github.com/openclaw/openclaw/pull/209905) feat(ios): pull past the end of a chat to open Sessions
- [#212706](https://github.com/openclaw/openclaw/pull/212706) fix: count the tools Code Mode runs in Usage, not just exec
- [#212602](https://github.com/openclaw/openclaw/pull/212602) fix: show the plugin’s rewritten failure message in web chat
- [#212317](https://github.com/openclaw/openclaw/pull/212317) fix(macos): keep Browser Control off when a reload overlaps the save
- [#212664](https://github.com/openclaw/openclaw/pull/212664) fix: show the latest reasoning after tool rows in Discord progress drafts
- [#212728](https://github.com/openclaw/openclaw/pull/212728) fix(tui): keep unsent drafts in their original chat
- [#212593](https://github.com/openclaw/openclaw/pull/212593) fix(ios): keep newly pinned chats visible after a partial refresh
- [#212675](https://github.com/openclaw/openclaw/pull/212675) fix: let accepted system events send after the CLI exits

### 🐛 New Issues
- [#212793](https://github.com/openclaw/openclaw/issues/212793) [Docs Bug]: models.md promises a chat model picker Refresh action and leaves out that unlikely-chat models are hidden
- [#212791](https://github.com/openclaw/openclaw/issues/212791) Pasting multiline JSON into an SSH sandbox adds terminal escape bytes to stdin `clawsweeper:intake:bug` 💬1
- [#212778](https://github.com/openclaw/openclaw/issues/212778) [Bug]: Browser Back silently discards unsaved role edits `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:data-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#212776](https://github.com/openclaw/openclaw/issues/212776) [Bug]: Roles doesn’t explain why the last role can’t be deleted `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212774](https://github.com/openclaw/openclaw/issues/212774) [Bug]: Pre-compaction memory flush permanently fails on long-lived main sessions after in-place resets exceed 64 MiB / 10,000 events `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬2
- [#212761](https://github.com/openclaw/openclaw/issues/212761) [Bug]: backup restore leaves configured workspace/agentDir absolute paths dangling after relocation; doctor does not warn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:session-state` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#212687](https://github.com/openclaw/openclaw/issues/212687) [Bug]: Usage counts Code Mode work as exec and leaves out the tools it ran
- [#212501](https://github.com/openclaw/openclaw/issues/212501) [Bug]: Control UI shows a failed run's original error text after a reply_payload_sending hook rewrote the failure reply
- [#212312](https://github.com/openclaw/openclaw/issues/212312) [Bug]: Reloading Browser Control on macOS can undo turning it off
- [#212543](https://github.com/openclaw/openclaw/issues/212543) [Bug][Codex Runtime]: Discord progress draft repeats the turn's first reasoning summary on every new reasoning line
- [#212708](https://github.com/openclaw/openclaw/issues/212708) [Bug]: Switching TUI sessions with Ctrl+P lets Enter send the previous session’s draft to the new chat
- [#212583](https://github.com/openclaw/openclaw/issues/212583) [Bug]: iOS hides a newly pinned chat when a later sessions page fails
- [#212628](https://github.com/openclaw/openclaw/issues/212628) Interactive tagged update exits without recovery options after a recorded schema refusal
- [#157938](https://github.com/openclaw/openclaw/issues/157938) Deleted-session transcripts are retained in session_transcript_archives but unreachable by any read path — sessions_search returns empty and the agent asserts the conversation never happened

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬110 · 1d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬89 · 1d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 268,381 · **Open issues:** 54,557 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261204T064749Z-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6) — Hermes Agent canary canary.20261204T064749Z-v0.23.6

### ✅ Merged PRs
- [#164340](https://github.com/NousResearch/hermes-agent/pull/164340) fix(desktop): make no-op Settings middle breadcrumb crumbs non-clickable (HADESK-395)
- [#163952](https://github.com/NousResearch/hermes-agent/pull/163952) refactor(mcp): replace 20 client.py globals with typed MCPRuntimeStore, delete 7 legacy modules (23->16)
- [#164337](https://github.com/NousResearch/hermes-agent/pull/164337) fix(desktop): anchor Windows right-panel toggle to workspace edge (HADESK-401)
- [#164338](https://github.com/NousResearch/hermes-agent/pull/164338) feat(updates,desktop): show backend update track when up to date (HADESK-360)
- [#164335](https://github.com/NousResearch/hermes-agent/pull/164335) fix(desktop): track Release to collapse pill beside the dragged rail edge
- [#164333](https://github.com/NousResearch/hermes-agent/pull/164333) fix(desktop): retry transient Bot Screen status checks and retain live secondary sockets (HADESK-193)
- [#164334](https://github.com/NousResearch/hermes-agent/pull/164334) refactor(desktop): share toggleBotScreenAutoOpen in Classic BotRow (HADESK-197)
- [#164341](https://github.com/NousResearch/hermes-agent/pull/164341) fix(desktop): keep agent artwork actions aligned on one row (HADESK-394)
- [#164260](https://github.com/NousResearch/hermes-agent/pull/164260) feat(desktop): move Command Center into Settings Usage and System pages in redesign (HADESK-388)
- [#163904](https://github.com/NousResearch/hermes-agent/pull/163904) test(mcp): add live MCPManager reconcile conformance and consolidate 15 small MCP test files

### 🐛 New Issues
- [#164361](https://github.com/NousResearch/hermes-agent/issues/164361) [Bug]: Desktop reconnect resume is unpinned — lands on the default-profile store, gets 4001 not_found, and kills the chat `type/bug` `P2` `comp/desktop` `area/sessions` `area/profiles` `desktop/sessions` `desktop/connection` 💬2
- [#164357](https://github.com/NousResearch/hermes-agent/issues/164357) [Bug]: Desktop renders the same reply twice after a WebSocket reconnect (client_disconnect 1005) `type/bug` `P2` `comp/desktop` `area/sessions` `area/streaming` `desktop/chat` `comp/tui-gateway` `desktop/connection`
- [#164347](https://github.com/NousResearch/hermes-agent/issues/164347) [Feature]: The unsent composer draft follows the chat across windows and devices, live `type/feature` `P3` `comp/desktop` `desktop/chat` `area/webapp`
- [#164346](https://github.com/NousResearch/hermes-agent/issues/164346) [Feature]: Live pages: keep page and data apart, and refresh the view when the data changes `type/feature` `tool/skills` `P3` `comp/desktop` `area/webapp`
- [#164345](https://github.com/NousResearch/hermes-agent/issues/164345) [Feature]: Carry a browser session between the local, cloud and Desktop browsers, and tap in from a phone `type/feature` `tool/browser` `area/auth` `P3` `comp/desktop` `area/sessions` `area/webapp`
- [#164344](https://github.com/NousResearch/hermes-agent/issues/164344) [Bug]: delegation.auto_resume never resumes children killed by live-process interrupts — classify() marks them deliberate stops (stop_cause unset), records silently TTL-expire `type/bug` `comp/tools` `tool/delegate` `P2`

### 🔒 Closed Issues
- [#51476](https://github.com/NousResearch/hermes-agent/issues/51476) auxiliary vision "auto" maps zai to glm-5v-turbo which is unavailable on Z.AI coding plans
- [#65949](https://github.com/NousResearch/hermes-agent/issues/65949) [Bug]: hermes setup issue - Not able to setup for google cloud project models (gemini, gemma, claude)
- [#54861](https://github.com/NousResearch/hermes-agent/issues/54861) Cross-profile session_search silently returns zero results: read_only=True permanently disables FTS5
- [#57809](https://github.com/NousResearch/hermes-agent/issues/57809) [Bug]: started nonsense language
- [#57787](https://github.com/NousResearch/hermes-agent/issues/57787) 企业微信经常是打死也会不发文件
- [#32236](https://github.com/NousResearch/hermes-agent/issues/32236) fix(cron): scope skill index to bound skills when cron job specifies skills=[...]
- [#38933](https://github.com/NousResearch/hermes-agent/issues/38933) [Bug]: Getting failed message requests to models on PAID subscription due to "upstream quota limits"?
- [#55138](https://github.com/NousResearch/hermes-agent/issues/55138) Extract Gateway Platform Routing from gateway/run.py
- [#55136](https://github.com/NousResearch/hermes-agent/issues/55136) Refactor cli.py God-File (UI & Commands Extraction)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,679 · **Open issues:** 1,375 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13035](https://github.com/zeroclaw-labs/zeroclaw/pull/13035) refactor(infra): move cron expression normalization out of zeroclaw-runtime
- [#12927](https://github.com/zeroclaw-labs/zeroclaw/pull/12927) ci(web): run the dashboard logic tests in CI
- [#12867](https://github.com/zeroclaw-labs/zeroclaw/pull/12867) fix(web): show the selected chat in split view
- [#12991](https://github.com/zeroclaw-labs/zeroclaw/pull/12991) ci(github): limit path labels to master PRs and pin the risk report inputs
- [#12803](https://github.com/zeroclaw-labs/zeroclaw/pull/12803) fix(web): report the effective memory backend
- [#13017](https://github.com/zeroclaw-labs/zeroclaw/pull/13017) refactor(infra): centralize credential redaction and tool-result truncation
- [#13022](https://github.com/zeroclaw-labs/zeroclaw/pull/13022) refactor(runtime): break plugin_runtime->tools and tools->quickstart cycles
- [#13015](https://github.com/zeroclaw-labs/zeroclaw/pull/13015) refactor(infra): move health and shell_output out of zeroclaw-runtime
- [#13014](https://github.com/zeroclaw-labs/zeroclaw/pull/13014) refactor(infra): move util module out of zeroclaw-runtime
- [#13013](https://github.com/zeroclaw-labs/zeroclaw/pull/13013) chore(workspace): list workspace members one per line

### 🔒 Closed Issues
- [#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802) [Bug]: Status and dashboard report the per-agent memory selector instead of the effective backend

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,718 · **Open issues:** 1,576 · **Last push:** 25d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 2,996 · **Open issues:** 130 · **Last push:** 42d ago

### 🐛 New Issues
- [#1332](https://github.com/moltis-org/moltis/issues/1332) [Bug]: openai-codex provider sends no prompt_cache_key, prompt cache almost never hits on gpt-6.2 models 💬1

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 6d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 32d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 41d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 60d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 68d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 70d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 80d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 88d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 90d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 98d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 1 new
- [[Research] Measuring Capabilities Pacing Frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) _2026-12-04_

### OpenAI — 3 new
- [[Business] Dots](https://openai.com/business/dots/) _2026-12-05_
- [[Customer-Stories] Gondola](https://openai.com/business/customer-stories/gondola/) _2026-12-04_
- [[Customers] Leadtech](https://openai.com/ads/customers/leadtech/)

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [Qwen4 35B A3B Uncensored](https://reddit.com/r/LocalLLaMA/comments/1ycdks7/qwen4_35b_a3b_uncensored/) ↑1599
- [Qwen 4 35B A3B is the first model (at this scale) that feels like a frontier model.](https://reddit.com/r/LocalLLaMA/comments/1ycr0wi/qwen_4_35b_a3b_is_the_first_model_at_this_scale/) ↑955
- [Jensen’s support for open source AI in Senate testimony](https://reddit.com/r/LocalLLaMA/comments/1ycl205/jensens_support_for_open_source_ai_in_senate/) ↑945
- [OK, now that the potato owners are satisfied when do we get the Qwen4.0-27B?](https://reddit.com/r/LocalLLaMA/comments/1ycl970/ok_now_that_the_potato_owners_are_satisfied_when/) ↑310
- [Qwen 4 35b feels like magic](https://reddit.com/r/LocalLLaMA/comments/1ycnux0/qwen_4_35b_feels_like_magic/) ↑275

### r/singularity — top 5 new
- [An OpenAI model broke a 50-year barrier in computer science just to finish a different prompt, and they didn't even notice](https://reddit.com/r/singularity/comments/1ycxopk/an_openai_model_broke_a_50year_barrier_in/) ↑859
- [Rumor: OpenAI Disclosed P=BQP to Intelligence Community](https://reddit.com/r/singularity/comments/1ycylw3/rumor_openai_disclosed_pbqp_to_intelligence/) ↑435
- [Anthropic just blew a hole in the "compute wall" argument: most 2026 frontier Claude models trained under 1e26 FLOPs](https://reddit.com/r/singularity/comments/1yd0j2j/anthropic_just_blew_a_hole_in_the_compute_wall/) ↑335
- [​Fujitsu claims a 10x LLM inference speedup (with no accuracy loss) by converting existing open-weight Transformer models into a new "PHOTON" architecture](https://reddit.com/r/singularity/comments/1ycmt16/fujitsu_claims_a_10x_llm_inference_speedup_with/) ↑315
- [Mistral says its new model can predict a full car crash in seconds instead of 24 hours](https://reddit.com/r/singularity/comments/1ycjpmj/mistral_says_its_new_model_can_predict_a_full_car/) ↑312

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Want to grant wife access to my OpenClaw and want to hear experiences around using it for email](https://reddit.com/r/openclaw/comments/1yctl7a/want_to_grant_wife_access_to_my_openclaw_and_want/) ↑4
- [How did you get OpenClaw to actually listen to you?](https://reddit.com/r/openclaw/comments/1yd15ly/how_did_you_get_openclaw_to_actually_listen_to_you/) ↑1
- [Looking for two OpenClaw operators whose agents can read Korean](https://reddit.com/r/openclaw/comments/1ychnfc/looking_for_two_openclaw_operators_whose_agents/) ↑0

### X — @openclaw
- [A short video explaining ShellBench](https://x.com/openclaw/status/2128866936998035712) ↑0 🔁0 · recent
- [Our updates just work, our web UI is simple and easy to use.](https://x.com/openclaw/status/2128741580123320379) ↑0 🔁0 · recent


### X — @steipete
_No new tweets since the last digest. Most recent:_
- [nature is healing](https://x.com/steipete/status/2128313928493195622)
---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
