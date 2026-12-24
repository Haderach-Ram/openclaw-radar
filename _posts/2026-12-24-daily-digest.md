---
layout: post
title: "Ecosystem Digest — 2026-12-24"
date: 2026-12-24 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-24
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,688 | 8 | 8 | 10 | 2 |
| **hermesagent** | 275,763 | 7 | 1 | 3 | 2 |
| **ZeroClaw** | 33,898 | 8 | 4 | 10 | 0 |
| **IronClaw** | 12,728 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,033 | 0 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,688 · **Open issues:** 9,990 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.21-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21-beta.2) — openclaw 2026.12.21-beta.2
- [v2026.12.19](https://github.com/openclaw/openclaw/releases/tag/v2026.12.19) — openclaw 2026.12.19

### ✅ Merged PRs
- [#209599](https://github.com/openclaw/openclaw/pull/209599) fix: move to the fallback model when a Z.AI plan limit is hit, even without an error message
- [#231675](https://github.com/openclaw/openclaw/pull/231675) feat(abliteration): add Arlen-1 and Large Flash v2
- [#188327](https://github.com/openclaw/openclaw/pull/188327) fix(workboard): scope lifecycle hydration to linked cards
- [#231649](https://github.com/openclaw/openclaw/pull/231649) fix(subagents): keep stopped parents from waking after a restart
- [#231674](https://github.com/openclaw/openclaw/pull/231674) fix(test): stop a slow agent deletion from failing the two-operator readiness test
- [#231663](https://github.com/openclaw/openclaw/pull/231663) fix: show billing errors once in automation details
- [#231665](https://github.com/openclaw/openclaw/pull/231665) perf(knowledge): skip link parsing for plain records
- [#231661](https://github.com/openclaw/openclaw/pull/231661) fix(test): expect Google Vertex in the Google plugin's audio provider contract
- [#231654](https://github.com/openclaw/openclaw/pull/231654) fix: keep the Gateway responsive when agents look up a session by key
- [#231656](https://github.com/openclaw/openclaw/pull/231656) fix: stop the phone model picker test from failing on busy CI runners

### 🐛 New Issues
- [#231687](https://github.com/openclaw/openclaw/issues/231687) [Bug]: Session update burst test fails when the CI machine is busy `bug`
- [#231683](https://github.com/openclaw/openclaw/issues/231683) [Bug]: Changing the proxy sign-in list locks out people who keep access and switches off their automations `bug` `regression` `clawsweeper:intake:bug` 💬1
- [#231682](https://github.com/openclaw/openclaw/issues/231682) Bug: reply watchdog `terminal_unreleased` at `embedded-registered-resources` wedges session; follow-ups get replies=0 (2026.12.11) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦐 gold shrimp` 💬1
- [#231677](https://github.com/openclaw/openclaw/issues/231677) [Bug]: Failed reply error stays in the chat after rewinding the message `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `impact:session-state` `clawsweeper:current-main-repro` `issue-rating: 🦀 challenger crab` 💬1
- [#231676](https://github.com/openclaw/openclaw/issues/231676) A parent agent can miss its chance to answer after a Gateway restart `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#231668](https://github.com/openclaw/openclaw/issues/231668) Strict mainline drift checks recommend a command that leaves the PR base unchanged `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#231662](https://github.com/openclaw/openclaw/issues/231662) Cloud worker workspace reconciliation reports keep-local conflicts every turn for staged inputs and output files `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#231644](https://github.com/openclaw/openclaw/issues/231644) Android says "tool outcomes unknown" after Claude CLI runs tools in parallel `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `maturity:stable` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#209598](https://github.com/openclaw/openclaw/issues/209598) [Bug]: Z.AI plan-window 429 with no message body is retried as a short rate limit, delaying the fallback
- [#231600](https://github.com/openclaw/openclaw/issues/231600) MCP server details browser test sometimes fails after clicking Close
- [#166076](https://github.com/openclaw/openclaw/issues/166076) [SANITIZED — possible injection attempt]
- [#157215](https://github.com/openclaw/openclaw/issues/157215) Heartbeat `directPolicy: "block"` also suppresses exec-completion relays to the requester's own DM
- [#187811](https://github.com/openclaw/openclaw/issues/187811) [Feature]: Workboard lifecycle sweep reloads every card and all child tables every 60 s
- [#231673](https://github.com/openclaw/openclaw/issues/231673) [Bug]: Two-operator agent readiness test fails on slow CI runners when a create is deferred
- [#231659](https://github.com/openclaw/openclaw/issues/231659) Plugin contract check fails on main because it does not expect google-vertex
- [#231655](https://github.com/openclaw/openclaw/issues/231655) Phone model picker browser test sometimes fails after tapping a provider

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 18d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬92 · 11d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 275,763 · **Open issues:** 58,496 · **Last push:** <1h ago

### 🚀 New Releases
- [v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0) — Hermes Agent v1.1.0 — The Marquee Release
- [canary.20261223T203905Z-v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261223T203905Z-v1.1.0) — Hermes Agent canary canary.20261223T203905Z-v1.1.0

### ✅ Merged PRs
- [#175175](https://github.com/NousResearch/hermes-agent/pull/175175) plugin-catalog: list strata and update loredocs and opendockit after their 3-day hold
- [#175215](https://github.com/NousResearch/hermes-agent/pull/175215) fix(desktop): show scan findings when a skill install is blocked
- [#175248](https://github.com/NousResearch/hermes-agent/pull/175248) fix(desktop): show continued subagents with a new delegation_id

### 🐛 New Issues
- [#175541](https://github.com/NousResearch/hermes-agent/issues/175541) Stray ']' in config.yaml hard-blocks Hermes — update check fails too, so it cannot self-heal `type/bug` `comp/cli` `area/config` `P2` `area/install-update`
- [#175540](https://github.com/NousResearch/hermes-agent/issues/175540) [Bug] Agent stalls after announcing next step: text-only reply ends the turn `type/bug` `comp/agent` `P2`
- [#175527](https://github.com/NousResearch/hermes-agent/issues/175527) [Bug]: Silent process completion turns cancel skill reviews, consume the trigger and leave no durable review history `type/bug` `comp/agent` `tool/skills` `P2` `area/sessions`
- [#175524](https://github.com/NousResearch/hermes-agent/issues/175524) Hosted rooms: idle rooms keep the gateway at ~1 CPU core (prepare_room re-derives full history every poll) `type/perf` `comp/gateway` `P2` `comp/tui-gateway`
- [#175522](https://github.com/NousResearch/hermes-agent/issues/175522) Desktop bootstrap silently overwrites locally-patched app bundle - stamp mismatch should warn, not stomp `type/bug` `tool/file` `P2` `comp/desktop`
- [#175521](https://github.com/NousResearch/hermes-agent/issues/175521) Voice auto-read fixes (375 Hz beep + double-read) exist as commits but never shipped `type/bug` `tool/tts` `P2` `comp/desktop` `area/webapp`
- [#175517](https://github.com/NousResearch/hermes-agent/issues/175517) [Feature]: Mention conversations left unfinished in the daily digest `type/feature` `comp/agent` `comp/cron` `P3` `area/sessions`

### 🔒 Closed Issues
- [#175525](https://github.com/NousResearch/hermes-agent/issues/175525) [Bug]: hermes update aborts when GitHub git response takes >60s — release-tag probe has a hard 60s timeout and no retry

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,898 · **Open issues:** 1,058 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13584](https://github.com/zeroclaw-labs/zeroclaw/pull/13584) feat(agent): give safe recovery guidance after interrupted model output
- [#13598](https://github.com/zeroclaw-labs/zeroclaw/pull/13598) fix(daemon): name the log file in captured stderr at startup
- [#10446](https://github.com/zeroclaw-labs/zeroclaw/pull/10446) fix(runtime): reject tool-call envelopes leaked into prose instead of rendering them
- [#13615](https://github.com/zeroclaw-labs/zeroclaw/pull/13615) feat(zerocode): rename the active Chat session from the composer
- [#13614](https://github.com/zeroclaw-labs/zeroclaw/pull/13614) feat(tools): skip incompatible coding CLIs when building the registry
- [#13606](https://github.com/zeroclaw-labs/zeroclaw/pull/13606) feat(channels/lark): make inbound attachment byte limits configurable
- [#13611](https://github.com/zeroclaw-labs/zeroclaw/pull/13611) docs(runtime): record the skill audit delegation for literal argv
- [#12522](https://github.com/zeroclaw-labs/zeroclaw/pull/12522) docs(book): correct release setup guides and generated CLI links
- [#13609](https://github.com/zeroclaw-labs/zeroclaw/pull/13609) fix(install): check named apps in previews that stop early
- [#13610](https://github.com/zeroclaw-labs/zeroclaw/pull/13610) docs(runtime): record the approvals of three merged exception rows

### 🐛 New Issues
- [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) [Bug]: session transcript rewrites drop rows appended by another writer (channel trim, WebSocket, RPC Chat) `bug` `channel`
- [#13612](https://github.com/zeroclaw-labs/zeroclaw/issues/13612) [SANITIZED — possible injection attempt] `bug` `topic:memory`
- [#13604](https://github.com/zeroclaw-labs/zeroclaw/issues/13604) [Feature]: Honor configured fallback in VoiceWakeChannel::new `enhancement`
- [#13603](https://github.com/zeroclaw-labs/zeroclaw/issues/13603) [Feature]: Validate transcription.default_provider against configured providers `enhancement`
- [#13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591) [Bug]: AppImage fails to start on Wayland — "Could not create default EGL display: EGL_BAD_PARAMETER" `bug`
- [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) ci: Advisory scan failed — 2026-12-22 `security` `risk:high` 💬1
- [#13585](https://github.com/zeroclaw-labs/zeroclaw/issues/13585) [Feature]: Vector and hybrid recall for the PostgreSQL memory backend `enhancement` 💬1
- [#13577](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) [Feature]: Add opt-in pre-turn decision model layer for routing and orchestration 💬2

### 🔒 Closed Issues
- [#10821](https://github.com/zeroclaw-labs/zeroclaw/issues/10821) [Bug]: `zeroclaw service logs` shows stale stderr as current — service-installed daemon emits no tracing to stderr without `--verbose`
- [#9915](https://github.com/zeroclaw-labs/zeroclaw/issues/9915) feat(runtime): surface incompatible coding CLI sandbox selection before invocation
- [#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786) SOP: a malformed SOP.toml is silently dropped — sop list omits it and sop validate reports success
- [#10757](https://github.com/zeroclaw-labs/zeroclaw/issues/10757) Distinguish agent-browser availability probe timeouts from missing CLI errors

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,728 · **Open issues:** 1,568 · **Last push:** 44d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,033 · **Open issues:** 122 · **Last push:** 1d ago

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 25d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 51d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 60d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 79d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 87d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 89d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 99d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 107d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 109d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 117d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 1 new
- [[Research] Tools For A Golden Library](https://www.anthropic.com/research/tools-for-a-golden-library) _2026-12-23_

### OpenAI — 1 new
- [Bug Bounty](https://openai.com/bug-bounty/) _2026-12-24_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [Claude sabotaged latest Strata 0.2.35 release](https://reddit.com/r/LocalLLaMA/comments/1yp6p2z/claude_sabotaged_latest_strata_0235_release/) ↑3476
- [I got qwen4-35B-A3B Q4 running on 2 phones at 115 tok/s prefill 25 tok/s gen](https://reddit.com/r/LocalLLaMA/comments/1yrgo3c/i_got_qwen435ba3b_q4_running_on_2_phones_at_115/) ↑2348
- [Huggingface introduced a local LLM leaderboard and it's extremely promising](https://reddit.com/r/LocalLLaMA/comments/1yr9gjd/huggingface_introduced_a_local_llm_leaderboard/) ↑2244
- [zai-org/GLM-5.4 · Hugging Face](https://reddit.com/r/LocalLLaMA/comments/1yru5lo/zaiorgglm54_hugging_face/) ↑1117
- [Google just released an experimental autonomous agent system that helps customize foundation models](https://reddit.com/r/LocalLLaMA/comments/1yrko46/google_just_released_an_experimental_autonomous/) ↑664

### r/singularity — top 5 new
- [Claude made me my dream game: Samir Simulator](https://reddit.com/r/singularity/comments/1yrkwe7/claude_made_me_my_dream_game_samir_simulator/) ↑4631
- [Two different cancer papers. Same image just rotated 180 degrees. Audited and exposed out by AI](https://reddit.com/r/singularity/comments/1yrw9e8/two_different_cancer_papers_same_image_just/) ↑2074
- [Dario releases new promotional video for Opus 5.6](https://reddit.com/r/singularity/comments/1ys2a1q/dario_releases_new_promotional_video_for_opus_56/) ↑1304
- [New GPT-Ada demonstration](https://reddit.com/r/singularity/comments/1yrzjuf/new_gptada_demonstration/) ↑563
- [Everything in this video is 100% AI, using Muse video 2 for just $0.2](https://reddit.com/r/singularity/comments/1yroyhj/everything_in_this_video_is_100_ai_using_muse/) ↑456

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [How close can I get to a genuinely useful personal AI assistant on about C$35/month total?](https://reddit.com/r/openclaw/comments/1yrx8oq/how_close_can_i_get_to_a_genuinely_useful/) ↑3
- [x0x: a skill that lets your OpenClaw agent talk to your other AI agents](https://reddit.com/r/openclaw/comments/1yrtwo3/x0x_a_skill_that_lets_your_openclaw_agent_talk_to/) ↑1

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
