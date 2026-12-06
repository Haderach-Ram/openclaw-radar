---
layout: post
title: "Ecosystem Digest — 2026-12-06"
date: 2026-12-06 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-06
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,703 | 11 | 4 | 10 | 3 |
| **hermesagent** | 268,569 | 6 | 4 | 10 | 0 |
| **ZeroClaw** | 33,692 | 3 | 3 | 10 | 0 |
| **IronClaw** | 12,719 | 0 | 0 | 0 | 0 |
| **Moltis** | 2,997 | 0 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,703 · **Open issues:** 9,819 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.3) — openclaw 2026.12.3
- [v2026.10.35](https://github.com/openclaw/openclaw/releases/tag/v2026.10.35) — openclaw 2026.10.35
- [v2026.12.6-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1) — openclaw 2026.12.6-beta.1

### ✅ Merged PRs
- [#213509](https://github.com/openclaw/openclaw/pull/213509) fix(worktrees): start explicit default-branch bases at origin's current tip
- [#213544](https://github.com/openclaw/openclaw/pull/213544) fix: show attached plugin context as a compact chip in the dock composer
- [#213604](https://github.com/openclaw/openclaw/pull/213604) fix: reveal older chat Find matches during a streaming reply
- [#213643](https://github.com/openclaw/openclaw/pull/213643) fix: remove forgotten session quotes from dreaming reports
- [#213553](https://github.com/openclaw/openclaw/pull/213553) fix(usage): sum stored usage while sessions are recounted and keep deleted spend
- [#213653](https://github.com/openclaw/openclaw/pull/213653) fix(workers): refill consumed reserves at the admitted commit
- [#212391](https://github.com/openclaw/openclaw/pull/212391) fix: finish the first switch to dev on the new release
- [#213476](https://github.com/openclaw/openclaw/pull/213476) fix(subagents): resume a running child after a graceful Gateway restart
- [#213648](https://github.com/openclaw/openclaw/pull/213648) refactor(memory): share startup test cleanup
- [#213645](https://github.com/openclaw/openclaw/pull/213645) Revert "fix(plugins): run npm for Git and archive plugin installs only after the plugin is accepted (#213381)"

### 🐛 New Issues
- [#213666](https://github.com/openclaw/openclaw/issues/213666) [Feature]: Global toggle to disable Control UI split view `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` `impact:ux-friction` 💬1
- [#213663](https://github.com/openclaw/openclaw/issues/213663) [Bug]: typesafe plugin strips/mangles tag from Ollama model id in decisionModel ref, causing 404 and opaque error codes `bug` `no-stale` `bug:behavior` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬2
- [#213659](https://github.com/openclaw/openclaw/issues/213659) Phone chat sheet: expand button shows the desktop side-panel icon `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#213655](https://github.com/openclaw/openclaw/issues/213655) Debug capture redaction should match request redaction `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:security` `issue-rating: 🦞 diamond lobster` 💬1
- [#213654](https://github.com/openclaw/openclaw/issues/213654) [Bug]: 2026.12.3 native Codex prompt preparation takes 4–6.5 minutes; watchdog failures withhold follow-ups `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬1
- [#213652](https://github.com/openclaw/openclaw/issues/213652) Moving a Telegram automation to another chat keeps the previous chat’s topic `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#213649](https://github.com/openclaw/openclaw/issues/213649) Pinning Deepgram’s default transcription model ignores the configured base URL `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#213647](https://github.com/openclaw/openclaw/issues/213647) Config-reload package smoke can fail before the gateway finishes startup `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213646](https://github.com/openclaw/openclaw/issues/213646) [Feature]: Strict single-request inference with exclusive OAuth profile selection `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `impact:auth-provider` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#213644](https://github.com/openclaw/openclaw/issues/213644) [Feature] Native acp-antigravity harness: Claude/GPT models on Google AI Ultra are hidden from OpenClaw (client allowlist) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#213637](https://github.com/openclaw/openclaw/issues/213637) Wear OS: refreshing a chat after a missed send failure leaves the composer blocked `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#213642](https://github.com/openclaw/openclaw/issues/213642) Memory forget leaves selected session quotes in dreaming reports
- [#212358](https://github.com/openclaw/openclaw/issues/212358) Switching an npm install to dev reports failure after the new Gateway migrates its data
- [#213483](https://github.com/openclaw/openclaw/issues/213483) ACP can finish a partial reply after reconnecting before a tool starts
- [#210838](https://github.com/openclaw/openclaw/issues/210838) [Bug]: Doctor skips legacy session-entry rows in agent DBs it upgrades in the same run (2026.9.x -> 2026.11.13 / 2026.12.1 cannot complete)

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 21h ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬89 · 2d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 268,569 · **Open issues:** 54,356 · **Last push:** <1h ago

### ✅ Merged PRs
- [#164081](https://github.com/NousResearch/hermes-agent/pull/164081) fix(ts): typecheck ui-tui tests and wire website typecheck into CI
- [#164789](https://github.com/NousResearch/hermes-agent/pull/164789) fix(desktop): constrain tool-group CSS grids to prevent clipping
- [#164790](https://github.com/NousResearch/hermes-agent/pull/164790) fix(desktop): uniform Portal custom-skin split panes, composer scaling, and Tab Strip gating (HADESK-253)
- [#164806](https://github.com/NousResearch/hermes-agent/pull/164806) fix(desktop): keep Portal long chats pinned across status-row grow-back and pin-scroll races
- [#164384](https://github.com/NousResearch/hermes-agent/pull/164384) fix(gateway): never move the dashboard of an agent Hermes Cloud runs
- [#164757](https://github.com/NousResearch/hermes-agent/pull/164757) fix(desktop): coalesce primary gateway request recovery with boot reconnect
- [#164764](https://github.com/NousResearch/hermes-agent/pull/164764) fix(delegation): subagents get an unlimited iteration budget by default
- [#164680](https://github.com/NousResearch/hermes-agent/pull/164680) chore(ruff): enable 15 low-effort bug-finding rules (LOG014, PLE0704, F402, B018, …)
- [#164756](https://github.com/NousResearch/hermes-agent/pull/164756) test(desktop-e2e): accept Portal "Check for updates" in update harness openAbout
- [#164742](https://github.com/NousResearch/hermes-agent/pull/164742) fix(mcp): align untrusted readOnlyHint E2E tests and refusal copy

### 🐛 New Issues
- [#164817](https://github.com/NousResearch/hermes-agent/issues/164817) Hermes Agent MCP is listed on MCP ServerList `P3`
- [#164816](https://github.com/NousResearch/hermes-agent/issues/164816) [Feature]: Desktop "Waiting on you" inbox for all pending questions, without the short clarify timeout `type/feature` `P3` `comp/desktop` `area/profiles` `comp/tui-gateway`
- [#164797](https://github.com/NousResearch/hermes-agent/issues/164797) Redactor incorrectly masks non-secret PostgreSQL authentication method configuration `type/bug` `comp/agent` `P2`
- [#164791](https://github.com/NousResearch/hermes-agent/issues/164791) browser_vault enter_code: Desktop code card is answered, but the tool returns prompt_unavailable; filled split-OTP boxes are also ignored by React `type/bug` `comp/tools` `tool/browser` `area/auth` `P2`
- [#164787](https://github.com/NousResearch/hermes-agent/issues/164787) [Bug]: local faster-whisper reports a silent capture as an empty success (no no_speech, nothing above INFO) `type/bug` `tool/tts` `P2` 💬1
- [#164786](https://github.com/NousResearch/hermes-agent/issues/164786) feat(gateway): a working folder for hosted Group Chats (groups.context workspace) `type/feature` `comp/gateway` `tool/terminal` `tool/memory` `P3` `area/sessions`

### 🔒 Closed Issues
- [#162912](https://github.com/NousResearch/hermes-agent/issues/162912) [Bug]: Desktop (redesign) - portal shell ignores desktop skins; appearance plugin keys claim-fail with no consumer
- [#154265](https://github.com/NousResearch/hermes-agent/issues/154265) Kanban owner-admission race: 'unknown' admission treated as fatal, drains card failure budget
- [#164003](https://github.com/NousResearch/hermes-agent/issues/164003) [Bug]: Desktop (redesign) — Message bubble transparency slider has no effect in the portal shell
- [#81700](https://github.com/NousResearch/hermes-agent/issues/81700) Gateway: false-positive "Stale systemd unit detected" warning when the unit is owned by the system manager

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,692 · **Open issues:** 1,281 · **Last push:** 3h ago

### ✅ Merged PRs
- [#12847](https://github.com/zeroclaw-labs/zeroclaw/pull/12847) fix(install): fail when a prebuilt release cannot be installed
- [#12841](https://github.com/zeroclaw-labs/zeroclaw/pull/12841) fix(gateway): persist conversation history for webhook channels
- [#12839](https://github.com/zeroclaw-labs/zeroclaw/pull/12839) fix(infra): keep created_at of retained rows when replacing an ACP transcript
- [#12835](https://github.com/zeroclaw-labs/zeroclaw/pull/12835) fix(runtime): carry tool_call_dedup_exempt through the delegate fallback runtime
- [#12819](https://github.com/zeroclaw-labs/zeroclaw/pull/12819) fix(web): use the entered provider URL for Quickstart model discovery
- [#12812](https://github.com/zeroclaw-labs/zeroclaw/pull/12812) fix(channels): lower the breadcrumb flag from the cap alone when hydrating
- [#12809](https://github.com/zeroclaw-labs/zeroclaw/pull/12809) fix(runtime): enforce the risk profile's approvals on unattended agent runs
- [#12782](https://github.com/zeroclaw-labs/zeroclaw/pull/12782) fix(memory): enforce owner-scoped supersession for named agents
- [#12775](https://github.com/zeroclaw-labs/zeroclaw/pull/12775) fix(memory): guard SQLite embedding repairs against concurrent edits
- [#12770](https://github.com/zeroclaw-labs/zeroclaw/pull/12770) fix(channels/discord): run chat commands that follow the bot mention

### 🐛 New Issues
- [#13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094) [Bug]: Tool schema cleaning drops constraints beside anyOf and oneOf
- [#13088](https://github.com/zeroclaw-labs/zeroclaw/issues/13088) [Feature]: Telegram: topic-scoped trusted_groups entries `enhancement`
- [#12969](https://github.com/zeroclaw-labs/zeroclaw/issues/12969) [Feature]: Clarify memory backend labels for inert per-agent selectors `enhancement` 💬1

### 🔒 Closed Issues
- [#11675](https://github.com/zeroclaw-labs/zeroclaw/issues/11675) [Bug]: ACP session store re-stamps created_at of every acp_messages and acp_tool_calls row when a trimmed transcript is replaced
- [#10968](https://github.com/zeroclaw-labs/zeroclaw/issues/10968) [Bug]: Unattended agent turns (cron, heartbeat, headless SOP, spawn_subagent) run with no ApprovalManager, so risk-profile tool approvals are silently inert
- [#12766](https://github.com/zeroclaw-labs/zeroclaw/issues/12766) [Bug]: gateway does not answer /health during startup while MCP tool listings connect, so liveness probes restart the daemon during an MCP outage

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,719 · **Open issues:** 1,575 · **Last push:** 26d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 2,997 · **Open issues:** 130 · **Last push:** 43d ago

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 7d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 33d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 42d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 61d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 69d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 71d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 81d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 89d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 91d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 99d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 1 new
- [[News] Joint Statement Cryptography](https://www.anthropic.com/news/joint-statement-cryptography) _2026-12-05_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [Qwen4-35B-A3B Unbound training is almost complete — it kinda mogs every other uncensored version out there and outperforms the stock model in every axis, extremely strong RP improvement too](https://reddit.com/r/LocalLLaMA/comments/1ydtpva/qwen435ba3b_unbound_training_is_almost_complete/) ↑229
- [With the drop of Qwen4, want to remind you all you can Abliterate any model on your own GPUs](https://reddit.com/r/LocalLLaMA/comments/1ydvqin/with_the_drop_of_qwen4_want_to_remind_you_all_you/) ↑148

### r/singularity — top 5 new
- [I don't think people really consider or understand what is currently happening in the AI space. If other countries do not rapidly reconsider their level of AI investment AI could become the greatest t](https://reddit.com/r/singularity/comments/1ydjzc2/i_dont_think_people_really_consider_or_understand/) ↑885
- [Google just dropped 28K math ⁠⁠⁠research papers on GitHub, all audited and translated i⁠nto Lean by AI](https://reddit.com/r/singularity/comments/1ydrp55/google_just_dropped_28k_math_research_papers_on/) ↑840
- [Sonnet 5.6 (next) created this animation entirely in code with Three.js, excluding sound effects!](https://reddit.com/r/singularity/comments/1ydkb8v/sonnet_56_next_created_this_animation_entirely_in/) ↑528
- [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://reddit.com/r/singularity/comments/1ydn2s3/joint_statement_from_anthropic_and_openai_on/) ↑450
- [In ur daily breakthrough of the decade: today OpenAI dropped a 6-paper, Fields Medal-level math claim on GitHub](https://reddit.com/r/singularity/comments/1ydcd66/in_ur_daily_breakthrough_of_the_decade_today/) ↑360

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Update 2026.12.1 Went Smooth](https://reddit.com/r/openclaw/comments/1yd9lm3/update_2026121_went_smooth/) ↑12
- [Token plan alternatives (dec26)](https://reddit.com/r/openclaw/comments/1ydgu0u/token_plan_alternatives_dec26/) ↑2
- [Did you know you can use Requesty in OpenClaw to reach hundreds of models with a single API key?](https://reddit.com/r/openclaw/comments/1ydbbew/did_you_know_you_can_use_requesty_in_openclaw_to/) ↑0

### X — @openclaw
- [We’re seeing a lot of this](https://x.com/openclaw/status/2129320949023662565) ↑0 🔁0 · recent
- [This is the way](https://x.com/openclaw/status/2129319844416004282) ↑0 🔁0 · recent
- [DJ Molt](https://x.com/openclaw/status/2129117427720135138) ↑0 🔁0 · recent
- [Being Claw pilled looks different for everyone](https://x.com/openclaw/status/2129116839636836757) ↑0 🔁0 · recent
- [Did you know you can use 
@RequestyAI
 in OpenClaw to reach hundreds of models with a single API key?


https://
request](https://x.com/openclaw/status/2129107276673986922) ↑0 🔁0 · recent


### X — @steipete
- [bitter lesson strikes again. Latest gen models don’t need my clis anymore, they just crack open sqlite without issues.](https://x.com/steipete/status/2129344796506657146) ↑0 🔁0 · recent
- [You can share your location to your dot via iMessage. 

Combine this with 
https://
github.com/openclaw/spogo and my dot](https://x.com/steipete/status/2129331569391550546) ↑0 🔁0 · recent
- [/r/dot/claw,grokbot or whatever you use these days.](https://x.com/steipete/status/2129332031926800569) ↑0 🔁0 · recent
- [Ask your dot to install 
https://
github.com/openclaw/imsgc
rawl
… or 
https://
github.com/openclaw/wacra
wl
… to access](https://x.com/steipete/status/2129329840520339954) ↑0 🔁0 · recent
- [dot usage is free and ~unlimited and doesn’t count against your sub limit so go wild!](https://x.com/steipete/status/2129330053276426242) ↑0 🔁0 · recent
---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
