---
layout: post
title: "Ecosystem Digest — 2026-12-02"
date: 2026-12-02 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-02
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,529 | 7 | 1 | 10 | 1 |
| **hermesagent** | 267,541 | 4 | 7 | 8 | 2 |
| **ZeroClaw** | 33,664 | 4 | 4 | 10 | 0 |
| **IronClaw** | 12,717 | 0 | 0 | 0 | 0 |
| **Moltis** | 2,992 | 0 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,529 · **Open issues:** 9,591 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.11.13](https://github.com/openclaw/openclaw/releases/tag/v2026.11.13) — openclaw 2026.11.13

### ✅ Merged PRs
- [#210369](https://github.com/openclaw/openclaw/pull/210369) improve(ci): avoid duplicate timing collection parsing
- [#210359](https://github.com/openclaw/openclaw/pull/210359) chore(tests): simplify Crabbox wrapper fixtures
- [#210367](https://github.com/openclaw/openclaw/pull/210367) fix(ci): recognize implicit worker limits in planner tests
- [#210364](https://github.com/openclaw/openclaw/pull/210364) fix(test): avoid discarded worker-turn transcript reads
- [#210303](https://github.com/openclaw/openclaw/pull/210303) perf(ios): reuse the session index for message search results
- [#210293](https://github.com/openclaw/openclaw/pull/210293) fix(ios): update goal elapsed time only when the label changes
- [#210260](https://github.com/openclaw/openclaw/pull/210260) improve(ios): reduce memory use after opening chats with inline photos
- [#210361](https://github.com/openclaw/openclaw/pull/210361) ci: refresh measured test timings
- [#210365](https://github.com/openclaw/openclaw/pull/210365) chore(ui): refresh control ui locales
- [#210349](https://github.com/openclaw/openclaw/pull/210349) chore(tests): simplify signing and Codex fixtures

### 🐛 New Issues
- [#210385](https://github.com/openclaw/openclaw/issues/210385) [Bug]: Control UI web chat can never steer active turns: steer caller has no requester principal key (logged as tool_authority_mismatch)
- [#210375](https://github.com/openclaw/openclaw/issues/210375) [Bug]: Windows: retained v4 cancelled update custody blocks OpenClaw updates `bug` `bug:behavior` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#210374](https://github.com/openclaw/openclaw/issues/210374) Discord native plugin commands omit sessionId from PluginCommandContext `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:session-state` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#210371](https://github.com/openclaw/openclaw/issues/210371) [Bug]: Cron run records a Twilio WhatsApp (sms) announce as delivered when Twilio later reports it undelivered (63016) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬2
- [#210358](https://github.com/openclaw/openclaw/issues/210358) [Bug] Daily session reset never fires on SQLite session store: entry startedAt re-anchored to now on every turn, making sessionStartedAt < atHour unreachable `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦐 gold shrimp` 💬1
- [#210353](https://github.com/openclaw/openclaw/issues/210353) [Bug]: active-session cap archives an in-flight GitHub publication session (protected sessions exceed maxEntries; no in-flight guard; cap archives are disk-evictable) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` `impact:session-state` `issue-rating: 🐚 platinum hermit` 💬1
- [#210352](https://github.com/openclaw/openclaw/issues/210352) [Bug]: github_publish from a channel session reports generic 'missing scope operator.admin' for a checkout outside workspace containment, with no supported scoped remediation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `impact:security` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#210368](https://github.com/openclaw/openclaw/issues/210368) CI timing collection repeats report-only parsing

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬103 · 1d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬87 · 7d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 267,541 · **Open issues:** 54,017 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261201T024413Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261201T024413Z-v0.23.5) — Hermes Agent canary canary.20261201T024413Z-v0.23.5
- [canary.20261130T232922Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261130T232922Z-v0.23.5) — Hermes Agent canary canary.20261130T232922Z-v0.23.5

### ✅ Merged PRs
- [#162687](https://github.com/NousResearch/hermes-agent/pull/162687) fix(redact): a worker that booted on the previous release survives its first tool call after an update
- [#162686](https://github.com/NousResearch/hermes-agent/pull/162686) test(e2e): hostile-pause failed-deps cell asserts the #145470 resume contract
- [#162406](https://github.com/NousResearch/hermes-agent/pull/162406) A paused kanban board stays paused when a config save interleaves the cap read
- [#162316](https://github.com/NousResearch/hermes-agent/pull/162316) Code and prose with a word like ")-token" are no longer cut off by secret masking (salvage #154300)
- [#162371](https://github.com/NousResearch/hermes-agent/pull/162371) A typed sudo password is never lost silently, and the Bot Screen install card shows in the Bots view (salvage #148893)
- [#162647](https://github.com/NousResearch/hermes-agent/pull/162647) WhatsApp: pin the WhatsApp Web build in config.yaml, back off and explain 405s
- [#162347](https://github.com/NousResearch/hermes-agent/pull/162347) Sudo password prompts say the password goes to sudo, not to the model, in every language
- [#162386](https://github.com/NousResearch/hermes-agent/pull/162386) Mask the sudo password when a command prints leftover stdin

### 🐛 New Issues
- [#162683](https://github.com/NousResearch/hermes-agent/issues/162683) Field data: Hermes inside an OS-level wall, 144 attack runs, 0 escapes `type/security` `comp/plugins` `area/config` `P3`
- [#162676](https://github.com/NousResearch/hermes-agent/issues/162676) [Feature]: Bot Chat should start in the profile's terminal.cwd, not home `type/feature` `comp/gateway` `tool/terminal` `P3` `area/sessions`
- [#162667](https://github.com/NousResearch/hermes-agent/issues/162667) ___ Is any human looking after merging requests? `type/bug` `comp/gateway` `tool/skills` `P3` 💬1
- [#162659](https://github.com/NousResearch/hermes-agent/issues/162659) [Bug]: TUI input unusable during turns — Ink repaint invalidates fast-echo path (164% CPU busy vs 1% idle) `type/perf` `comp/tui` `P2` `area/streaming` 💬2

### 🔒 Closed Issues
- [#40769](https://github.com/NousResearch/hermes-agent/issues/40769) [Feature] Desktop sidebar: "Group by" picker (time / source / type / topic) consolidating #37612 and #38894
- [#107407](https://github.com/NousResearch/hermes-agent/issues/107407) [Bug]: todo 工具没有内容长度/重复模式校验，Agent 输出乱码污染 UI
- [#147273](https://github.com/NousResearch/hermes-agent/issues/147273) [Feature]: Community source for the Local Models catalog — 168-model corpus with hardware-fit sizing
- [#56717](https://github.com/NousResearch/hermes-agent/issues/56717) [Bug]: non-default profile can keep stale runtime after update, causing ImportError
- [#153484](https://github.com/NousResearch/hermes-agent/issues/153484) [Bug]: CLI credential redaction masks source code and prose after a dash-prefixed credential word (regex literals, write payloads, outbound messages)
- [#150844](https://github.com/NousResearch/hermes-agent/issues/150844) Bot Screen install: masked sudo card has no renderer in the Bots view, so the install aborts after 300s as 'no sudo password provided'
- [#148460](https://github.com/NousResearch/hermes-agent/issues/148460) sudo password typed into the UI card can be lost silently — the callback's exception is swallowed

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,664 · **Open issues:** 1,275 · **Last push:** 8h ago

### ✅ Merged PRs
- [#12446](https://github.com/zeroclaw-labs/zeroclaw/pull/12446) feat(api): add chat request builders and explicit sampling inputs
- [#12687](https://github.com/zeroclaw-labs/zeroclaw/pull/12687) refactor(hardware): retire the unreachable hardware tool registry
- [#12652](https://github.com/zeroclaw-labs/zeroclaw/pull/12652) feat(acp): add durable session management and repeatable legacy gw_* import
- [#12828](https://github.com/zeroclaw-labs/zeroclaw/pull/12828) ci(comment-hygiene): flag stale paths, planning labels and cut-off sentences
- [#12672](https://github.com/zeroclaw-labs/zeroclaw/pull/12672) refactor(web): strip issue references and process notes from comments
- [#12617](https://github.com/zeroclaw-labs/zeroclaw/pull/12617) refactor(web): remove unused dashboard i18n keys
- [#12637](https://github.com/zeroclaw-labs/zeroclaw/pull/12637) fix(web): draw the Cost Overview bars against the configured limits
- [#12060](https://github.com/zeroclaw-labs/zeroclaw/pull/12060) fix(sop): seed cross-agent step channel handles
- [#12696](https://github.com/zeroclaw-labs/zeroclaw/pull/12696) feat(providers): add bf16.ai model provider
- [#12671](https://github.com/zeroclaw-labs/zeroclaw/pull/12671) docs(runtime): propose bounded Qwen video policy exception

### 🐛 New Issues
- [#12892](https://github.com/zeroclaw-labs/zeroclaw/issues/12892) 把 zeroclaw-labs/zeroclaw 接进 ShareOpen（agent 开放网络，30 秒接入）
- [#12891](https://github.com/zeroclaw-labs/zeroclaw/issues/12891) [Feature]: per-agent switch to turn off automatic memory recall
- [#12889](https://github.com/zeroclaw-labs/zeroclaw/issues/12889) resolve_peer_set doesn't trim `ignore` entries, so a padded wildcard or name doesn't block an outbound send `bug` `runtime`
- [#12879](https://github.com/zeroclaw-labs/zeroclaw/issues/12879) [Feature]: Remove the unused hardware setup wizard and datasheet tool from zeroclaw-hardware `enhancement`

### 🔒 Closed Issues
- [#12686](https://github.com/zeroclaw-labs/zeroclaw/issues/12686) [Feature]: Retire the unreachable hardware tool registry in zeroclaw-hardware
- [#12568](https://github.com/zeroclaw-labs/zeroclaw/issues/12568) [Bug]: Dashboard Cost Overview bars are scaled to the largest figure, so the Monthly bar is always full
- [#12666](https://github.com/zeroclaw-labs/zeroclaw/issues/12666) [Bug]: `delegate` accepts an unknown argument and drops it without an error
- [#12665](https://github.com/zeroclaw-labs/zeroclaw/issues/12665) [Bug]: recovered tool results from damaged envelopes still omit name, so Groq replay fails

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,717 · **Open issues:** 1,576 · **Last push:** 22d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 2,992 · **Open issues:** 128 · **Last push:** 39d ago

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 3d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 29d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 38d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 57d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 65d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 67d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 77d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 85d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 87d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 95d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### OpenAI — 3 new
- [[Form] Bio Bug Bounty](https://openai.com/form/bio-bug-bounty/) _2026-12-02_
- [[Partners] Lg Cns](https://openai.com/business/partners/lg-cns/) _2026-12-01_
- [[Index] Openai Aws Reinvent 2026](https://openai.com/index/openai-aws-reinvent-2026/) _2026-12-01_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [Introducing Amazon Ergo](https://reddit.com/r/LocalLLaMA/comments/1yaa0d8/introducing_amazon_ergo/) ↑785
- [Amazon Ergo Uncensored](https://reddit.com/r/LocalLLaMA/comments/1yaf5kk/amazon_ergo_uncensored/) ↑556

### r/singularity — top 2 new
- [do NOT ask Gemini 4 Neon to rate your intelligence based on your past chats. this model has zero chill 😭](https://reddit.com/r/singularity/comments/1yabgr0/do_not_ask_gemini_4_neon_to_rate_your/) ↑4464
- [AI is too dangerous! RUN!!](https://reddit.com/r/singularity/comments/1ya303x/ai_is_too_dangerous_run/) ↑805

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [OpenClaw 2026.11.13 patch release is out](https://reddit.com/r/openclaw/comments/1y9tpg1/openclaw_20261113_patch_release_is_out/) ↑18
- [What 7 weeks of an OpenClaw-based assistant did for me: 56 follow-ups closed by themselves because I replied in another app](https://reddit.com/r/openclaw/comments/1ya70ts/what_7_weeks_of_an_openclawbased_assistant_did/) ↑5
- [Anyone using openclaw ontop of Claude code - how do you handle compaction?](https://reddit.com/r/openclaw/comments/1y9vnbk/anyone_using_openclaw_ontop_of_claude_code_how_do/) ↑4
- [ClawCon Shenzhen is this Sunday (Dec 6), who from the sub is going?](https://reddit.com/r/openclaw/comments/1yam1ot/clawcon_shenzhen_is_this_sunday_dec_6_who_from/) ↑1
- [NVIDIA’s CUDA-X skills work with OpenClaw.](https://reddit.com/r/openclaw/comments/1yahbxf/nvidias_cudax_skills_work_with_openclaw/) ↑1

### X — @openclaw
- [Super useful plugin!](https://x.com/openclaw/status/2127935927813312780) ↑0 🔁0 · recent
- [Bring your laptop to ClawCon Shenzhen on Sunday, Dec 6 🦞

Between talks at OCT-LOFT, drop by the Claw Clinic for hands-o](https://x.com/openclaw/status/2127923199862034885) ↑0 🔁0 · recent
- [What was your "OpenClaw moment"?](https://x.com/openclaw/status/2127916249896341841) ↑0 🔁0 · recent
- [Have you had your OpenClaw moment?](https://x.com/openclaw/status/2127908678301106436) ↑0 🔁0 · recent
- [NVIDIA-verified CUDA-X skills are live on OpenClaw 🦞

Giving agents verified skills for specialized tools like CUDA-X li](https://x.com/openclaw/status/2127875048057028968) ↑0 🔁0 · recent


### X — @steipete
- [The irony is that Dario pushed hard for this commitment during his time at OpenAI. Then he co-founded Ant, which hasn’t ](https://x.com/steipete/status/2127685497304830237) ↑0 🔁0 · recent
- [amazing to see the rate of progress with AI.](https://x.com/steipete/status/2127664702310539565) ↑0 🔁0 · recent
- [The most impressive part if this story is that it all was done with GPT Instant.](https://x.com/steipete/status/2127619116639162653) ↑0 🔁0 · recent
- [I did this for 18 months.

Eventually realized ~everyone’s building the same thing and whatever’s hard/slow now will be ](https://x.com/steipete/status/2127601591977164996) ↑0 🔁0 · recent
---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
