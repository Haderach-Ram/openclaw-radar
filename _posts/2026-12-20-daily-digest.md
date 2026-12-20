---
layout: post
title: "Ecosystem Digest — 2026-12-20"
date: 2026-12-20 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-20
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,475 | 7 | 3 | 10 | 2 |
| **hermesagent** | 274,611 | 11 | 1 | 0 | 1 |
| **ZeroClaw** | 33,829 | 5 | 6 | 10 | 0 |
| **IronClaw** | 12,724 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,024 | 0 | 0 | 7 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,475 · **Open issues:** 10,685 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.18-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18-beta.2) — openclaw 2026.12.18-beta.2
- [v2026.12.16](https://github.com/openclaw/openclaw/releases/tag/v2026.12.16) — openclaw 2026.12.16

### ✅ Merged PRs
- [#228468](https://github.com/openclaw/openclaw/pull/228468) fix(sessions): keep long transcripts out of the storage worker heap
- [#228487](https://github.com/openclaw/openclaw/pull/228487) test: remove unused private fixture inputs
- [#228482](https://github.com/openclaw/openclaw/pull/228482) fix(ci): keep model cache entry type internal
- [#228462](https://github.com/openclaw/openclaw/pull/228462) chore(test): keep sandbox worker warnings out of state-owner snapshots
- [#228474](https://github.com/openclaw/openclaw/pull/228474) refactor(gateway): share restart completion checks for helpers and parked requesters
- [#228481](https://github.com/openclaw/openclaw/pull/228481) fix(ci): check restored changes before further edits
- [#228446](https://github.com/openclaw/openclaw/pull/228446) feat(ui): open a saved plugin page without overriding links or setup
- [#228472](https://github.com/openclaw/openclaw/pull/228472) perf(trajectory): reuse prepared snapshot message JSON
- [#228455](https://github.com/openclaw/openclaw/pull/228455) fix: report ignored video durations for Runway edits, Comfy, Kie and Vydra
- [#228475](https://github.com/openclaw/openclaw/pull/228475) test: simplify private fixture inputs and scanner assertions

### 🐛 New Issues
- [#228483](https://github.com/openclaw/openclaw/issues/228483) [Bug]: Agents with tools.fs.workspaceOnly are told to read local docs at a path their read tool refuses `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#228479](https://github.com/openclaw/openclaw/issues/228479) A failed hot reload leaves every agent unable to reply until the deferred restart (~3 min) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` `impact:message-loss` `issue-rating: 🐚 platinum hermit` 💬1
- [#228469](https://github.com/openclaw/openclaw/issues/228469) [Bug]: Windows CLI commands are several times slower from a non-elevated terminal when the Gateway runs as the unattended (S4U) task `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#228463](https://github.com/openclaw/openclaw/issues/228463) [SANITIZED — possible injection attempt] `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` 💬1
- [#228459](https://github.com/openclaw/openclaw/issues/228459) [Bug]: A daemon started from an ordinary exec inherits the secret egress proxy settings and silently loses network access when the launching command exits `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#228452](https://github.com/openclaw/openclaw/issues/228452) Telegram turns text after Markdown tables and lists into extra rows and list items `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#228448](https://github.com/openclaw/openclaw/issues/228448) Gateway logs don't say who changed a cron job or the config `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1

### 🔒 Closed Issues
- [#228467](https://github.com/openclaw/openclaw/issues/228467) [Bug]: Long sessions crash the Gateway when a stale-projection checkpoint reads a whole transcript into the 512 MiB storage worker
- [#228373](https://github.com/openclaw/openclaw/issues/228373) [Bug]: /model <provider/model>@<profile> rejects valid auth profiles for aliased providers
- [#228413](https://github.com/openclaw/openclaw/issues/228413) [Bug]: /tools drops unauthorized feedback on Control UI/native commands and leaks usage text before authorization

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 14d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬92 · 7d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 274,611 · **Open issues:** 57,714 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261219T064340Z-v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261219T064340Z-v1.0.7) — Hermes Agent canary canary.20261219T064340Z-v1.0.7

### 🐛 New Issues
- [#173427](https://github.com/NousResearch/hermes-agent/issues/173427) Plugin API request: managed llama.cpp client across Hermes processes without exposing credentials `type/feature` `comp/plugins` `area/auth` `P3` `area/local-models`
- [#173423](https://github.com/NousResearch/hermes-agent/issues/173423) Per-request observability of resolved reasoning effort (configured/selected/resolved/clamped/transmitted) `type/feature` `comp/agent` `P3`
- [#173415](https://github.com/NousResearch/hermes-agent/issues/173415) [Feature]: Add HTTP cert support to the `hermes webapp` instead of relying to proxy software. `type/feature` `comp/cli` `area/config` `P3` `comp/dashboard` `area/webapp`
- [#173413](https://github.com/NousResearch/hermes-agent/issues/173413) [Bug]: computer_use coordinate clicks are not bound to the capture they came from (cua-driver capture_id unused) `type/bug` `comp/tools` `P3` 💬1
- [#173410](https://github.com/NousResearch/hermes-agent/issues/173410) [Feature]: Desktop Voice Chat should follow you across sessions and keep listening in the background (offer to move the call on session switch) `type/feature` `tool/tts` `P3` `comp/desktop` `area/sessions` `desktop/chat` `desktop/sessions` 💬1
- [#173409](https://github.com/NousResearch/hermes-agent/issues/173409) [Bug]: Nous Portal ZDR-policy 404 is retried Nx instead of falling back — new wording does not match _PROVIDER_POLICY_BLOCKED_PATTERNS `type/bug` `comp/agent` `tool/file` `provider/nous` `P2` 💬2
- [#173407](https://github.com/NousResearch/hermes-agent/issues/173407) [Bug]: In desktop voice chat, the mute button mutes the assistant instead of just my mic `type/bug` `tool/tts` `P2` `comp/desktop`
- [#173406](https://github.com/NousResearch/hermes-agent/issues/173406) Provider plugin snapshots leave one bytecode folder per process in hermes-pycache (unbounded growth, ~2 GB/day) `type/bug` `comp/plugins` `P2`
- [#173403](https://github.com/NousResearch/hermes-agent/issues/173403) [SANITIZED — possible injection attempt] `type/bug` `comp/cli` `P2` `area/install-update` `os/windows`
- [#173399](https://github.com/NousResearch/hermes-agent/issues/173399) [Bug]: Desktop: a tool call finished before a correction disappears when the chat is resumed and never comes back `type/bug` `tool/terminal` `P2` `comp/desktop` `area/sessions` `area/streaming` `desktop/chat` 💬1
- [#173398](https://github.com/NousResearch/hermes-agent/issues/173398) [Bug]: Desktop: after resuming a chat that had another correction, the earlier reply shows twice and the final answer appears above and below the correction `type/bug` `P2` `comp/desktop` `area/sessions` `area/streaming` `desktop/chat` 💬1

### 🔒 Closed Issues
- [#147842](https://github.com/NousResearch/hermes-agent/issues/147842) [Bug]: `sessions prune --never-active` cannot reach auto-archived rows; `--include-archived` is ignored on that path

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,829 · **Open issues:** 1,224 · **Last push:** 3h ago

### ✅ Merged PRs
- [#12578](https://github.com/zeroclaw-labs/zeroclaw/pull/12578) feat(providers): support Qwen MP4 video-file input
- [#13310](https://github.com/zeroclaw-labs/zeroclaw/pull/13310) fix(memory): prevent SQLite from silently overwriting superseded memories
- [#12994](https://github.com/zeroclaw-labs/zeroclaw/pull/12994) feat(tools): add SpecStream as an opt-in web search provider
- [#13156](https://github.com/zeroclaw-labs/zeroclaw/pull/13156) docs(tools): say what Keenable logs and may train on
- [#12485](https://github.com/zeroclaw-labs/zeroclaw/pull/12485) fix(security): accept a mid-argument @ in the PowerShell command grammar
- [#11871](https://github.com/zeroclaw-labs/zeroclaw/pull/11871) feat(providers): refresh MiniMax text model choices
- [#13470](https://github.com/zeroclaw-labs/zeroclaw/pull/13470) fix(channels): preserve split media in per-alias debounce batches
- [#13498](https://github.com/zeroclaw-labs/zeroclaw/pull/13498) docs(runtime): propose ADR-016 exception for per-job slack link previews in cron
- [#12059](https://github.com/zeroclaw-labs/zeroclaw/pull/12059) feat(providers)!: honor runtime-profile thinking for OpenAI
- [#13255](https://github.com/zeroclaw-labs/zeroclaw/pull/13255) feat(channels/telegram): add public bot grants for groups and DMs

### 🐛 New Issues
- [#13522](https://github.com/zeroclaw-labs/zeroclaw/issues/13522) [Bug]: cron_run lacks recursion/self-invocation guard during prompt-cron execution
- [#13521](https://github.com/zeroclaw-labs/zeroclaw/issues/13521) [Bug]: HEARTBEAT_OK is still sent verbatim on wechat heartbeat and prompt-cron delivery
- [#13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509) ci: Advisory scan failed — 2026-12-19 `security` `risk:high`
- [#13494](https://github.com/zeroclaw-labs/zeroclaw/issues/13494) The RSVP handoff says verification passed even though the saved script is broken `bug` `r:needs-repro` 💬1
- [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) ZeroClaw says a scheduled reminder will reach my chat when it has no delivery destination `bug` 💬1

### 🔒 Closed Issues
- [#12005](https://github.com/zeroclaw-labs/zeroclaw/issues/12005) [Bug]: PowerShell dialect rejects any command with a bare `@` in an argument (allowlisted mail CLI unusable)
- [#12054](https://github.com/zeroclaw-labs/zeroclaw/issues/12054) [Feature]: Honor runtime-profile thinking levels for OpenAI
- [#13253](https://github.com/zeroclaw-labs/zeroclaw/issues/13253) [Feature]: Telegram: public bot mode via trusted_groups = ["*"] and trusted_dm_users`
- [#12288](https://github.com/zeroclaw-labs/zeroclaw/issues/12288) [Bug]: Discard all retains form drafts that a later section Save persists
- [#9644](https://github.com/zeroclaw-labs/zeroclaw/issues/9644) [Feature]: Retire the Lucid memory backend in v0.9.1
- [#12320](https://github.com/zeroclaw-labs/zeroclaw/issues/12320) [Bug]: Security job fails on every build: RUSTSEC-2026-0459 (libsqlite3-sys 0.38.2, bundled SQLite 3.53.2)

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,724 · **Open issues:** 1,568 · **Last push:** 40d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,024 · **Open issues:** 115 · **Last push:** <1h ago

### ✅ Merged PRs
- [#1408](https://github.com/moltis-org/moltis/pull/1408) style(website): refresh OpenGraph and Twitter social preview cards
- [#1407](https://github.com/moltis-org/moltis/pull/1407) feat(ios): wire 6-category gateway settings into live app and Demo Mode
- [#1406](https://github.com/moltis-org/moltis/pull/1406) refactor(ios): share settings rows and document the gateway design system
- [#1404](https://github.com/moltis-org/moltis/pull/1404) feat(ios): redesign Connect screen with nearby proximity card and offline Demo Mode
- [#1405](https://github.com/moltis-org/moltis/pull/1405) fix(tools,docs): allow shared config/data workspace writes and document MCP stdio policy
- [#1403](https://github.com/moltis-org/moltis/pull/1403) feat(ios): add TestFlight upload pipeline and App Store compliance metadata
- [#1402](https://github.com/moltis-org/moltis/pull/1402) feat(ios): redesign assistant UI and add DigitalOcean cloud deploy

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 21d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 47d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 56d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 75d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 83d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 85d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 95d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 103d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 105d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 113d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [We built it](https://reddit.com/r/LocalLLaMA/comments/1yomjvo/we_built_it/) ↑4625
- [Anthropic Blocking Future Model Training.](https://reddit.com/r/LocalLLaMA/comments/1yoher7/anthropic_blocking_future_model_training/) ↑885
- [MITNC LICENCE (OPEN FOR ANYONE EXCEPT ANTHROPIC)](https://reddit.com/r/LocalLLaMA/comments/1yotka2/mitnc_licence_open_for_anyone_except_anthropic/) ↑823
- [DeepSeek-chan argues with Gemma 4-chan in Discord Voice Chat](https://reddit.com/r/LocalLLaMA/comments/1yope0o/deepseekchan_argues_with_gemma_4chan_in_discord/) ↑657
- [Seriously tho, it’s the first one, right?](https://reddit.com/r/LocalLLaMA/comments/1yoxcdo/seriously_tho_its_the_first_one_right/) ↑393

### r/singularity — top 5 new
- [JD Vance States UBI Is A Terrible Idea: "Hear Me Loud And Clear: We Do Not Need A Society Of Dependents."](https://reddit.com/r/singularity/comments/1ymqedw/jd_vance_states_ubi_is_a_terrible_idea_hear_me/) ↑4417
- [AI wins once again](https://reddit.com/r/singularity/comments/1yoxg4j/ai_wins_once_again/) ↑3613
- [HUMAN FRAUD : I used Gemini Neon to scan ~1,100 cancer papers and found 2 unreported cases of image/data manipulation from major US institutions](https://reddit.com/r/singularity/comments/1yogfkc/human_fraud_i_used_gemini_neon_to_scan_1100/) ↑1523
- [Seems a lot of alzheimers research data is fake](https://reddit.com/r/singularity/comments/1yommcu/seems_a_lot_of_alzheimers_research_data_is_fake/) ↑829
- [Dax Raad from OpenCode about Anthropic disabling  pretraining research](https://reddit.com/r/singularity/comments/1yov5s1/dax_raad_from_opencode_about_anthropic_disabling/) ↑540

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Is the Claude subscription ban still enforced??](https://reddit.com/r/openclaw/comments/1youmw6/is_the_claude_subscription_ban_still_enforced/) ↑6
- [my agent can't change my own automations from chat anymore ("Current authenticated requester authority is required")](https://reddit.com/r/openclaw/comments/1yoh1xn/my_agent_cant_change_my_own_automations_from_chat/) ↑5
- [OpenClaw template for long-term software projects — looking for feedback](https://reddit.com/r/openclaw/comments/1yp23l6/openclaw_template_for_longterm_software_projects/) ↑4
- [Ight mane you win](https://reddit.com/r/openclaw/comments/1ym2vhh/ight_mane_you_win/) ↑3
- [killed my last api subscription yesterday and honestly my old thinkpad feels faster than claude did](https://reddit.com/r/openclaw/comments/1yoim34/killed_my_last_api_subscription_yesterday_and/) ↑2

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
