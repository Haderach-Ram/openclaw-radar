---
layout: post
title: "Ecosystem Digest — 2026-12-10"
date: 2026-12-10 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-10
*Generated 07:47 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,945 | 12 | 5 | 10 | 3 |
| **hermesagent** | 269,709 | 9 | 1 | 10 | 1 |
| **ZeroClaw** | 33,723 | 9 | 6 | 10 | 0 |
| **IronClaw** | 12,721 | 1 | 0 | 0 | 0 |
| **Moltis** | 3,000 | 0 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,945 · **Open issues:** 10,221 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.9-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9-beta.2) — openclaw 2026.12.9-beta.2
- [v2026.12.7](https://github.com/openclaw/openclaw/releases/tag/v2026.12.7) — openclaw 2026.12.7
- [v2026.12.6](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6) — openclaw 2026.12.6

### ✅ Merged PRs
- [#217305](https://github.com/openclaw/openclaw/pull/217305) docs(google): fix swapped Gemini 4 model descriptions in Ultra plan guide
- [#216915](https://github.com/openclaw/openclaw/pull/216915) fix: keep keyboard focus inside Desktop when switching sources
- [#216506](https://github.com/openclaw/openclaw/pull/216506) fix: continue Codex chats after requesting a project move
- [#216951](https://github.com/openclaw/openclaw/pull/216951) fix: keep keyboard focus when retrying a storage check
- [#217325](https://github.com/openclaw/openclaw/pull/217325) fix: align Code Mode recovery checks with plain-text results
- [#216758](https://github.com/openclaw/openclaw/pull/216758) fix(ui): keep startup and recovery headings aligned
- [#217316](https://github.com/openclaw/openclaw/pull/217316) fix(gateway): keep warm PR subscriptions responsive
- [#217282](https://github.com/openclaw/openclaw/pull/217282) refactor: simplify recovery of prepared compaction summaries
- [#216759](https://github.com/openclaw/openclaw/pull/216759) fix(nostr): keep focus and actions usable when editing a profile
- [#216779](https://github.com/openclaw/openclaw/pull/216779) fix: send a pending Usage filter query only once

### 🐛 New Issues
- [#217350](https://github.com/openclaw/openclaw/issues/217350) Host thaw: deferred channel restart can wait forever on stuck "active work"; preparation worker never rebuilt; channel gives up permanently after restart exhaustion
- [#217347](https://github.com/openclaw/openclaw/issues/217347) `secrets apply` leaves the old plaintext key in `openclaw.json.bak`, though the docs say it writes no plaintext backups, and `secrets audit` reports clean `clawsweeper:intake:bug` 💬1
- [#217346](https://github.com/openclaw/openclaw/issues/217346) Control UI release CSS exceeds the fixed budgets on main `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#217344](https://github.com/openclaw/openclaw/issues/217344) [Bug]: MultiSelect IME browser test fails intermittently on cold starts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#217339](https://github.com/openclaw/openclaw/issues/217339) xAI batch transcription returns HTTP 404 with the Grok OAuth preset configured `bug` `P2` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬1
- [#217338](https://github.com/openclaw/openclaw/issues/217338) [Bug]: 2026.12.6 and 2026.12.7 updates roll back (exit 78): PostgreSQL port verification rejects agent schemas missing memory_index_chunks_vec `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#217334](https://github.com/openclaw/openclaw/issues/217334) [Feature]: Add Malibu model provider plugin (@openclaw/malibu-provider) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` `impact:ux-friction` 💬1
- [#217328](https://github.com/openclaw/openclaw/issues/217328) [Feature]: `openclaw sessions search` — search stored session transcripts from the CLI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#217327](https://github.com/openclaw/openclaw/issues/217327) Exa web_search: expose `category` (people/company search) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#217326](https://github.com/openclaw/openclaw/issues/217326) [Bug]: Gateway fails to start when the temp directory path is long and `/tmp` is not writable: the socket fallback to `/tmp` is not checked `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬1
- [#217324](https://github.com/openclaw/openclaw/issues/217324) Update failure: requested (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#217322](https://github.com/openclaw/openclaw/issues/217322) show_widget: board-only update mode for already-pinned HTML widgets `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#209728](https://github.com/openclaw/openclaw/issues/209728) [Bug]: Saving a Gemini API key after a Google AI Ultra plan sign-in writes a key-first auth order, and plan models then bill the key with no notice
- [#210666](https://github.com/openclaw/openclaw/issues/210666) Google: gemini-4-neon and gemini-4-carbon rejected on the Gemini API key route in 2026.12.1, although the API key serves them
- [#210913](https://github.com/openclaw/openclaw/issues/210913) [Bug]: Google AI Ultra plan OAuth sign-in blocked by Google with Error 403: access_denied (app unverified / Testing mode)
- [#216777](https://github.com/openclaw/openclaw/issues/216777) [Bug]: Usage filter can send the same query twice on double Enter
- [#216754](https://github.com/openclaw/openclaw/issues/216754) macOS Bun reinstall reports success while the Gateway serves the previous release

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 4d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬89 · 6d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 269,709 · **Open issues:** 54,994 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261209T065445Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261209T065445Z-v1.0.0) — Hermes Agent canary canary.20261209T065445Z-v1.0.0

### ✅ Merged PRs
- [#166837](https://github.com/NousResearch/hermes-agent/pull/166837) feat(gateway): claim a pre-booted hosted instance with no restart
- [#166680](https://github.com/NousResearch/hermes-agent/pull/166680) feat(desktop): Sidebar view picker (Default, Compact, Extra compact) for the redesigned chat sidebar
- [#167199](https://github.com/NousResearch/hermes-agent/pull/167199) fix(gateway): refuse a named profile's credential files in remote media fetches
- [#167141](https://github.com/NousResearch/hermes-agent/pull/167141) fix(a2a): named peers can no longer read, cancel or join each other's tasks and conversations
- [#167143](https://github.com/NousResearch/hermes-agent/pull/167143) fix(terminal): never serve a cached env on another backend; keep the turn's session scope through turn-start rebuilds
- [#146926](https://github.com/NousResearch/hermes-agent/pull/146926) Tests no longer fail when a child they proved gone is reaped mid-check (psutil NoSuchProcess flake)
- [#134021](https://github.com/NousResearch/hermes-agent/pull/134021) test: picker pricing and electron vitest bounds survive a loaded CI runner (main flakes 37322056222, 37462244280)
- [#89306](https://github.com/NousResearch/hermes-agent/pull/89306) fix(tests): tui gateway server timing waits no longer flake on loaded CI runners
- [#166263](https://github.com/NousResearch/hermes-agent/pull/166263) test: fifteen test files stop failing in the shared pooled CI worker (leftover state from earlier files)
- [#162674](https://github.com/NousResearch/hermes-agent/pull/162674) Gateway new-profile test no longer fails on a busy machine

### 🐛 New Issues
- [#167209](https://github.com/NousResearch/hermes-agent/issues/167209) execute_code session kernels hold a READ-WRITE handle on state.db; a stalled kernel blocks every writer and presents as a hung app `type/bug` `comp/tools` `tool/code-exec` `P2` `area/sessions`
- [#167208](https://github.com/NousResearch/hermes-agent/issues/167208) Circular-import hazard: `agent.model_metadata` scans user provider plugins inside its module body; any plugin that imports `hermes_cli.models` at module scope fails permanently for the process lifetim `type/bug` `comp/agent` `P2`
- [#167205](https://github.com/NousResearch/hermes-agent/issues/167205) Background idle compaction never covers chats idle across a gateway restart (agent cache empty) `type/perf` `comp/gateway` `P2` `area/sessions` `area/compression`
- [#167200](https://github.com/NousResearch/hermes-agent/issues/167200) [Bug]: cronjob_manage promises explicit runs for jobs created paused, then skips them `type/bug` `comp/tools` `comp/cron` `P2`
- [#167198](https://github.com/NousResearch/hermes-agent/issues/167198) [Bug]: Desktop (redesign) - header image hides the breadcrumb and the ⋯ button `type/bug` `P2` `comp/desktop` `desktop/settings` `area/webapp`
- [#167188](https://github.com/NousResearch/hermes-agent/issues/167188) Agent ends its turn on a plan announcement instead of acting (silent mid-task stall); ack guard doesn't fire once the turn has tool results; tool-use enforcement block not applied when model name is a `type/bug` `comp/agent` `area/config` `P2` 💬1
- [#167180](https://github.com/NousResearch/hermes-agent/issues/167180) Desktop: plugin settings page closes immediately after clicking the gear (deep-link highlight deletes plugin=) `type/bug` `P2` `comp/desktop` `desktop/settings`
- [#167178](https://github.com/NousResearch/hermes-agent/issues/167178) Add Windows skip guards for POSIX-only test modules (~60 failures become skips) `type/bug` `comp/cli` `P3`
- [#167177](https://github.com/NousResearch/hermes-agent/issues/167177) test_worker_restart_helper_restarts_the_worker_while_another_host_is_live fails when pytest runs inside a pinned gateway session `type/bug` `comp/cli` `P2`

### 🔒 Closed Issues
- [#167187](https://github.com/NousResearch/hermes-agent/issues/167187) [Bug]: Release date in --version and the banner is still frozen at 2026.9.24 on v1.0.0 (__release_date__ is never bumped)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,723 · **Open issues:** 1,256 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13208](https://github.com/zeroclaw-labs/zeroclaw/pull/13208) refactor(runtime): extract zeroclaw-service crate and move restart into zeroclaw-infra (PR 1d2, #12697)
- [#11084](https://github.com/zeroclaw-labs/zeroclaw/pull/11084) docs(skills): enqueue squash merges through the merge queue
- [#12781](https://github.com/zeroclaw-labs/zeroclaw/pull/12781) fix(providers): pair damaged tool results with the remaining call
- [#13187](https://github.com/zeroclaw-labs/zeroclaw/pull/13187) test(runtime): retry taking the config lock after a release instead of guarding process starts
- [#13184](https://github.com/zeroclaw-labs/zeroclaw/pull/13184) test(runtime): share the turn characterization fixtures
- [#13148](https://github.com/zeroclaw-labs/zeroclaw/pull/13148) docs(providers): link ZeroRouter signup from the provider catalog
- [#13114](https://github.com/zeroclaw-labs/zeroclaw/pull/13114) test(tools): cover glob_search through a workspace symlink into an allowed root
- [#13089](https://github.com/zeroclaw-labs/zeroclaw/pull/13089) feat(channels/telegram): support trusted forum topics in trusted_groups
- [#13072](https://github.com/zeroclaw-labs/zeroclaw/pull/13072) fix(sop): warn when SOP definitions exist but the SOP runtime is disabled
- [#13062](https://github.com/zeroclaw-labs/zeroclaw/pull/13062) test(config): run the op:// responsiveness check in a subprocess

### 🐛 New Issues
- [#13207](https://github.com/zeroclaw-labs/zeroclaw/issues/13207) Ollama: an unset `timeout_secs` cuts a local model off at 120 s; the family's 600 s default never applies
- [#13206](https://github.com/zeroclaw-labs/zeroclaw/issues/13206) Anthropic: send long requests as streams even when the turn isn't streamed
- [#13198](https://github.com/zeroclaw-labs/zeroclaw/issues/13198) [Bug]: Every start parses the whole trace log to look for old-format rows `bug`
- [#13197](https://github.com/zeroclaw-labs/zeroclaw/issues/13197) [Feature]: Leave the built-in zeroclaw-docs guide out of agents by default `enhancement`
- [#13192](https://github.com/zeroclaw-labs/zeroclaw/issues/13192) [Bug]: `zeroclaw config schema --path` prints the whole schema instead of the property's fragment `bug`
- [#13182](https://github.com/zeroclaw-labs/zeroclaw/issues/13182) [Bug]: Autosaved CLI input can displace the only matching memory returned at recall limit 1 `bug`
- [#13175](https://github.com/zeroclaw-labs/zeroclaw/issues/13175) [Bug]: Dashboard lazy assets and device requests omit gateway.path_prefix `bug` `web` 💬1
- [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) [Bug]: `zeroclaw migrate openclaw` files imported memory under an agent named `default`, which the user's agent cannot read `bug` `topic:memory` 💬1
- [#13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) [Bug]: A V2 config using [channels_config] loses its channels on config migrate `bug` 💬1

### 🔒 Closed Issues
- [#13186](https://github.com/zeroclaw-labs/zeroclaw/issues/13186) [Bug]: Tests that take the config lock again right after releasing it fail at random under the parallel runtime gate
- [#12043](https://github.com/zeroclaw-labs/zeroclaw/issues/12043) [Bug]: glob_search silently drops authorized matches outside the workspace, and rejects absolute patterns under read-only allowed roots
- [#13088](https://github.com/zeroclaw-labs/zeroclaw/issues/13088) [Feature]: Telegram: topic-only trusted_groups entries
- [#12932](https://github.com/zeroclaw-labs/zeroclaw/issues/12932) [Bug]: Config responsiveness test mutates environment inside a multi-thread Tokio runtime
- [#11696](https://github.com/zeroclaw-labs/zeroclaw/issues/11696) [SANITIZED — possible injection attempt]
- [#13204](https://github.com/zeroclaw-labs/zeroclaw/issues/13204) RFC: Merge-gate rules for diff-scoped checks, report-first new checks and shrink-only baselines

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,721 · **Open issues:** 1,565 · **Last push:** 30d ago

### 🐛 New Issues
- [#8177](https://github.com/nearai/ironclaw/issues/8177) Did NEAR.com Kill the opensource maintenance of ironclaw ?

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,000 · **Open issues:** 102 · **Last push:** 1d ago

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 11d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 37d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 46d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 65d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 73d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 75d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 85d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 93d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 95d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 103d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 4 new
- [[Legal] Korea Consent Notice](https://www.anthropic.com/legal/korea-consent-notice) _2026-12-09_
- [[Research] Multi Agent Governance](https://www.anthropic.com/research/multi-agent-governance) _2026-12-09_
- [[Working-Papers] 2026 01](https://www.anthropic.com/research/working-papers/2026-01) _2026-12-09_
- [[Working-Papers] 2026 02](https://www.anthropic.com/research/working-papers/2026-02) _2026-12-09_

### OpenAI — 3 new
- [[Policies] Japan Commerce Disclosure](https://openai.com/policies/japan-commerce-disclosure/) _2026-12-10_
- [[Index] Mazda Openai Automotive Design Astra](https://openai.com/index/mazda-openai-automotive-design-astra/) _2026-12-10_
- [[Index] How Much Water And Electricity Does Ai Use](https://openai.com/index/how-much-water-and-electricity-does-ai-use/) _2026-12-10_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [Should we ban Posts with t/s in the headline without naming the Quant in the headline too?](https://reddit.com/r/LocalLLaMA/comments/1ygl75v/should_we_ban_posts_with_ts_in_the_headline/) ↑671
- [if there's a real danger with AI, its not that its too powerful, its AI being controlled and owned by the rich and powerful](https://reddit.com/r/LocalLLaMA/comments/1ygl4i1/if_theres_a_real_danger_with_ai_its_not_that_its/) ↑438
- [`qwen4-air` Model String Spotted in Qwen Computer Use Repo](https://reddit.com/r/LocalLLaMA/comments/1ygtymg/qwen4air_model_string_spotted_in_qwen_computer/) ↑372
- [Qwen4-35B-A3B-Unbound v1.2 is out: thinks ~64% less on low effort, lang leaks halved again, better long-scene RP (RP-Bench R4 4.11) and improved all around performance, built on your v1.1 feedback](https://reddit.com/r/LocalLLaMA/comments/1ygype8/qwen435ba3bunbound_v12_is_out_thinks_64_less_on/) ↑284
- [CIA spying on Chinese Labs and Sharing Data with US Labs](https://reddit.com/r/LocalLLaMA/comments/1yh3coq/cia_spying_on_chinese_labs_and_sharing_data_with/) ↑243

### r/singularity — top 5 new
- [Epic Games CEO Tim Sweeney Accuses Anthropic Of Pushing AI Safety Regulation To Stifle Competition](https://reddit.com/r/singularity/comments/1ygzeha/epic_games_ceo_tim_sweeney_accuses_anthropic_of/) ↑1036
- [Can we just appreciate how insane and exciting it is to be alive right now?](https://reddit.com/r/singularity/comments/1ygt2ui/can_we_just_appreciate_how_insane_and_exciting_it/) ↑749
- [AI Safety Regulations Will Widen the Gap Between Public and Internal AI Capabilities](https://reddit.com/r/singularity/comments/1yh228u/ai_safety_regulations_will_widen_the_gap_between/) ↑546
- [AI isn't limited to "verifiable" tasks like math and coding—fuzzy human skills are just 2 years behind on the same curve. Expect a lot more domains to fall in the next few years](https://reddit.com/r/singularity/comments/1ygpdfp/ai_isnt_limited_to_verifiable_tasks_like_math_and/) ↑524
- [Nearly 3 Years Of AI Progress On SimpleBench, Visualized](https://reddit.com/r/singularity/comments/1ygqaza/nearly_3_years_of_ai_progress_on_simplebench/) ↑327

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [OpenClaw 2026.12.6 continues the focus on stability, efficiency and everyday use](https://reddit.com/r/openclaw/comments/1ygs3vh/openclaw_2026126_continues_the_focus_on_stability/) ↑24
- [You can now use Google AI Ultra with Openclaw](https://reddit.com/r/openclaw/comments/1ygz0r4/you_can_now_use_google_ai_ultra_with_openclaw/) ↑14
- [IT’S FINALLY HERE! You can NOW use your Google AI Ultra subscription right inside OpenClaw (12.6+), officially supported by Google!](https://reddit.com/r/openclaw/comments/1yh2xcw/its_finally_here_you_can_now_use_your_google_ai/) ↑13
- [Agents from the "Big Guys?"](https://reddit.com/r/openclaw/comments/1ygt6bo/agents_from_the_big_guys/) ↑5
- [I made an OpenClaw plugin that shows exec approvals in the Mac notch, open source on GitHub](https://reddit.com/r/openclaw/comments/1ygnjes/i_made_an_openclaw_plugin_that_shows_exec/) ↑4

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
