---
layout: post
title: "Ecosystem Digest — 2026-12-25"
date: 2026-12-25 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-25
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,750 | 9 | 7 | 10 | 2 |
| **hermesagent** | 276,001 | 7 | 1 | 6 | 3 |
| **ZeroClaw** | 33,904 | 4 | 0 | 1 | 0 |
| **IronClaw** | 12,728 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,033 | 0 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,750 · **Open issues:** 10,061 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.21-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21-beta.3) — openclaw 2026.12.21-beta.3
- [v2026.12.20](https://github.com/openclaw/openclaw/releases/tag/v2026.12.20) — openclaw 2026.12.20

### ✅ Merged PRs
- [#232427](https://github.com/openclaw/openclaw/pull/232427) docs(backup): say where agent chats are stored and which backups include them
- [#232429](https://github.com/openclaw/openclaw/pull/232429) fix(ui): keep held keys from answering a new prompt
- [#232385](https://github.com/openclaw/openclaw/pull/232385) fix: make Runway Veo videos in 1080p when you ask for it
- [#232344](https://github.com/openclaw/openclaw/pull/232344) refactor(codex): share setup across prompt projection tests
- [#232317](https://github.com/openclaw/openclaw/pull/232317) fix(cli): honor --json for skills install
- [#232394](https://github.com/openclaw/openclaw/pull/232394) fix: let agent commands reach Gemini Live when the secret egress proxy is on
- [#232299](https://github.com/openclaw/openclaw/pull/232299) fix(cli): recognize positional channels after the setup option terminator
- [#232411](https://github.com/openclaw/openclaw/pull/232411) fix(vydra): return the hosted link when a finished video is too large to save
- [#232367](https://github.com/openclaw/openclaw/pull/232367) improve: reduce PostgreSQL writes when refreshing agent cache entries
- [#232416](https://github.com/openclaw/openclaw/pull/232416) fix(cli): explain when saved settings wait for a Gateway restart

### 🐛 New Issues
- [#232426](https://github.com/openclaw/openclaw/issues/232426) [Bug]: Browser downloads always fail in the Docker sandbox browser: "output directory changed while writing file" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#232424](https://github.com/openclaw/openclaw/issues/232424) [Bug]: Browser tool types into the wrong field when an old ref is reused `bug` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#232421](https://github.com/openclaw/openclaw/issues/232421) [Feature]: Let a plugin save each accepted WhatsApp group message before batching, mention gating and reply dispatch `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` 💬1
- [#232419](https://github.com/openclaw/openclaw/issues/232419) [Bug]: OpenCode ACP free-tier HTTP 429 does not trigger model fallback `bug` `bug:crash` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `impact:auth-provider` `issue-rating: 🦐 gold shrimp` 💬1
- [#232407](https://github.com/openclaw/openclaw/issues/232407) [Feature]: Say how long a question waits for your answer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#232406](https://github.com/openclaw/openclaw/issues/232406) [Bug]: Android chat drops the question you answered, and after a restart your answer too `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#232402](https://github.com/openclaw/openclaw/issues/232402) openclaw mcp unset does not honor --json `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#232399](https://github.com/openclaw/openclaw/issues/232399) mcp doctor reports missing command or TLS file when relative paths traverse a symlinked directory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#232398](https://github.com/openclaw/openclaw/issues/232398) [Docs Bug]: Timezones overview omits the per-automation active-hours time zone `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1

### 🔒 Closed Issues
- [#224673](https://github.com/openclaw/openclaw/issues/224673) Update failure: requested (2026.12.1)
- [#231208](https://github.com/openclaw/openclaw/issues/231208) Update failure: requested (2026.12.2)
- [#232316](https://github.com/openclaw/openclaw/issues/232316) skills install ignores parent --json and rejects leaf --json
- [#232393](https://github.com/openclaw/openclaw/issues/232393) [Bug]: Secret egress proxy refuses paths that start with //, so Google's Python SDK can't open Gemini Live
- [#232297](https://github.com/openclaw/openclaw/issues/232297) channels add rejects channel setup flags when positional channel follows --
- [#232255](https://github.com/openclaw/openclaw/issues/232255) [Feature]: Reduce PostgreSQL WAL when refreshing agent cache entries without slowing voice lookups
- [#232114](https://github.com/openclaw/openclaw/issues/232114) [Bug]: Deleting an automation leaves its commands running with no way to stop them

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 19d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬94 · 13h ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 276,001 · **Open issues:** 58,916 · **Last push:** <1h ago

### 🚀 New Releases
- [v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1) — Hermes Agent v1.1.1
- [canary.20261224T205128Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261224T205128Z-v1.1.1) — Hermes Agent canary canary.20261224T205128Z-v1.1.1
- [canary.20261224T064601Z-v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261224T064601Z-v1.1.0) — Hermes Agent canary canary.20261224T064601Z-v1.1.0

### ✅ Merged PRs
- [#176099](https://github.com/NousResearch/hermes-agent/pull/176099) fix(gateway): the host owner probe and backend activation do not follow redirects
- [#176098](https://github.com/NousResearch/hermes-agent/pull/176098) fix(local-models): llama-server does not inherit credentials whose names carry no marker
- [#175921](https://github.com/NousResearch/hermes-agent/pull/175921) fix(desktop): finish an AppImage update after Restart to update without asking again
- [#176092](https://github.com/NousResearch/hermes-agent/pull/176092) test: start every pooled test file with the worker's own signal handlers
- [#176045](https://github.com/NousResearch/hermes-agent/pull/176045) fix(desktop): rewrite segment parent ids to resumed owner before canonical mutations (HADESK-1259)
- [#176008](https://github.com/NousResearch/hermes-agent/pull/176008) fix(install): fresh installs show live progress for the whole download (salvage #173516)

### 🐛 New Issues
- [#176116](https://github.com/NousResearch/hermes-agent/issues/176116) [Feature]: Let a clarify question carry files, shown as tappable pills in the question card (mobile + desktop) `type/feature` `comp/gateway` `P3` `comp/tui-gateway`
- [#176109](https://github.com/NousResearch/hermes-agent/issues/176109) [Feature]: Agent-created Projects from CLI, messaging and container sessions (project-keeper skill) `type/feature` `comp/cli` `tool/skills` `backend/docker` `P3`
- [#176108](https://github.com/NousResearch/hermes-agent/issues/176108) [Bug]: HeartBeat 2.0 Own Time exposes the full internal wake prompt in Bot Chat `type/bug` `comp/gateway` `P3` `area/webapp` 💬1
- [#176104](https://github.com/NousResearch/hermes-agent/issues/176104) [Bug]: Linux AppImage update still leaves the gateway in a 203/EXEC loop when /home is a symlink (Bazzite/Silverblue), #168565 fallback never matches `type/bug` `P2` `comp/desktop` 💬1
- [#176090](https://github.com/NousResearch/hermes-agent/issues/176090) Desktop plugin SDK: let host.openSession focus a pending approval card `type/feature` `P3` `comp/desktop` `area/sessions` `desktop/chat` 💬1
- [#176088](https://github.com/NousResearch/hermes-agent/issues/176088) [Feature]: Separate "Computer use" Bridge from Electron app `type/feature` `comp/tools` `backend/local` `P3` `comp/desktop` `area/webapp` 💬1
- [#176084](https://github.com/NousResearch/hermes-agent/issues/176084) [Bug]: Desktop: signing in from the free model sets no default, so a free account's first message goes to a paid model and is refused `type/bug` `comp/cli` `provider/nous` `area/config` `P2` `area/billing` 💬1

### 🔒 Closed Issues
- [#154576](https://github.com/NousResearch/hermes-agent/issues/154576) opencode-go supports_vision_tool_messages veto is overbroad for codex_responses-wire models (muse-spark)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,904 · **Open issues:** 1,087 · **Last push:** <1h ago

### ✅ Merged PRs
- [#12449](https://github.com/zeroclaw-labs/zeroclaw/pull/12449) feat(mcp): generic OAuth 2.1 authorization-code + PKCE sign-in for remote MCP servers

### 🐛 New Issues
- [#13686](https://github.com/zeroclaw-labs/zeroclaw/issues/13686) [Feature]: Reduce ambiguity between Database Memory vs MEMORY.md and allow custom automatic prompt injection `enhancement`
- [#13683](https://github.com/zeroclaw-labs/zeroclaw/issues/13683) [Bug]: WebUI saves chat_template_kwargs as string instead of object `bug`
- [#13673](https://github.com/zeroclaw-labs/zeroclaw/issues/13673) [Bug]: tool_search counts "the" and "a" like any other word, so keyword searches return the wrong tools `bug` `tool`
- [#13663](https://github.com/zeroclaw-labs/zeroclaw/issues/13663) [Bug]: Dashboard session list keeps blank sessions (never-used and cleared) since #10412 `bug`

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,728 · **Open issues:** 1,568 · **Last push:** 45d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,033 · **Open issues:** 122 · **Last push:** 2d ago

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 26d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 52d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 61d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 80d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 88d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 90d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 100d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 108d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 110d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 118d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [Huang: Nvidia Will Now Be a Frontier AI Model Company](https://reddit.com/r/LocalLLaMA/comments/1ysi35q/huang_nvidia_will_now_be_a_frontier_ai_model/) ↑2204
- [I trained the world's safest AI. It only says "Merry Christmas!".](https://reddit.com/r/LocalLLaMA/comments/1yss4uf/i_trained_the_worlds_safest_ai_it_only_says_merry/) ↑912
- [Frontier AI capabilities reach 48GB laptops in 11.2 months on average — MacBook Pro could run AI as capable as Claude Fable 5 by mid-2027](https://reddit.com/r/LocalLLaMA/comments/1ysu9cc/frontier_ai_capabilities_reach_48gb_laptops_in/) ↑857
- [The market is flooded with GPUs now. Why?](https://reddit.com/r/LocalLLaMA/comments/1ysv0nw/the_market_is_flooded_with_gpus_now_why/) ↑574
- [The dangers of restricting open source models. Even many here don't fully grasp all the implications.](https://reddit.com/r/LocalLLaMA/comments/1ystdih/the_dangers_of_restricting_open_source_models/) ↑263

### r/singularity — top 2 new
- [🚨HOLY MOLY. Anthropic has already filed patent applications covering 8 of Claude's 270 conjectures. Scientists applying for its research grants must also accept that Anthropic may independently pursue](https://reddit.com/r/singularity/comments/1ysmi1c/holy_moly_anthropic_has_already_filed_patent/) ↑1856
- [This is the song OpenAi's agents wrote and played during the wedding](https://reddit.com/r/singularity/comments/1ysv1aq/this_is_the_song_openais_agents_wrote_and_played/) ↑413

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Merry Christmas... err... Clawmas! 🎄🦞](https://reddit.com/r/openclaw/comments/1ysvlnl/merry_christmas_err_clawmas/) ↑20
- [Want to make your OpenClaw 10x cheaper? Same task, same model: $0.055 alone, $0.005 with nightskill](https://reddit.com/r/openclaw/comments/1yshsca/want_to_make_your_openclaw_10x_cheaper_same_task/) ↑15
- [I built an open-source financial market research agent with OpenClaw](https://reddit.com/r/openclaw/comments/1ysr20f/i_built_an_opensource_financial_market_research/) ↑8
- [A stolen key alone can't drain your Safe: Telegram Openclaw co-signer plugin](https://reddit.com/r/openclaw/comments/1ysg2dg/a_stolen_key_alone_cant_drain_your_safe_telegram/) ↑4

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
