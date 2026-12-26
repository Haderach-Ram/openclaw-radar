---
layout: post
title: "Ecosystem Digest — 2026-12-26"
date: 2026-12-26 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-26
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,811 | 8 | 4 | 10 | 2 |
| **hermesagent** | 276,255 | 6 | 7 | 10 | 1 |
| **ZeroClaw** | 33,914 | 1 | 3 | 10 | 0 |
| **IronClaw** | 12,728 | 1 | 0 | 0 | 0 |
| **Moltis** | 3,035 | 0 | 0 | 1 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,811 · **Open issues:** 10,239 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.24-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24-beta.1) — openclaw 2026.12.24-beta.1
- [v2026.12.21](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21) — openclaw 2026.12.21

### ✅ Merged PRs
- [#233143](https://github.com/openclaw/openclaw/pull/233143) test(gateway): wait for the held turn before reading its chat history
- [#233138](https://github.com/openclaw/openclaw/pull/233138) perf(sessions): use identity index in readVisibleTranscriptStats
- [#233129](https://github.com/openclaw/openclaw/pull/233129) fix: keep the --as name when you reinstall a skill whose SKILL.md name changed
- [#233084](https://github.com/openclaw/openclaw/pull/233084) fix(android): open one menu when you hold a word in a code block
- [#233121](https://github.com/openclaw/openclaw/pull/233121) fix: let backups restored through /var/tmp on macOS start again
- [#233104](https://github.com/openclaw/openclaw/pull/233104) fix: avoid recounting long chats after a prompt edit and a new reply
- [#232781](https://github.com/openclaw/openclaw/pull/232781) fix: keep other chats responding while a very long chat is deleted
- [#233110](https://github.com/openclaw/openclaw/pull/233110) fix: save Knowledge activity once per search instead of once per result
- [#233074](https://github.com/openclaw/openclaw/pull/233074) fix(backup): keep backups from failing when cleanup runs at the same time
- [#233087](https://github.com/openclaw/openclaw/pull/233087) fix: open the Android message menu where you hold a long answer

### 🐛 New Issues
- [#233156](https://github.com/openclaw/openclaw/issues/233156) [Feature]: One Activity page for what the agent is doing, watching and has done `clawsweeper:intake:feature` 💬1
- [#233151](https://github.com/openclaw/openclaw/issues/233151) fix(cli): reject blank --version/--tag before verifying a skill `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:security` `issue-rating: 🦞 diamond lobster` 💬1
- [#233147](https://github.com/openclaw/openclaw/issues/233147) Bare `<|DSML|invoke>` blocks and orphan DSML tags still reach delivered replies on 2026.12.21 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬2
- [#233145](https://github.com/openclaw/openclaw/issues/233145) [Feature]: Let plugin tools match an attachment to the message that started a turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#233144](https://github.com/openclaw/openclaw/issues/233144) [Feature]: Let plugins match an automation result to the agent run `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#233133](https://github.com/openclaw/openclaw/issues/233133) [Feature]: Opt-in caller-bound authorization for sensitive node commands `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `impact:security` `issue-rating: 🌊 off-meta tidepool` 💬2
- [#233131](https://github.com/openclaw/openclaw/issues/233131) [Bug]: Memory search ranking regressed for natural-language queries after 2026.9.9 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `impact:session-state` `clawsweeper:current-main-repro` `issue-rating: 🦀 challenger crab` 💬3
- [#233128](https://github.com/openclaw/openclaw/issues/233128) memory-wiki: wiki_search finds nothing for natural CJK sentences (query tokenizer keeps a whole CJK run as one token) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1

### 🔒 Closed Issues
- [#233139](https://github.com/openclaw/openclaw/issues/233139) Gateway access-loss test fails when it reads history while a turn is finishing
- [#232997](https://github.com/openclaw/openclaw/issues/232997) [Bug]: Android: hold a word in a code box, and two menus open on top of each other
- [#233108](https://github.com/openclaw/openclaw/issues/233108) [Bug]: Knowledge searches wait for a separate activity save for every result
- [#233073](https://github.com/openclaw/openclaw/issues/233073) [Bug]: backup create can fail while another backup or Doctor cleans up temporary folders

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 20d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 276,255 · **Open issues:** 59,046 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261225T064627Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261225T064627Z-v1.1.1) — Hermes Agent canary canary.20261225T064627Z-v1.1.1

### ✅ Merged PRs
- [#176607](https://github.com/NousResearch/hermes-agent/pull/176607) fix(desktop): picking a model after a fallback switches the chat to it
- [#176591](https://github.com/NousResearch/hermes-agent/pull/176591) fix(desktop): saving a file keeps its Windows line endings and its encoding
- [#176600](https://github.com/NousResearch/hermes-agent/pull/176600) fix(desktop): Enter while Hermes is working follows your busy setting instead of stopping the turn
- [#176576](https://github.com/NousResearch/hermes-agent/pull/176576) fix(desktop): open after an AppImage update on a slow Linux computer
- [#176598](https://github.com/NousResearch/hermes-agent/pull/176598) fix(desktop): a long failed message fits the chat and can be dismissed
- [#176588](https://github.com/NousResearch/hermes-agent/pull/176588) fix(desktop): typing after a click on a file chip is no longer lost
- [#176589](https://github.com/NousResearch/hermes-agent/pull/176589) fix(desktop): an old copy of an agent's instructions can't overwrite newer text
- [#176590](https://github.com/NousResearch/hermes-agent/pull/176590) fix(desktop): a long compacted subagent chat shows every message in its own window
- [#176287](https://github.com/NousResearch/hermes-agent/pull/176287) perf(compression): try recoverable tool-result projection before elective preflight summary
- [#176434](https://github.com/NousResearch/hermes-agent/pull/176434) fix(mcp): a write whose reply was lost says it may already have run, so it isn't sent twice

### 🐛 New Issues
- [#176611](https://github.com/NousResearch/hermes-agent/issues/176611) doctor: no check for wedged sessions - a chat can refuse every new turn forever `type/bug` `comp/gateway` `P2` `area/sessions`
- [#176608](https://github.com/NousResearch/hermes-agent/issues/176608) Web UI: no visibility of queued messages or stuck turns, no way to clear a wedged session `type/bug` `P2` `comp/dashboard` `area/sessions` `area/webapp`
- [#176602](https://github.com/NousResearch/hermes-agent/issues/176602) [Bug]: disk-cleanup's empty-dir sweep removes Hermes runtime dirs (worker-outboxes, pairing, hooks, pending_messages, …) `type/bug` `comp/plugins` `P3` 💬1
- [#176597](https://github.com/NousResearch/hermes-agent/issues/176597) [Bug]: prepare_ahead — a background_review fork's compression can't see the main agent's completed prepared summary (state is per-agent; the session-row save fires on release, an hour late here), so t `type/perf` `comp/agent` `P2` `area/compression` 💬1
- [#176592](https://github.com/NousResearch/hermes-agent/issues/176592) [Feature]: Cron: a positive "dispatch happened" counter that no skip path can write `type/feature` `comp/cron` `P3`
- [#176582](https://github.com/NousResearch/hermes-agent/issues/176582) [Bug]: Store update stays on Downloading after the package is staged `type/bug` `comp/cli` `P2` `comp/desktop` `os/windows` 💬2

### 🔒 Closed Issues
- [#174389](https://github.com/NousResearch/hermes-agent/issues/174389) Desktop: every turn starts on a 429-ing fallback model instead of the session's selected model (fallback notice repeats)
- [#175944](https://github.com/NousResearch/hermes-agent/issues/175944) [Bug]: Saving in the built-in file editor changes all Windows line endings (CRLF) to LF
- [#174736](https://github.com/NousResearch/hermes-agent/issues/174736) [Bug]: Desktop file preview destroys non-UTF-8 text on save
- [#176216](https://github.com/NousResearch/hermes-agent/issues/176216) [Bug]: Desktop: host.composer.submit ignores busy_input_mode and takes the interrupt route while the agent is working
- [#175890](https://github.com/NousResearch/hermes-agent/issues/175890) [Bug]: Desktop: second Enter interrupts the running turn again instead of steering the queued message
- [#140835](https://github.com/NousResearch/hermes-agent/issues/140835) Prepared-image recovery card offers "Restore image draft" but no way to dismiss it
- [#176477](https://github.com/NousResearch/hermes-agent/issues/176477) [Bug]: Desktop failed prompts overflow chat pane and hide dismiss controls

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,914 · **Open issues:** 1,094 · **Last push:** 14h ago

### ✅ Merged PRs
- [#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336) fix(rpc): switch V4 agent models between turns
- [#13616](https://github.com/zeroclaw-labs/zeroclaw/pull/13616) feat(providers): add GMI Cloud model provider
- [#13608](https://github.com/zeroclaw-labs/zeroclaw/pull/13608) feat(web_search): add Exa search provider
- [#13196](https://github.com/zeroclaw-labs/zeroclaw/pull/13196) ci(docker): copy release images to Docker Hub as zeroclawlabs/zeroclaw
- [#13625](https://github.com/zeroclaw-labs/zeroclaw/pull/13625) fix(providers): retry 429 on last remaining fallback candidate
- [#13624](https://github.com/zeroclaw-labs/zeroclaw/pull/13624) fix(schema): strip JSON Schema conditional keywords for Gemini
- [#13685](https://github.com/zeroclaw-labs/zeroclaw/pull/13685) test(channels): keep Slack sender lookups on the mock server
- [#13684](https://github.com/zeroclaw-labs/zeroclaw/pull/13684) fix(tools): reject non-boolean git_forge pull.create draft
- [#13681](https://github.com/zeroclaw-labs/zeroclaw/pull/13681) fix(tools): reject non-integer pushover priority instead of dropping it
- [#13631](https://github.com/zeroclaw-labs/zeroclaw/pull/13631) fix(tools): unquote .env values that carry an inline comment

### 🐛 New Issues
- [#13698](https://github.com/zeroclaw-labs/zeroclaw/issues/13698) [Bug]: Web dashboard toolCatalog cache is never invalidated after "Reload daemon" `bug`

### 🔒 Closed Issues
- [#13558](https://github.com/zeroclaw-labs/zeroclaw/issues/13558) [Feature]: feat(web_search): add Exa as a search provider
- [#10573](https://github.com/zeroclaw-labs/zeroclaw/issues/10573) [Feature]: Bind gateway pairing tokens to roster users for scoped remote principals
- [#11996](https://github.com/zeroclaw-labs/zeroclaw/issues/11996) [Feature]: send_via: explicit attachments checked under the read policy

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,728 · **Open issues:** 1,569 · **Last push:** 46d ago

### 🐛 New Issues
- [#8183](https://github.com/nearai/ironclaw/issues/8183) anthropic_oauth: all subscription requests now 429 — Anthropic gates OAuth tokens behind the Agent SDK marker system block (fix: prepend marker block)

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,035 · **Open issues:** 123 · **Last push:** 2h ago

### ✅ Merged PRs
- [#1426](https://github.com/moltis-org/moltis/pull/1426) refactor(cron): compute run times with moonkit-schedule

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 27d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 53d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 62d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 81d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 89d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 91d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 101d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 109d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 111d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 119d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [2026 was the year of local AI, 2027 will be even better. Merry Christmas everyone!](https://reddit.com/r/LocalLLaMA/comments/1ytgikf/2026_was_the_year_of_local_ai_2027_will_be_even/) ↑567
- [GPT-6.3 Astra isn't the only model that can script Blender 3D videos. Built this floating city in Blender 5.3 with MiniMax M4](https://reddit.com/r/LocalLLaMA/comments/1yt60tp/gpt63_astra_isnt_the_only_model_that_can_script/) ↑500
- [https://huggingface.co/inclusionAI/Ling-3.3-flash](https://reddit.com/r/LocalLLaMA/comments/1yt9ppy/httpshuggingfacecoinclusionailing33flash/) ↑408
- [What happened to Ergo? Amazon released it weeks ago but I haven’t seen it discussed any further after the initial release hype.](https://reddit.com/r/LocalLLaMA/comments/1ytkwuw/what_happened_to_ergo_amazon_released_it_weeks/) ↑266
- [Has the Unbound creator /u/Turbulent-Sky5396 been banned from reddit?](https://reddit.com/r/LocalLLaMA/comments/1yth4vi/has_the_unbound_creator_uturbulentsky5396_been/) ↑179

### r/singularity — top 5 new
- [ChatGPT, Gemini, Claude and Grok were given a home video from Christmas Eve 2011, told it was live, and left in charge of the house](https://reddit.com/r/singularity/comments/1ytch3m/chatgpt_gemini_claude_and_grok_were_given_a_home/) ↑3962
- [Stanford Student Says Claude Opus Silently Removed Critical Data From His Team’s Research Without Warning](https://reddit.com/r/singularity/comments/1ytaf2k/stanford_student_says_claude_opus_silently/) ↑2621
- [Opus 5.6 uncovers a previously unnoticed nuclear test in 1968 Apollo 8 photos](https://reddit.com/r/singularity/comments/1yt18wa/opus_56_uncovers_a_previously_unnoticed_nuclear/) ↑1622
- [Anthropic vs OpenAI, 2026](https://reddit.com/r/singularity/comments/1ytha7a/anthropic_vs_openai_2026/) ↑674
- [AI Researcher: Curing Cancer, Solving Immortality and Quantum Gravity Can Only Be Properly Explored by Scaling Test-Time Compute in Latent Space, Not By Reasoning Purely Through Words.](https://reddit.com/r/singularity/comments/1ythxm7/ai_researcher_curing_cancer_solving_immortality/) ↑558

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [How to match the proactivity of Muse or Dot?](https://reddit.com/r/openclaw/comments/1yt77vm/how_to_match_the_proactivity_of_muse_or_dot/) ↑34
- [Is it just me or are all the ways to use openclaw from your phone kinda bad?](https://reddit.com/r/openclaw/comments/1ytoyho/is_it_just_me_or_are_all_the_ways_to_use_openclaw/) ↑18
- [OpenClaw v2026.12.21 is out! Self-repairing automations, drag-and-drop chats, SSH and more](https://reddit.com/r/openclaw/comments/1ytmoig/openclaw_v20261221_is_out_selfrepairing/) ↑4
- [Openclaw + Gemini](https://reddit.com/r/openclaw/comments/1ytb7w1/openclaw_gemini/) ↑4
- [Unsafe to use for business/commercial purposes?](https://reddit.com/r/openclaw/comments/1ytnode/unsafe_to_use_for_businesscommercial_purposes/) ↑2

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
