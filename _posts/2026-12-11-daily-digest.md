---
layout: post
title: "Ecosystem Digest — 2026-12-11"
date: 2026-12-11 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-11
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,985 | 5 | 7 | 10 | 2 |
| **hermesagent** | 270,278 | 8 | 5 | 10 | 3 |
| **ZeroClaw** | 33,734 | 10 | 5 | 10 | 0 |
| **IronClaw** | 12,724 | 1 | 1 | 0 | 0 |
| **Moltis** | 3,001 | 1 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,985 · **Open issues:** 10,394 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.9-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9-beta.3) — openclaw 2026.12.9-beta.3
- [v2026.12.8](https://github.com/openclaw/openclaw/releases/tag/v2026.12.8) — openclaw 2026.12.8

### ✅ Merged PRs
- [#217967](https://github.com/openclaw/openclaw/pull/217967) feat(plugin-sdk): add vendor model row lookup for hosted models
- [#217557](https://github.com/openclaw/openclaw/pull/217557) improve: verify automation access after upgrades
- [#215317](https://github.com/openclaw/openclaw/pull/215317) fix: report changed execution settings accurately when steering falls back to a follow-up
- [#211438](https://github.com/openclaw/openclaw/pull/211438) fix: tell a lone Discord voice speaker about a lost connection and stop unconfirmed completion claims
- [#218079](https://github.com/openclaw/openclaw/pull/218079) fix(acpx): stop idle ACP agent processes that can resume their chat
- [#204121](https://github.com/openclaw/openclaw/pull/204121) fix: WhatsApp and Discord upload voice notes that audio scope rules deny
- [#206577](https://github.com/openclaw/openclaw/pull/206577) fix: explain unreachable sandbox in Files HTML preview
- [#217547](https://github.com/openclaw/openclaw/pull/217547) fix: line up sidebar headers with their lists and make New session the primary action
- [#218065](https://github.com/openclaw/openclaw/pull/218065) fix: explain how to create automations for another agent
- [#216646](https://github.com/openclaw/openclaw/pull/216646) chore: drop the diagnostic Full Release Validation purpose so candidate runs count toward publishing

### 🐛 New Issues
- [#218094](https://github.com/openclaw/openclaw/issues/218094) [Bug]: Codex cron run that recorded no_change still fails on a shell search with no match
- [#218091](https://github.com/openclaw/openclaw/issues/218091) `secrets audit` misses plaintext `gateway.controlUi.github.token`, `gateway.remote.edgeAuth` headers and storage encryption passphrases `clawsweeper:intake:bug` 💬1
- [#218088](https://github.com/openclaw/openclaw/issues/218088) [Feature]: Let operators add host-specific guidance to the exec reviewer prompt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `impact:security` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#218083](https://github.com/openclaw/openclaw/issues/218083) [Bug]: ACP control sync drops a requested thinking level advertised after model selection `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#218074](https://github.com/openclaw/openclaw/issues/218074) Flaky tests seen in 2026.12.12-beta.1 release validation `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬1

### 🔒 Closed Issues
- [#204120](https://github.com/openclaw/openclaw/issues/204120) [Bug]: WhatsApp and Discord voice notes are uploaded for transcription despite tools.media.audio.scope deny rules
- [#210963](https://github.com/openclaw/openclaw/issues/210963) [Bug]: Discord realtime voice (GPT-Live relay): a failed cold connect after idle retirement silently drops the utterance; relay errors are unlogged; an empty consult answer reaches the model as a resu
- [#206154](https://github.com/openclaw/openclaw/issues/206154) [Bug]: Files pane HTML preview gives no routing hint when the widget sandbox is unreachable
- [#217543](https://github.com/openclaw/openclaw/issues/217543) Control UI: sidebar panel headers have no primary action and drift from the list columns in the macOS app
- [#217726](https://github.com/openclaw/openclaw/issues/217726) Automations: cross-agent creation from admin WebChat is rejected with misleading admin/owner guidance
- [#215263](https://github.com/openclaw/openclaw/issues/215263) [Bug]: stored session execution-settings drift mid-turn rejects owner steering ("Execution settings changed during steering preparation")
- [#196713](https://github.com/openclaw/openclaw/issues/196713) [Bug]: Template Add creates an agent with a reserved system ID that cannot be deleted

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 5d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬90 · 19h ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 270,278 · **Open issues:** 55,293 · **Last push:** <1h ago

### 🚀 New Releases
- [v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1) — Hermes Agent v1.0.1
- [canary.20261210T065530Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261210T065530Z-v1.0.0) — Hermes Agent canary canary.20261210T065530Z-v1.0.0
- [canary.20261210T022429Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261210T022429Z-v1.0.0) — Hermes Agent canary canary.20261210T022429Z-v1.0.0

### ✅ Merged PRs
- [#167754](https://github.com/NousResearch/hermes-agent/pull/167754) fix(desktop): Thai text renders in a readable bundled face on every OS (HADESK-507)
- [#167734](https://github.com/NousResearch/hermes-agent/pull/167734) fix(desktop): a resumed goal no longer shows Goal blocked
- [#167730](https://github.com/NousResearch/hermes-agent/pull/167730) fix(kanban): sign Desktop and dashboard comments with the person, not the app
- [#167752](https://github.com/NousResearch/hermes-agent/pull/167752) fix(desktop): menus and popovers open clear of the macOS window controls (HADESK-636)
- [#167806](https://github.com/NousResearch/hermes-agent/pull/167806) Plugins: a tool can ask its own Desktop window, and embed sites that need their own storage
- [#167835](https://github.com/NousResearch/hermes-agent/pull/167835) fix(desktop): Show earlier messages keeps working after a click before the chat connects
- [#167679](https://github.com/NousResearch/hermes-agent/pull/167679) fix(slack): keep channel slash-command text replies ephemeral when commands overlap or run long
- [#167826](https://github.com/NousResearch/hermes-agent/pull/167826) fix(desktop): a signed-out Webapp tab no longer shows the message box
- [#167825](https://github.com/NousResearch/hermes-agent/pull/167825) fix(desktop-e2e): Simple-mode toggle spec covers the new multi-chat tab bar
- [#167818](https://github.com/NousResearch/hermes-agent/pull/167818) fix(cli): long answers wrap between words instead of mid-word

### 🐛 New Issues
- [#167837](https://github.com/NousResearch/hermes-agent/issues/167837) [Feature]: [Desktop] Show the profile/bot avatar on every new chat, not only on the bot's empty canonical chat `type/feature` `P3` `comp/desktop` `area/profiles` `desktop/chat`
- [#167831](https://github.com/NousResearch/hermes-agent/issues/167831) [Feature]: Hermes Desktop redesign feedback: outer window frame and top-left logo badge `type/feature` `P3` `comp/desktop` `desktop/shell`
- [#167828](https://github.com/NousResearch/hermes-agent/issues/167828) [Bug]: [Windows] hermes.exe injects host Python site-packages into bundled 3.14 interpreter, breaking all native extensions `type/bug` `comp/cli` `P2` `area/install-update` `os/windows`
- [#167817](https://github.com/NousResearch/hermes-agent/issues/167817) [Feature]: Add an opt-in provenance check before connecting a remote MCP server `type/feature` `comp/cli` `tool/web` `tool/mcp` `area/auth` `P3`
- [#167814](https://github.com/NousResearch/hermes-agent/issues/167814) Release pipeline: add missed builds to an already-published release `type/feature` `P3`
- [#167812](https://github.com/NousResearch/hermes-agent/issues/167812) Desktop chat search: a common word fills all 20 slots with tool-output hits and buries the chat whose title has it; let the search be scoped to Title / Conversation / All `type/bug` `comp/cli` `P2` `area/sessions` 💬1
- [#167811](https://github.com/NousResearch/hermes-agent/issues/167811) [Feature]: One user surface for agent conversations: list/clear hidden bot + group chats, a kind-picker on New Chat, and a name-click opt-out `type/feature` `P3` `comp/desktop` `area/sessions` `area/profiles` `desktop/sessions` `area/webapp`
- [#167810](https://github.com/NousResearch/hermes-agent/issues/167810) [Feature]: Voice dictation and voice-note transcription in Desktop Discussion / Group Chat rooms `type/feature` `tool/tts` `P3` `comp/desktop` `desktop/chat`

### 🔒 Closed Issues
- [#165232](https://github.com/NousResearch/hermes-agent/issues/165232) [Bug]: Desktop (redesign) - Thai text is still hard to read and its font can't be changed
- [#164451](https://github.com/NousResearch/hermes-agent/issues/164451) [Bug]: Desktop still shows Goal blocked after /goal resume successfully activates the goal
- [#143635](https://github.com/NousResearch/hermes-agent/issues/143635) [Bug]: Desktop Kanban comments are authored as "desktop"
- [#165597](https://github.com/NousResearch/hermes-agent/issues/165597) [Bug]: Desktop redesign - Agent context menu overlaps macOS traffic-light controls
- [#159863](https://github.com/NousResearch/hermes-agent/issues/159863) [Bug]: SQLite BLOB-affinity columns return bytes — system-prompt hashing crashes and message content fails to decode

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,734 · **Open issues:** 1,246 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13203](https://github.com/zeroclaw-labs/zeroclaw/pull/13203) feat(skills): leave the built-in skills out unless a runtime profile turns them on
- [#13114](https://github.com/zeroclaw-labs/zeroclaw/pull/13114) test(tools): cover glob_search through a workspace symlink into an allowed root
- [#12265](https://github.com/zeroclaw-labs/zeroclaw/pull/12265) docs(runtime): record the repeated-call closeout exception for #11868
- [#13245](https://github.com/zeroclaw-labs/zeroclaw/pull/13245) ci(landlock): pin tests to Ubuntu 24.04
- [#13236](https://github.com/zeroclaw-labs/zeroclaw/pull/13236) fix(tools): bound every web_search provider's response body
- [#13229](https://github.com/zeroclaw-labs/zeroclaw/pull/13229) fix(providers): honor configured Gemini timeout_secs
- [#13174](https://github.com/zeroclaw-labs/zeroclaw/pull/13174) feat(gateway): give dashboard conversations generated topic titles
- [#13227](https://github.com/zeroclaw-labs/zeroclaw/pull/13227) fix(providers): honor Telnyx runtime proxy, timeout_secs, and positive max_tokens
- [#13226](https://github.com/zeroclaw-labs/zeroclaw/pull/13226) fix(channels): handle WebSocket pings and silent stalls in DingTalk Stream listener
- [#13222](https://github.com/zeroclaw-labs/zeroclaw/pull/13222) fix(providers): honor OVH custom endpoint, timeout, and max_tokens

### 🐛 New Issues
- [#13253](https://github.com/zeroclaw-labs/zeroclaw/issues/13253) [Feature]: Telegram: public bot mode via trusted_groups = ["*"] and trusted_dm_users` `enhancement`
- [#13250](https://github.com/zeroclaw-labs/zeroclaw/issues/13250) [Bug]: An auto-approved cron tool also approves the shell command it carries on channel and CLI turns
- [#13249](https://github.com/zeroclaw-labs/zeroclaw/issues/13249) [Bug]: Events still queued for the log writer are lost when the process exits `bug`
- [#13248](https://github.com/zeroclaw-labs/zeroclaw/issues/13248) [Bug]: Trace events are silently dropped when the log writer falls behind `bug`
- [#13246](https://github.com/zeroclaw-labs/zeroclaw/issues/13246) [Bug]: Resetting a session while its title request is pending stores the old topic on the cleared session `bug`
- [#13244](https://github.com/zeroclaw-labs/zeroclaw/issues/13244) [Bug]: install.sh --dry-run accepts an unknown feature with --preset full, or when it would clone `bug`
- [#13233](https://github.com/zeroclaw-labs/zeroclaw/issues/13233) ci: Advisory scan failed — 2026-12-10 `security` `risk:high`
- [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) [Feature]: OpenAI-compatible images endpoint for `image_gen` (generation and edits), including self-hosted servers 💬1
- [#13207](https://github.com/zeroclaw-labs/zeroclaw/issues/13207) Ollama: an unset `timeout_secs` cuts a local model off at 120 s; the family's 600 s default never applies `bug` `provider:ollama`
- [#13206](https://github.com/zeroclaw-labs/zeroclaw/issues/13206) Anthropic: send long requests as streams even when the turn isn't streamed `bug` `provider` `provider:anthropic`

### 🔒 Closed Issues
- [#13197](https://github.com/zeroclaw-labs/zeroclaw/issues/13197) [Feature]: Leave the built-in zeroclaw-docs guide out of agents by default
- [#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) [Feature]: Show a short topic summary for each conversation in the session picker
- [#13192](https://github.com/zeroclaw-labs/zeroclaw/issues/13192) [Bug]: `zeroclaw config schema --path` prints the whole schema instead of the property's fragment
- [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) Slack Socket Mode: no client-side liveness detection — a silently dead connection parks the read loop forever (28h silent outage observed)
- [#12899](https://github.com/zeroclaw-labs/zeroclaw/issues/12899) [Feature]: Start a new web chat conversation from a link (/agent/<alias>/new)

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,724 · **Open issues:** 1,565 · **Last push:** 31d ago

### 🐛 New Issues
- [#8177](https://github.com/nearai/ironclaw/issues/8177) Did NEAR.com Kill the opensource maintenance of ironclaw ?

### 🔒 Closed Issues
- [#365](https://github.com/nearai/ironclaw/issues/365) Simplify installers

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,001 · **Open issues:** 107 · **Last push:** <1h ago

### 🐛 New Issues
- [#1362](https://github.com/moltis-org/moltis/issues/1362) [Bug]: Web UI stuck on "disconnected" when an ad blocker is installed — script chunk named `branding.js` gets blocked `bug`

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 12d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 38d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 47d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 66d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 74d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 76d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 86d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 94d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 96d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 104d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 3 new
- [[News] Risk Report Updates](https://www.anthropic.com/news/risk-report-updates) _2026-12-11_
- [[Research] Acceleration In Ai Capabilities](https://www.anthropic.com/research/acceleration-in-ai-capabilities) _2026-12-10_
- [[Working-Papers] 2026 04](https://www.anthropic.com/research/working-papers/2026-04) _2026-12-10_

### OpenAI — 3 new
- [[Form] Creator Community](https://openai.com/form/creator-community/) _2026-12-11_
- [[Education] Countries](https://openai.com/education/countries/) _2026-12-11_
- [[Policies] Au Privacy Information](https://openai.com/policies/au-privacy-information/) _2026-12-10_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [I’m doing my part…](https://reddit.com/r/LocalLLaMA/comments/1yhsneb/im_doing_my_part/) ↑4719
- [Google Research Teases 72.6B 4.1A MoE Model](https://reddit.com/r/LocalLLaMA/comments/1yhjrsp/google_research_teases_726b_41a_moe_model/) ↑1074
- [Only USA private models are allowed to do agentic hacks](https://reddit.com/r/LocalLLaMA/comments/1yhpa0h/only_usa_private_models_are_allowed_to_do_agentic/) ↑471
- [Crackdown on open models with KYC](https://reddit.com/r/LocalLLaMA/comments/1yhshnw/crackdown_on_open_models_with_kyc/) ↑314
- [Oppose the TRACE Act! Write your congress reps ASAP!](https://reddit.com/r/LocalLLaMA/comments/1yho87d/oppose_the_trace_act_write_your_congress_reps_asap/) ↑236

### r/singularity — top 5 new
- [Dario Amodei Is TIME’s 2026 Person of the Year](https://reddit.com/r/singularity/comments/1yhijm8/dario_amodei_is_times_2026_person_of_the_year/) ↑1004
- [Let us take your jobs and then we’ll give you UBI back, we swear. Trust the trillionaires folks they only care about you.](https://reddit.com/r/singularity/comments/1yhbg85/let_us_take_your_jobs_and_then_well_give_you_ubi/) ↑931
- [Across 220.7 million driverless miles, Waymo triggered only 12 bodily injury claims and 45 property damage claims, cutting injury liability by 95.2% compared to human drivers in a new Swiss Re insuran](https://reddit.com/r/singularity/comments/1yhs776/across_2207_million_driverless_miles_waymo/) ↑872
- [Google DeepMind launches AlphaFold Kinome, an AI model that predicts how cells process signals, bringing us one step closer to creating a virtual cell; also releases 150 million+ cell-signaling predic](https://reddit.com/r/singularity/comments/1yhk1dd/google_deepmind_launches_alphafold_kinome_an_ai/) ↑652
- [Dario says people like Jensen Huang and Mark Zuckerberg don’t understand the complexity of AI systems](https://reddit.com/r/singularity/comments/1yhv7be/dario_says_people_like_jensen_huang_and_mark/) ↑586

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [OpenClaw 2026.12.7 patch is out with fixes for the Google AI Ultra subscription experience](https://reddit.com/r/openclaw/comments/1yh7rtq/openclaw_2026127_patch_is_out_with_fixes_for_the/) ↑19
- [Turns out our lobster has a thing for Geminis. 🦞💕](https://reddit.com/r/openclaw/comments/1yhuedd/turns_out_our_lobster_has_a_thing_for_geminis/) ↑7
- [The easiest way to connect your Claw to the tools you use every day: just ask.](https://reddit.com/r/openclaw/comments/1yht6iv/the_easiest_way_to_connect_your_claw_to_the_tools/) ↑7
- [I built a free, self-hosted control plane for OpenClaw after outgrowing a single container](https://reddit.com/r/openclaw/comments/1yhond6/i_built_a_free_selfhosted_control_plane_for/) ↑5
- [7 months ago, I bought the Mini PC, Set up OC](https://reddit.com/r/openclaw/comments/1yhhcs5/7_months_ago_i_bought_the_mini_pc_set_up_oc/) ↑4

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
