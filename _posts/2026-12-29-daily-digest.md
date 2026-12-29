---
layout: post
title: "Ecosystem Digest — 2026-12-29"
date: 2026-12-29 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-29
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 397,000 | 8 | 6 | 10 | 4 |
| **hermesagent** | 276,995 | 6 | 7 | 4 | 3 |
| **ZeroClaw** | 33,934 | 3 | 1 | 1 | 0 |
| **IronClaw** | 12,724 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,040 | 1 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 397,000 · **Open issues:** 10,240 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.24-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24-beta.3) — openclaw 2026.12.24-beta.3
- [v2026.12.24-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24-beta.2) — openclaw 2026.12.24-beta.2
- [v2026.12.22](https://github.com/openclaw/openclaw/releases/tag/v2026.12.22) — openclaw 2026.12.22
- [v2026.11.35](https://github.com/openclaw/openclaw/releases/tag/v2026.11.35) — openclaw 2026.11.35

### ✅ Merged PRs
- [#235022](https://github.com/openclaw/openclaw/pull/235022) fix(doctor): keep the selected profile in TOOLS.md repair hints
- [#235007](https://github.com/openclaw/openclaw/pull/235007) fix(cli): emit structured JSON error when templates add cannot read MCP config
- [#235119](https://github.com/openclaw/openclaw/pull/235119) fix(ci): bound stalled ClawHub package checkouts
- [#235122](https://github.com/openclaw/openclaw/pull/235122) fix: keep the original watch message retryable when an edited copy never reaches the phone
- [#235108](https://github.com/openclaw/openclaw/pull/235108) fix: show each missing plugin path once in config validation
- [#235141](https://github.com/openclaw/openclaw/pull/235141) fix(test): keep macOS dashboard reconnect checks off the main actor
- [#235179](https://github.com/openclaw/openclaw/pull/235179) refactor(ci): share Linux shell setup across Crabbox hydration jobs
- [#230348](https://github.com/openclaw/openclaw/pull/230348) fix(cli): preserve profile and container in completion cache hints
- [#235094](https://github.com/openclaw/openclaw/pull/235094) fix: keep pasted text in Web Chat when /clear is cancelled
- [#235090](https://github.com/openclaw/openclaw/pull/235090) fix: deliver files that sandboxed automations create to Telegram and other channels

### 🐛 New Issues
- [#235189](https://github.com/openclaw/openclaw/issues/235189) [Feature]: Enforce workspace-only file access for restricted Antigravity chats via ACPX `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` `status: ⏳ waiting on maintainer` 💬1
- [#235188](https://github.com/openclaw/openclaw/issues/235188) [fw10] Agent says its new name is saved, but only IDENTITY.md changes and the status line still says "Molty" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` `status: ⏳ waiting on maintainer` 💬1
- [#235185](https://github.com/openclaw/openclaw/issues/235185) [fw10] Raspberry Pi guide: "openclaw onboard" fails with "command not found" right after the install step `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#235181](https://github.com/openclaw/openclaw/issues/235181) openclaw hooks report commands leak raw TypeError on malformed Gateway hooks.status replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#235177](https://github.com/openclaw/openclaw/issues/235177) [Bug]: Web chat drops the selected quote when sending /new with a question `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#235171](https://github.com/openclaw/openclaw/issues/235171) [Bug]: openclaw id unlink without --yes on non-interactive stdin prints the prompt then fails with a generic CLI error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#235170](https://github.com/openclaw/openclaw/issues/235170) [Bug]: A delegated agent can miss a finished command when it waits for a helper `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#235164](https://github.com/openclaw/openclaw/issues/235164) [Bug]: Android app waits several seconds to reconnect after traffic moves from stalled Wi-Fi to mobile data `bug` `app: android` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#235006](https://github.com/openclaw/openclaw/issues/235006) CLI: openclaw templates add --dry-run --json exits 1 with empty stdout when MCP config cannot be read
- [#235057](https://github.com/openclaw/openclaw/issues/235057) [Bug]: config validate repeats one missing plugin path warning per distinct agent workspace
- [#235112](https://github.com/openclaw/openclaw/issues/235112) Control UI: chat command and skill menus lag with large skill catalogs
- [#235140](https://github.com/openclaw/openclaw/issues/235140) macOS Dashboard reconnect test can count an extra socket
- [#234938](https://github.com/openclaw/openclaw/issues/234938) [Bug]: /reset leaves session at thinking=off despite model compat.defaultThinkingLevel=high; UI picker out of sync, slider off→on required to re-apply
- [#234895](https://github.com/openclaw/openclaw/issues/234895) [Bug]: path set can append a JSONL record that makes the entire file unreadable by OC Path

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 23d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 276,995 · **Open issues:** 58,526 · **Last push:** <1h ago

### 🚀 New Releases
- [v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2) — Hermes Agent v1.1.2
- [canary.20261228T065539Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261228T065539Z-v1.1.2) — Hermes Agent canary canary.20261228T065539Z-v1.1.2
- [canary.20261228T024322Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261228T024322Z-v1.1.2) — Hermes Agent canary canary.20261228T024322Z-v1.1.2

### ✅ Merged PRs
- [#178647](https://github.com/NousResearch/hermes-agent/pull/178647) fix(desktop): show every way to connect on Hermes Light's first screen
- [#178643](https://github.com/NousResearch/hermes-agent/pull/178643) The plugin unload test no longer fails at random
- [#178249](https://github.com/NousResearch/hermes-agent/pull/178249) fix(mcp): send a server's permission form in a chat to the approval card
- [#177628](https://github.com/NousResearch/hermes-agent/pull/177628) fix(compression): keep old tool results from filling the chat again after compaction

### 🐛 New Issues
- [#178659](https://github.com/NousResearch/hermes-agent/issues/178659) [Bug]: rustfmt linter does not receive correct Rust Edition in the absence of rustfmt.toml `bug`
- [#178657](https://github.com/NousResearch/hermes-agent/issues/178657) [Bug]: Gateway-hosted local sessions persist background-process heartbeat ticks as internal_notification instead of hidden, so they show up as messages in the mobile app
- [#178655](https://github.com/NousResearch/hermes-agent/issues/178655) [Feature]: Local CLI shortcuts for recent named sessions (`/list [N]`) and the full current session ID (`/sessionid`)
- [#178649](https://github.com/NousResearch/hermes-agent/issues/178649) [Bug]: Web app shows “Bot Chat” instead of the profile name with 5+ tabs and can lose pinned tabs on refresh
- [#178641](https://github.com/NousResearch/hermes-agent/issues/178641) [Bug]: Auto-started --idle-exit gateway for a standalone profile never exits when the default profile has scheduled cron jobs
- [#178637](https://github.com/NousResearch/hermes-agent/issues/178637) Feature: 聊天界面文件链接右键上下文菜单 `type/feature` `P3` `comp/desktop` `desktop/chat` `area/webapp`

### 🔒 Closed Issues
- [#105637](https://github.com/NousResearch/hermes-agent/issues/105637) MCP client sends empty `_meta:{}` on every request → Meta Ads MCP server rejects with HTTP 400
- [#166117](https://github.com/NousResearch/hermes-agent/issues/166117) [Bug]: Desktop sidebar counts ended_at as activity — sessions closed by the 6h orphan sweep jump to the top of Recents as "N minutes ago"
- [#95803](https://github.com/NousResearch/hermes-agent/issues/95803) Auto-repaired tool name is printed via bare print() — ignores --quiet and dominates headless logs (4.8K lines/24h)
- [#154903](https://github.com/NousResearch/hermes-agent/issues/154903) docs: llms.txt size claims in index.mdx are stale (17 KB/1.8 MB vs 47 KB/6.3 MB) and the root path is a different file
- [#178620](https://github.com/NousResearch/hermes-agent/issues/178620) [Feature]: Desktop — quote selected text from a reply into the composer (selection 'Quote'/'btw' button)
- [#146356](https://github.com/NousResearch/hermes-agent/issues/146356) Desktop: input from idle sessions hijacked as mid-turn steer into a different running session — full forensics for the #65749/#56390 family
- [#160970](https://github.com/NousResearch/hermes-agent/issues/160970) [Bug]: Multiplexed secondary profile delivers final responses through the default profile's bot when its adapter is detached (cross-profile misdelivery)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,934 · **Open issues:** 1,098 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13532](https://github.com/zeroclaw-labs/zeroclaw/pull/13532) fix(providers): speak Piper TTS native /synthesize HTTP API

### 🐛 New Issues
- [#13798](https://github.com/zeroclaw-labs/zeroclaw/issues/13798) ci: Advisory scan failed — 2026-12-28 `security` `risk:high`
- [#13794](https://github.com/zeroclaw-labs/zeroclaw/issues/13794) [Feature]: Show unbound cron_result events as a dashboard notification `enhancement` 💬1
- [#13791](https://github.com/zeroclaw-labs/zeroclaw/issues/13791) [Bug]: Matrix replies lose legitimate leading Markdown blockquotes `bug` `channel:matrix` 💬1

### 🔒 Closed Issues
- [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) [Bug]: The `piper` TTS family can't talk to Piper's own HTTP server: it sends OpenAI-style requests to `/v1/audio/speech`

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,724 · **Open issues:** 1,570 · **Last push:** 49d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,040 · **Open issues:** 125 · **Last push:** 3d ago

### 🐛 New Issues
- [#1429](https://github.com/moltis-org/moltis/issues/1429) [Feature]: Drain active agent work and durable writes before graceful gateway shutdown

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 30d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 56d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 65d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 84d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 92d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 94d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 104d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 112d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 114d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 122d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [Yet another reason to run LLMs locally](https://reddit.com/r/LocalLLaMA/comments/1yvsts0/yet_another_reason_to_run_llms_locally/) ↑634
- [Yale management professor: American companies must protect ‘open-weight’ AI from regulatory capture](https://reddit.com/r/LocalLLaMA/comments/1yw158n/yale_management_professor_american_companies_must/) ↑441

### r/singularity — top 5 new
- [If you have claude anthropic on dekstop (look at this post first )](https://reddit.com/r/singularity/comments/1yvhe88/if_you_have_claude_anthropic_on_dekstop_look_at/) ↑3458
- [[SANITIZED — possible injection attempt]](https://reddit.com/r/singularity/comments/1yvcz96/anthropic_hid_an_encrypted_scanner_inside_claude/) ↑1942
- [Anthropic made an MIT professor’s protein-folding code 3.25× faster but kept the solution private. So he turned Claude, ChatGPT and Gemini loose in a public GitHub issue. 44 people unleashed autonomou](https://reddit.com/r/singularity/comments/1yvwnw8/anthropic_made_an_mit_professors_proteinfolding/) ↑1344
- [2077 might really be cyberpunk](https://reddit.com/r/singularity/comments/1yvgsdr/2077_might_really_be_cyberpunk/) ↑1057
- [Content creation is in a downhill demise](https://reddit.com/r/singularity/comments/1yvdqbq/content_creation_is_in_a_downhill_demise/) ↑789

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Update: Best tips I got for using openclaw from a phone](https://reddit.com/r/openclaw/comments/1yw0iqg/update_best_tips_i_got_for_using_openclaw_from_a/) ↑17
- [Apparently there’s a popularity contest for agent harnesses and I’m a little biased 😛](https://reddit.com/r/openclaw/comments/1yvrpvd/apparently_theres_a_popularity_contest_for_agent/) ↑8
- [Whoa! Got Openclaw up and running on a $50 19 yr old MacBook Pro Core 2 DUO](https://reddit.com/r/openclaw/comments/1yvimm6/whoa_got_openclaw_up_and_running_on_a_50_19_yr/) ↑6
- [OpenClaw browser automation for personal routine tasks: how do you handle Cloudflare challenges?](https://reddit.com/r/openclaw/comments/1yuoe9u/openclaw_browser_automation_for_personal_routine/) ↑5
- [My openclaw experience this december](https://reddit.com/r/openclaw/comments/1yvze8f/my_openclaw_experience_this_december/) ↑3

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
