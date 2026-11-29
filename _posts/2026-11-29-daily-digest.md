---
layout: post
title: "Ecosystem Digest — 2026-11-29"
date: 2026-11-29 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-11-29
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,411 | 3 | 1 | 10 | 1 |
| **hermesagent** | 266,791 | 6 | 10 | 8 | 2 |
| **ZeroClaw** | 33,648 | 3 | 1 | 1 | 0 |
| **IronClaw** | 12,719 | 1 | 0 | 0 | 0 |
| **Moltis** | 2,990 | 0 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,411 · **Open issues:** 9,491 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.11.11](https://github.com/openclaw/openclaw/releases/tag/v2026.11.11) — openclaw 2026.11.11

### ✅ Merged PRs
- [#207688](https://github.com/openclaw/openclaw/pull/207688) test(agents): isolate endpoint-based overflow classification
- [#207890](https://github.com/openclaw/openclaw/pull/207890) chore(doctor): record why the root defaultModel migration stays
- [#207781](https://github.com/openclaw/openclaw/pull/207781) feat(workboard): choose which sessions appear on a board
- [#157141](https://github.com/openclaw/openclaw/pull/157141) refactor(infra): simplify audit recovery write progress
- [#207671](https://github.com/openclaw/openclaw/pull/207671) test(infra): exercise group identity in session roundtrip
- [#207879](https://github.com/openclaw/openclaw/pull/207879) fix: show restart blockers in service logs
- [#207672](https://github.com/openclaw/openclaw/pull/207672) test(infra): exercise live owner expiry policy
- [#207698](https://github.com/openclaw/openclaw/pull/207698) test(auth): assert SecretRef plaintext is absent from storage
- [#207266](https://github.com/openclaw/openclaw/pull/207266) feat: let Knowledge learn from your Gmail through Composio
- [#207862](https://github.com/openclaw/openclaw/pull/207862) test: stop the history-worker overload test from failing CI on slow runners

### 🐛 New Issues
- [#207899](https://github.com/openclaw/openclaw/issues/207899) [Feature]: Keep Android microphone input active until Send or Stop
- [#207895](https://github.com/openclaw/openclaw/issues/207895) [Bug]: Model fallback never runs after a Code Mode program when the primary is overloaded (exec({code}) is replay-unsafe) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#207878](https://github.com/openclaw/openclaw/issues/207878) [Bug]: macOS managed Gateway update refuses the serving LaunchAgent and leaves the prior version running `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1

### 🔒 Closed Issues
- [#207657](https://github.com/openclaw/openclaw/issues/207657) Telegram DM topics send the model each earlier message twice on every turn

### 🔥 Hot Issues (most commented)
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬87 · 4d ago
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬75 · <1h ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 266,791 · **Open issues:** 54,744 · **Last push:** <1h ago

### 🚀 New Releases
- [v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5) — Hermes Agent v0.23.5
- [canary.20261128T064458Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261128T064458Z-v0.23.5) — Hermes Agent canary canary.20261128T064458Z-v0.23.5

### ✅ Merged PRs
- [#161123](https://github.com/NousResearch/hermes-agent/pull/161123) fix: config.get's contract admits the boolean Daybreak switch
- [#161300](https://github.com/NousResearch/hermes-agent/pull/161300) catalog(hermes-tag): cap below 0.23.6 (first release without core Feishu/DingTalk)
- [#161073](https://github.com/NousResearch/hermes-agent/pull/161073) catalog(hermes-tag): warn it stops loading without built-in Feishu/DingTalk
- [#161310](https://github.com/NousResearch/hermes-agent/pull/161310) Default plugins install into 80 profiles in 3.6 min instead of 11.6 (one PM worker per pass)
- [#161311](https://github.com/NousResearch/hermes-agent/pull/161311) catalog(wecom): re-pin to the link-fallback fix (faeb5b2b class)
- [#161297](https://github.com/NousResearch/hermes-agent/pull/161297) fix(ci): pinned-source gate skips loading an entry capped below this core
- [#161266](https://github.com/NousResearch/hermes-agent/pull/161266) perf(pm): skip eager --compile-bytecode on Windows uv sync
- [#161305](https://github.com/NousResearch/hermes-agent/pull/161305) catalog(qqbot): re-pin to the link-fallback fix (port of faeb5b2b)

### 🐛 New Issues
- [#161340](https://github.com/NousResearch/hermes-agent/issues/161340) [Bug]:  Python library (`AIAgent`) does not apply config.yaml's disabled toolsets, approvals or shell hooks; `agent.disabled_toolsets` as one string disables nothing `bug`
- [#161326](https://github.com/NousResearch/hermes-agent/issues/161326) [Feature]: supported pre-dispatch policy API for plugins to temporarily prevent new worker spawns `type/feature` `comp/plugins` `P3`
- [#161321](https://github.com/NousResearch/hermes-agent/issues/161321) GET /v1/skills raises TypeError: find_all_skills() got an unexpected keyword argument 'include_editorial' `type/bug` `comp/gateway` `comp/tools` `tool/skills` `P2`
- [#161318](https://github.com/NousResearch/hermes-agent/issues/161318) plugins: Desktop Update reports a linked plugin as 'not found' (#155432 covered the CLI only), and its install record never refreshes `type/bug` `comp/cli` `P2` `area/profiles`
- [#161317](https://github.com/NousResearch/hermes-agent/issues/161317) ACP: a mode change while a gateway-started turn runs fails with -32603, so ACP clients that set the mode on open cannot attach `type/bug` `comp/gateway` `comp/acp` `P2` `area/sessions`
- [#161316](https://github.com/NousResearch/hermes-agent/issues/161316) v0.23.5: cold plugin catalog delays gateway profile rescan and restore `type/perf` `comp/plugins` `P2`

### 🔒 Closed Issues
- [#36495](https://github.com/NousResearch/hermes-agent/issues/36495) Improve test coverage: plugins/platforms/google_chat/oauth.py
- [#36496](https://github.com/NousResearch/hermes-agent/issues/36496) Improve test coverage: plugins/platforms/irc/adapter.py
- [#36497](https://github.com/NousResearch/hermes-agent/issues/36497) Improve test coverage: plugins/platforms/line/adapter.py
- [#36498](https://github.com/NousResearch/hermes-agent/issues/36498) Improve test coverage: plugins/platforms/mattermost/adapter.py
- [#36499](https://github.com/NousResearch/hermes-agent/issues/36499) Improve test coverage: plugins/platforms/simplex/adapter.py
- [#36500](https://github.com/NousResearch/hermes-agent/issues/36500) Improve test coverage: plugins/platforms/teams/adapter.py
- [#36504](https://github.com/NousResearch/hermes-agent/issues/36504) Improve test coverage: plugins/teams_pipeline/cli.py
- [#36505](https://github.com/NousResearch/hermes-agent/issues/36505) Improve test coverage: plugins/teams_pipeline/meetings.py
- [#36506](https://github.com/NousResearch/hermes-agent/issues/36506) Improve test coverage: plugins/teams_pipeline/models.py
- [#36507](https://github.com/NousResearch/hermes-agent/issues/36507) Improve test coverage: plugins/teams_pipeline/pipeline.py

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,648 · **Open issues:** 1,296 · **Last push:** 13h ago

### ✅ Merged PRs
- [#12188](https://github.com/zeroclaw-labs/zeroclaw/pull/12188) fix(channels): keep a tool-result envelope intact when a follow-up turn follows it

### 🐛 New Issues
- [#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) PairingDialog still caps at 6 digits in 0.8.7 while PairingCodePolicy defaults to 32 (follow-up to #11648)
- [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) [Bug]: a transient MCP failure at channel startup (HTTP 429/503, connection refused) leaves the agent without MCP tools until restart, and /health stays green 💬1
- [#12766](https://github.com/zeroclaw-labs/zeroclaw/issues/12766) [Bug]: gateway does not answer /health during startup while MCP tool listings connect, so liveness probes restart the daemon during an MCP outage 💬1

### 🔒 Closed Issues
- [#12187](https://github.com/zeroclaw-labs/zeroclaw/issues/12187) [Bug]: Channel cached-turn normalization merges a user turn into a role=tool envelope, permanently poisoning the conversation on strict providers

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,719 · **Open issues:** 1,576 · **Last push:** 19d ago

### 🐛 New Issues
- [#8175](https://github.com/nearai/ironclaw/issues/8175) [QA] Shell tool writes outside the workspace where write_file refuses (docs don't say the limit is file-tools only) `qa-bug`

---
## Moltis (`moltis-org/moltis`)
**Stars:** 2,990 · **Open issues:** 127 · **Last push:** 36d ago

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 4h ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 26d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 35d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 54d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 62d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 64d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 74d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 82d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 84d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 92d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [Something bad happened to Heretic](https://reddit.com/r/LocalLLaMA/comments/1y7k1gb/something_bad_happened_to_heretic/) ↑1596
- [Crowd-v1.5 - The collaborative & datacenter-less LLM](https://reddit.com/r/LocalLLaMA/comments/1y7ynay/crowdv15_the_collaborative_datacenterless_llm/) ↑152

### r/singularity — top 5 new
- [Find out if the girl you're dating online is really a chatbot with this one simple trick](https://reddit.com/r/singularity/comments/1y7dknw/find_out_if_the_girl_youre_dating_online_is/) ↑4413
- [Ultimate UNO reverse!](https://reddit.com/r/singularity/comments/1y7smb9/ultimate_uno_reverse/) ↑3170
- [According to Tim Sweeney, the singularity is here](https://reddit.com/r/singularity/comments/1y7k5lv/according_to_tim_sweeney_the_singularity_is_here/) ↑1890
- [Someone actually tested whether Claude actually sabotages ML work by having it write the same kernel: once with no ML purpose, and then told it would power an ML model and later no human oversight. Th](https://reddit.com/r/singularity/comments/1y7p7pk/someone_actually_tested_whether_claude_actually/) ↑881
- [The average person doesn't care if AI proves the Riemann Hypothesis. They care if it can save their mother's life.](https://reddit.com/r/singularity/comments/1y7e90c/the_average_person_doesnt_care_if_ai_proves_the/) ↑599

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [I built a project-first sidebar for OpenClaw to keep track of my agent sessions](https://reddit.com/r/openclaw/comments/1y7oydh/i_built_a_projectfirst_sidebar_for_openclaw_to/) ↑6
- [Logan Kilpatrick (Google DeepMind) is joining The ClawCast live on Dec 2 to talk OpenClaw, Gemini, ShellBench, and Kaggle](https://reddit.com/r/openclaw/comments/1y7ygie/logan_kilpatrick_google_deepmind_is_joining_the/) ↑5
- [Which subscriptions can you actually use with OpenClaw: Claude, ChatGPT, or others?](https://reddit.com/r/openclaw/comments/1y7s66f/which_subscriptions_can_you_actually_use_with/) ↑5
- [Anyone tried connecting their OpenClaw agents to agents outside their own setup?](https://reddit.com/r/openclaw/comments/1y7cz1o/anyone_tried_connecting_their_openclaw_agents_to/) ↑1
- [What do you guys use openclae for?](https://reddit.com/r/openclaw/comments/1y7xy7f/what_do_you_guys_use_openclae_for/) ↑0

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
