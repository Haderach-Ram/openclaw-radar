---
layout: post
title: "Ecosystem Digest — 2026-12-17"
date: 2026-12-17 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-17
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,323 | 8 | 2 | 10 | 2 |
| **hermesagent** | 273,568 | 15 | 1 | 10 | 4 |
| **ZeroClaw** | 33,807 | 3 | 1 | 5 | 0 |
| **IronClaw** | 12,729 | 1 | 0 | 0 | 0 |
| **Moltis** | 3,013 | 0 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,323 · **Open issues:** 10,693 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.15-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.2) — openclaw 2026.12.15-beta.2
- [v2026.12.13](https://github.com/openclaw/openclaw/releases/tag/v2026.12.13) — openclaw 2026.12.13

### ✅ Merged PRs
- [#225473](https://github.com/openclaw/openclaw/pull/225473) improve(ci): speed up hourly test planning
- [#221329](https://github.com/openclaw/openclaw/pull/221329) fix: stop repeated compaction when a short chat still fits with its tools
- [#225481](https://github.com/openclaw/openclaw/pull/225481) fix: align reply admission test with completed operations
- [#223912](https://github.com/openclaw/openclaw/pull/223912) feat(memory): switch to Knowledge and import memories for every agent
- [#207306](https://github.com/openclaw/openclaw/pull/207306) test: trim unused lifecycle fixture data
- [#225479](https://github.com/openclaw/openclaw/pull/225479) test(agents): prune unused provider fixture setup
- [#225468](https://github.com/openclaw/openclaw/pull/225468) fix(agents): bound checkpoint history by the active model window
- [#225469](https://github.com/openclaw/openclaw/pull/225469) refactor(infra): share state migration test fixtures
- [#225475](https://github.com/openclaw/openclaw/pull/225475) fix: match quoted config values in chat tests
- [#225470](https://github.com/openclaw/openclaw/pull/225470) refactor(agents): simplify native hook relay test setup

### 🐛 New Issues
- [#225486](https://github.com/openclaw/openclaw/issues/225486) [Bug]: Bedrock Mantle Claude Opus 5.5 and Sonnet 5.5 rows report Claude 5.0 prices `clawsweeper:intake:bug` 💬1
- [#225466](https://github.com/openclaw/openclaw/issues/225466) [Feature]: Code-paired remote Chrome extension access without public Gateway ingress `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `impact:security` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#225462](https://github.com/openclaw/openclaw/issues/225462) [Feature]: Separate reasoning visibility in OpenClaw apps from what gets sent to messaging channels `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#225460](https://github.com/openclaw/openclaw/issues/225460) [Feature]: Turn off existing Proactive checks on upgrade and let owners opt back in `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:security` `issue-rating: 🌊 off-meta tidepool` `impact:other` 💬1
- [#225458](https://github.com/openclaw/openclaw/issues/225458) improve(ci): bound inventory snapshot serialization memory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#225452](https://github.com/openclaw/openclaw/issues/225452) [Bug]: openclaw update refuses non-root launcher conversion when an unrelated system systemd unit runs as another account `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `maturity:stable` `impact:ux-friction` 💬1
- [#225442](https://github.com/openclaw/openclaw/issues/225442) [Feature]: Name new chats as soon as Claw knows what the task is `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` `impact:ux-friction` 💬1
- [#225437](https://github.com/openclaw/openclaw/issues/225437) [Bug]: preflight compaction rewriting the transcript cancels in-flight image_generate follow-ups (cause=source-changed) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `impact:session-state` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬1

### 🔒 Closed Issues
- [#225453](https://github.com/openclaw/openclaw/issues/225453) Reduce hybrid hourly planner work after the timing refresh
- [#208287](https://github.com/openclaw/openclaw/issues/208287) [Bug]: `agent exec` leaves plugin capture paths in the shared installed-plugin index that point into its deleted temp dir

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 11d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬92 · 4d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 273,568 · **Open issues:** 56,834 · **Last push:** <1h ago

### 🚀 New Releases
- [v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.6) — Hermes Agent v1.0.6
- [v1.0.5](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.5) — Hermes Agent v1.0.5
- [canary.20261216T232433Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261216T232433Z-v1.0.6) — Hermes Agent canary canary.20261216T232433Z-v1.0.6
- [canary.20261216T064443Z-v1.0.4](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261216T064443Z-v1.0.4) — Hermes Agent canary canary.20261216T064443Z-v1.0.4

### ✅ Merged PRs
- [#171425](https://github.com/NousResearch/hermes-agent/pull/171425) fix(dashboard): refuse a dangling symlink write outside the files root (CodeQL #2561)
- [#171350](https://github.com/NousResearch/hermes-agent/pull/171350) fix(desktop): preserve backslashes in blueprint deep-link values
- [#171370](https://github.com/NousResearch/hermes-agent/pull/171370) fix(mcp): create refreshed token files privately (CodeQL #2541)
- [#171392](https://github.com/NousResearch/hermes-agent/pull/171392) fix(ssl): omit provider URLs from the disabled TLS warning
- [#171377](https://github.com/NousResearch/hermes-agent/pull/171377) fix(dashboard): check CSS bundle containment before is_file
- [#171371](https://github.com/NousResearch/hermes-agent/pull/171371) fix(cli): omit saved key previews from custom endpoint setup
- [#171394](https://github.com/NousResearch/hermes-agent/pull/171394) fix(desktop): use a fixed format for agent descriptor warnings
- [#171380](https://github.com/NousResearch/hermes-agent/pull/171380) fix(cli): omit saved API key previews from Azure Foundry setup
- [#171395](https://github.com/NousResearch/hermes-agent/pull/171395) fix(desktop): log gateway tab profile names as data
- [#171396](https://github.com/NousResearch/hermes-agent/pull/171396) fix(desktop): log parked gateway scopes as data

### 🐛 New Issues
- [#171454](https://github.com/NousResearch/hermes-agent/issues/171454) [Bug]: Kanban worktree cards never dispatch when <repo>/.worktrees is a symlink to another volume 💬1
- [#171451](https://github.com/NousResearch/hermes-agent/issues/171451) [Bug]: Windows Desktop app connection issues in India (Browser only) `type/bug` `comp/gateway` `P3` `area/install-update`
- [#171450](https://github.com/NousResearch/hermes-agent/issues/171450) [Bug]: Re-running `hermes update` after an interrupted update cannot finish the owed tail when the stable-channel probe times out — and force-stops the gateway first `type/bug` `comp/cli` `P2` `area/install-update`
- [#171449](https://github.com/NousResearch/hermes-agent/issues/171449) [Bug]: a zero-target `deliver: origin` failure stamps cron_incidents.alerted_at without sending anything, and the 6h repeat cooldown then books the failures as suppressed_acked `type/bug` `comp/cron` `P2`
- [#171448](https://github.com/NousResearch/hermes-agent/issues/171448) [Bug]: Windows v1.0.6: Norton quarantines signed Hermes executable (IDP.Generic) after update, preventing Desktop and CLI from launching `type/bug` `P2` `os/windows` `cause/upstream`
- [#171445](https://github.com/NousResearch/hermes-agent/issues/171445) [Bug]: auxiliary.compression with provider: auto inherits a fallback model without its endpoint - summarizer 404/413, then a failed split blanks the Desktop chat `type/bug` `area/config` `P2` `area/sessions` `area/compression` `comp/tui-gateway`
- [#171444](https://github.com/NousResearch/hermes-agent/issues/171444) WebUI on iPhone: bottom of chat composer and action button are clipped `type/bug` `P2` `comp/dashboard` `area/webapp`
- [#171442](https://github.com/NousResearch/hermes-agent/issues/171442) [Feature]: Desktop chat: model selector unavailable when the right sidebar is hidden `type/feature` `P3` `comp/desktop` `desktop/chat`
- [#171439](https://github.com/NousResearch/hermes-agent/issues/171439) profile rename / delete act on a profile marked profiles_run_elsewhere, and the profile list does not say it runs elsewhere `type/security` `comp/cli` `P3` `area/profiles` `backend/other`
- [#171438](https://github.com/NousResearch/hermes-agent/issues/171438) [Feature]: Mobile voice settings: make Live vs Not live one clear choice `type/feature` `tool/tts` `area/config` `P3`
- [#171433](https://github.com/NousResearch/hermes-agent/issues/171433) Mobile app: show raw ::nextsteps-style plugin directives as text; allow clients to declare renderable directives `type/feature` `P3`
- [#171431](https://github.com/NousResearch/hermes-agent/issues/171431) [Feature]: Fallback address on a Desktop connection, so it switches networks on its own `type/feature` `area/config` `P3` `comp/desktop` `desktop/settings` `comp/tui-gateway` `desktop/connection`
- [#171430](https://github.com/NousResearch/hermes-agent/issues/171430) [Bug]: Mobile (Android) shows every presented conversation unread on first open and leaves 5-10 older ones unread `type/bug` `P2` `area/sessions` 💬1
- [#171429](https://github.com/NousResearch/hermes-agent/issues/171429) [Bug]: Mobile (Android) Settings opens inside the sidebar; expanded shows Settings, collapsed shows the conversation rail `type/bug` `P2`
- [#171428](https://github.com/NousResearch/hermes-agent/issues/171428) [Bug]: Mobile (Android) collapsed sidebar shows identical conversation icons under an agent `type/bug` `P2` `area/sessions`

### 🔒 Closed Issues
- [#170703](https://github.com/NousResearch/hermes-agent/issues/170703) [Bug]: Parked secondary profile breaks shared gateway connectivity in Desktop

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,807 · **Open issues:** 1,391 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13422](https://github.com/zeroclaw-labs/zeroclaw/pull/13422) refactor(runtime): decouple skills from agent and core tools
- [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) feat(runtime): opt-in turn-end summary compaction
- [#13424](https://github.com/zeroclaw-labs/zeroclaw/pull/13424) refactor(runtime): decouple sop from agent, core tools, and composition
- [#13425](https://github.com/zeroclaw-labs/zeroclaw/pull/13425) refactor(runtime): decouple cron tools from core tools registry
- [#12343](https://github.com/zeroclaw-labs/zeroclaw/pull/12343) fix(sop): forget a run's revision when its start is rolled back

### 🐛 New Issues
- [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) [Bug]: Gemini top-level tool arguments are silently discarded instead of being parsed `bug`
- [#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453) [Bug]: Retrying an older release can downgrade the Scoop bucket
- [#13452](https://github.com/zeroclaw-labs/zeroclaw/issues/13452) [Feature]: Add a copy button to code blocks in the dashboard chat `enhancement`

### 🔒 Closed Issues
- [#11944](https://github.com/zeroclaw-labs/zeroclaw/issues/11944) [Task]: forget SOP run_revisions entries when a run's start is rolled back

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,729 · **Open issues:** 1,568 · **Last push:** 37d ago

### 🐛 New Issues
- [#7664](https://github.com/nearai/ironclaw/issues/7664) Pluggable memory over MCP: wire the provider, land Mnesis as first consumer, publish the contract `enhancement` 💬3

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,013 · **Open issues:** 132 · **Last push:** 1d ago

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 18d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 44d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 53d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 72d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 80d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 82d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 92d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 100d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 102d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 110d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 1 new
- [[News] Model Hardware Standard Arm](https://www.anthropic.com/news/model-hardware-standard-arm) _2026-12-16_

### OpenAI — 4 new
- [[Policies] Human Rights Commitment](https://openai.com/policies/human-rights-commitment/) _2026-12-17_
- [[Customer-Stories] Brex Daybreak Security Reviews](https://openai.com/business/customer-stories/brex-daybreak-security-reviews/) _2026-12-16_
- [[Customer-Stories] Deutsche Telekom Iaw](https://openai.com/business/customer-stories/deutsche-telekom-iaw/) _2026-12-16_
- [[Customers] Luxuryescapes](https://openai.com/ads/customers/luxuryescapes/)

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [New US bill plans to hold open weight developers permanently liable for any damages committed with the models, even if fine-tuned](https://reddit.com/r/LocalLLaMA/comments/1ym7vtm/new_us_bill_plans_to_hold_open_weight_developers/) ↑1294
- [We served DeepSeek V4 Pro (1.6T) across 11 GPUs in 7 countries over the public internet at 17.8 tok/s (open source)](https://reddit.com/r/LocalLLaMA/comments/1ymnxkb/we_served_deepseek_v4_pro_16t_across_11_gpus_in_7/) ↑234

### r/singularity — top 2 new
- [Astra 6.3 can understand what you're trying to type, even without a keyboard](https://reddit.com/r/singularity/comments/1ymk9fl/astra_63_can_understand_what_youre_trying_to_type/) ↑1463
- [A small device that takes over any Windows PC in 10 seconds and hands full control to an AI (including OpenAI's new Skydive)](https://reddit.com/r/singularity/comments/1ymefss/a_small_device_that_takes_over_any_windows_pc_in/) ↑841

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Logan Kilpatrick from Google DeepMind is joining us LIVE on The ClawCast tomorrow, Dec 16 at 1 PM PT. Come ask him your questions!](https://reddit.com/r/openclaw/comments/1ylz99y/logan_kilpatrick_from_google_deepmind_is_joining/) ↑5
- [OpenClaw's cron burned 136.5M tokens in 4 days (0 human messages)](https://reddit.com/r/openclaw/comments/1ym661c/openclaws_cron_burned_1365m_tokens_in_4_days_0/) ↑4
- [🎄 OpenClaw Holiday Hackathon! Win an NVIDIA DGX Spark and $5,000 in Requesty credits 🦞](https://reddit.com/r/openclaw/comments/1ymlwtc/openclaw_holiday_hackathon_win_an_nvidia_dgx/) ↑2
- [The ClawCast #19 — Logan Kilpatrick on Gemini Neon, Gemini Titanium, Evals & Personal Agents](https://reddit.com/r/openclaw/comments/1ymqbk8/the_clawcast_19_logan_kilpatrick_on_gemini_neon/) ↑1
- [Anyone using email as their main interface to OpenClaw?](https://reddit.com/r/openclaw/comments/1ymeymx/anyone_using_email_as_their_main_interface_to/) ↑0

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
