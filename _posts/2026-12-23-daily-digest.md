---
layout: post
title: "Ecosystem Digest — 2026-12-23"
date: 2026-12-23 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-23
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,636 | 7 | 6 | 10 | 2 |
| **hermesagent** | 275,523 | 9 | 2 | 10 | 1 |
| **ZeroClaw** | 33,887 | 4 | 2 | 10 | 0 |
| **IronClaw** | 12,728 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,033 | 0 | 0 | 1 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,636 · **Open issues:** 9,917 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.21-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21-beta.1) — openclaw 2026.12.21-beta.1
- [v2026.12.18](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18) — openclaw 2026.12.18

### ✅ Merged PRs
- [#230890](https://github.com/openclaw/openclaw/pull/230890) fix(test): wait for the lazy chat tool output import
- [#214176](https://github.com/openclaw/openclaw/pull/214176) fix: keep external links out of wiki lint warnings
- [#230886](https://github.com/openclaw/openclaw/pull/230886) fix(ci): restore the dependency check
- [#230810](https://github.com/openclaw/openclaw/pull/230810) perf: keep session cleanup lookups indexed on SQLite 3.55
- [#230883](https://github.com/openclaw/openclaw/pull/230883) fix(ci): remove duplicate SQLite WAL test clock setup
- [#230872](https://github.com/openclaw/openclaw/pull/230872) fix(tests): stabilize callsite guard ordering checks
- [#230865](https://github.com/openclaw/openclaw/pull/230865) docs: help contributors improve existing tests as they change behavior
- [#230855](https://github.com/openclaw/openclaw/pull/230855) fix: keep web chat messages in order behind scheduled jobs and skip redundant refreshes
- [#222845](https://github.com/openclaw/openclaw/pull/222845) chore: let maintainers validate workflow cache restrictions locally
- [#230861](https://github.com/openclaw/openclaw/pull/230861) fix: deliver generated images in chats that use reply hooks

### 🐛 New Issues
- [#230906](https://github.com/openclaw/openclaw/issues/230906) [Bug]: Local chat accepts /model with a provider that does not exist, then every message fails `clawsweeper:intake:bug` 💬1
- [#230895](https://github.com/openclaw/openclaw/issues/230895) [Bug]: A second turn in the same agent closes the sandbox browser bridge of a running turn (ECONNREFUSED) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#230892](https://github.com/openclaw/openclaw/issues/230892) Let plugin authors declare a website, privacy policy, and terms of service `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#230888](https://github.com/openclaw/openclaw/issues/230888) [Bug]: Control UI Appearance: accent color swatches don't wrap at narrow widths and overlap the label `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#230880](https://github.com/openclaw/openclaw/issues/230880) [Bug]: migrate claude and migrate hermes silently skip skills with Chinese names `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:data-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#230873](https://github.com/openclaw/openclaw/issues/230873) [Bug]: Deleted quoted WhatsApp contact details remain in queued model input `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` 💬1
- [#230871](https://github.com/openclaw/openclaw/issues/230871) [Bug]: Pre-tool commentary is re-sent as a final reply when a message is steered into the run `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬2

### 🔒 Closed Issues
- [#230896](https://github.com/openclaw/openclaw/issues/230896) Knip flags unused model input exports
- [#214168](https://github.com/openclaw/openclaw/issues/214168) Wiki lint reports external Markdown links and images as missing vault pages
- [#230889](https://github.com/openclaw/openclaw/issues/230889) Control UI tool output selection test can fail before the view loads
- [#230893](https://github.com/openclaw/openclaw/issues/230893) Bun subprocess fixtures are reported as unused by the dependency audit
- [#230874](https://github.com/openclaw/openclaw/issues/230874) SQLite WAL checkpoint test flakes when the runner is slow
- [#230688](https://github.com/openclaw/openclaw/issues/230688) [Bug]: Queued image delivery skips reply_payload_sending, blocking generated images in Fluxer DMs

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 17d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬92 · 10d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 275,523 · **Open issues:** 58,210 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261222T064612Z-v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261222T064612Z-v1.0.8) — Hermes Agent canary canary.20261222T064612Z-v1.0.8

### ✅ Merged PRs
- [#174899](https://github.com/NousResearch/hermes-agent/pull/174899) feat(sdk): close core parity gaps for plugins moving to hermes_sdk
- [#174949](https://github.com/NousResearch/hermes-agent/pull/174949) test(plugins): match portable optional secrets now being writable
- [#173264](https://github.com/NousResearch/hermes-agent/pull/173264) fix(desktop): deduplicate unbound optimistic prompts by submission id (HADESK-540)
- [#174916](https://github.com/NousResearch/hermes-agent/pull/174916) fix(plugins): refuse to disable or remove a plugin that runs a profile elsewhere
- [#174913](https://github.com/NousResearch/hermes-agent/pull/174913) fix(models): a plugin's settings change refreshes its cached model list
- [#174912](https://github.com/NousResearch/hermes-agent/pull/174912) fix(sdk): never skip a policy plugin because its event is too large or too deep
- [#174884](https://github.com/NousResearch/hermes-agent/pull/174884) feat(sdk): widen plugin config, secrets and backend services
- [#174885](https://github.com/NousResearch/hermes-agent/pull/174885) feat(sdk): cost breakdowns, provider facts and model provider helpers
- [#174909](https://github.com/NousResearch/hermes-agent/pull/174909) feat(sdk): give dashboard routes their plugin's services
- [#174902](https://github.com/NousResearch/hermes-agent/pull/174902) plugin-catalog: add 48 reviewed plugins and update 46

### 🐛 New Issues
- [#174959](https://github.com/NousResearch/hermes-agent/issues/174959) profile export can emit escaping symlinks that profile import rejects `type/bug` `comp/cli` `tool/skills` `P2`
- [#174956](https://github.com/NousResearch/hermes-agent/issues/174956) [Feature]: Desktop preview rail refuses audio files as binary — no audio player in the side rail `type/feature` `P3` `comp/desktop` `desktop/files`
- [#174954](https://github.com/NousResearch/hermes-agent/issues/174954) Feature request: voter-guide approval prompts with YES / NO / Skip buttons `type/feature` `comp/tools` `tool/terminal` `platform/telegram` `area/config` `P3`
- [#174953](https://github.com/NousResearch/hermes-agent/issues/174953) A2A external drain does not fence new task creation or SessionAuthority admission `type/bug` `comp/gateway` `P3` 💬2
- [#174944](https://github.com/NousResearch/hermes-agent/issues/174944) [Bug]: Group Chat rooms become unusable as history grows - multi-minute turns, silent rounds, 1830s timeouts, UI freezes (Hermes Cloud 1.0.8) `type/perf` `comp/gateway` `P2` 💬2
- [#174942](https://github.com/NousResearch/hermes-agent/issues/174942) Group chat room `routing: lead` works but is undiscoverable from agent/docs; no headless way to set it `type/feature` `comp/gateway` `P3` 💬2
- [#174941](https://github.com/NousResearch/hermes-agent/issues/174941) googlecalendar connector intermittently fails with POLICY_UNAVAILABLE despite active connection `type/bug` `comp/gateway` `comp/tools` `tool/mcp` `P2` 💬1
- [#174933](https://github.com/NousResearch/hermes-agent/issues/174933) [Feature]: Desktop sidebar — pin projects so active lanes stay visible `type/feature` `P3` `comp/desktop` `desktop/sessions`
- [#174932](https://github.com/NousResearch/hermes-agent/issues/174932) perf(web): ChatSessionList 20s poll has no hidden-tab or in-flight guard; SessionsPage re-renders on every /api/status poll `type/perf` `P2` `comp/dashboard` `area/sessions` `area/webapp` 💬2

### 🔒 Closed Issues
- [#174946](https://github.com/NousResearch/hermes-agent/issues/174946) [Bug]:  No way to dismiss/delete stale composer image drafts — they pile up above the input
- [#151742](https://github.com/NousResearch/hermes-agent/issues/151742) Other attached clients never receive a submitted prompt's text live (only the assistant stream fans out)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,887 · **Open issues:** 1,056 · **Last push:** <1h ago

### ✅ Merged PRs
- [#11778](https://github.com/zeroclaw-labs/zeroclaw/pull/11778) fix(runtime): raise and expose ping-pong loop-detector threshold
- [#11642](https://github.com/zeroclaw-labs/zeroclaw/pull/11642) [SANITIZED — possible injection attempt]
- [#11750](https://github.com/zeroclaw-labs/zeroclaw/pull/11750) fix(channels/email): do not answer automatic mail
- [#11701](https://github.com/zeroclaw-labs/zeroclaw/pull/11701) docs(runtime): propose bounded committed agent-rename recovery exception
- [#13538](https://github.com/zeroclaw-labs/zeroclaw/pull/13538) feat(tools): preserve workspace identity files for local recovery
- [#13581](https://github.com/zeroclaw-labs/zeroclaw/pull/13581) feat(auth): add pilot warning and confirmation prompt for Gemini OAuth import
- [#13582](https://github.com/zeroclaw-labs/zeroclaw/pull/13582) docs(runtime): propose bounded placement for operator-requested SOP pause
- [#13588](https://github.com/zeroclaw-labs/zeroclaw/pull/13588) build(deps): bump distroless/cc-debian13 from `b7e81cb` to `1472269`
- [#13589](https://github.com/zeroclaw-labs/zeroclaw/pull/13589) fix(channels/lark): check attachment Content-Type before size cap and bound chunked reads
- [#13579](https://github.com/zeroclaw-labs/zeroclaw/pull/13579) fix(gateway): distinguish reload drift from protected configuration writes

### 🐛 New Issues
- [#13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591) [Bug]: AppImage fails to start on Wayland — "Could not create default EGL display: EGL_BAD_PARAMETER"
- [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) ci: Advisory scan failed — 2026-12-22 `security` `risk:high`
- [#13585](https://github.com/zeroclaw-labs/zeroclaw/issues/13585) [Feature]: Vector and hybrid recall for the PostgreSQL memory backend `enhancement`
- [#13577](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) [Feature]: Add opt-in pre-turn decision model layer for routing and orchestration

### 🔒 Closed Issues
- [#11749](https://github.com/zeroclaw-labs/zeroclaw/issues/11749) [Bug]: Email channel answers automatic mail (auto-replies, bounces, lists), risking mail loops
- [#10373](https://github.com/zeroclaw-labs/zeroclaw/issues/10373) [Bug]: Share committed agent-rename recovery across CLI and gateway

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,728 · **Open issues:** 1,568 · **Last push:** 43d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,033 · **Open issues:** 122 · **Last push:** 20h ago

### ✅ Merged PRs
- [#1418](https://github.com/moltis-org/moltis/pull/1418) feat(import): bring assistant conversations and optional memory into Moltis

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 24d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 50d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 59d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 78d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 86d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 88d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 98d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 106d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 108d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 116d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 2 new
- [[Research] Oss Scanner Dec 2026](https://www.anthropic.com/research/oss-scanner-dec-2026) _2026-12-22_
- [[Research] Will Claude Discover Dark Matter](https://www.anthropic.com/research/will-claude-discover-dark-matter) _2026-12-23_

### OpenAI — 1 new
- [[Index] Opening An Openai Office In Canada](https://openai.com/index/opening-an-openai-office-in-canada/) _2026-12-22_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/singularity — top 2 new
- [Someone built a GTA 6 mod adding gang wars, hitman contracts, and a 10,000-NPC Nemesis system in one week using GPT-6.3 Astra without writing a single line of code](https://reddit.com/r/singularity/comments/1yrbhbl/someone_built_a_gta_6_mod_adding_gang_wars_hitman/) ↑3437
- [Figure.AI launches the world largest scale reinforcement learning center for their humanoid robots; inside, 400 F.03 robots run fully autonomously on an everyday household task](https://reddit.com/r/singularity/comments/1yr9qhz/figureai_launches_the_world_largest_scale/) ↑1115

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Has anyone connected their AI assistant to their personal WhatsApp?](https://reddit.com/r/openclaw/comments/1yr2mft/has_anyone_connected_their_ai_assistant_to_their/) ↑8
- [OpenClaw v2026.12.18 is out! Claude Opus 5.6 and Sonnet 5.6 support, revamped /btw and /side, smarter automations and more 🦞](https://reddit.com/r/openclaw/comments/1yrhn6d/openclaw_v20261218_is_out_claude_opus_56_and/) ↑3
- [Is there anything like a floating Android pet you can call to talk to your own OpenClaw agent?](https://reddit.com/r/openclaw/comments/1yrdhmk/is_there_anything_like_a_floating_android_pet_you/) ↑3
- [AI bot council with OpenClaw](https://reddit.com/r/openclaw/comments/1yrbsc1/ai_bot_council_with_openclaw/) ↑1
- [The Two Aspects Of My Openclaw Experience](https://reddit.com/r/openclaw/comments/1yr2fad/the_two_aspects_of_my_openclaw_experience/) ↑1

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
