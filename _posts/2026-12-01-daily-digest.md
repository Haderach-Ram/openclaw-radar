---
layout: post
title: "Ecosystem Digest — 2026-12-01"
date: 2026-12-01 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-01
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,488 | 7 | 2 | 10 | 2 |
| **hermesagent** | 267,304 | 6 | 3 | 9 | 1 |
| **ZeroClaw** | 33,656 | 7 | 1 | 10 | 0 |
| **IronClaw** | 12,718 | 0 | 0 | 0 | 0 |
| **Moltis** | 2,991 | 0 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,488 · **Open issues:** 9,523 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.1-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.3) — openclaw 2026.12.1-beta.3
- [v2026.11.13](https://github.com/openclaw/openclaw/releases/tag/v2026.11.13) — openclaw 2026.11.13

### ✅ Merged PRs
- [#209720](https://github.com/openclaw/openclaw/pull/209720) fix: unpin conversations moved into a sidebar group from the menu
- [#207825](https://github.com/openclaw/openclaw/pull/207825) test(doctor): remove unused migration fixture default
- [#209633](https://github.com/openclaw/openclaw/pull/209633) improve: render Markdown in user question prompts
- [#209693](https://github.com/openclaw/openclaw/pull/209693) fix: keep WhatsApp connected when WhatsApp retires an old client version
- [#207826](https://github.com/openclaw/openclaw/pull/207826) test(doctor): remove unused model fixture default
- [#209707](https://github.com/openclaw/openclaw/pull/209707) fix(crabbox): report shorter worker leases at startup
- [#209708](https://github.com/openclaw/openclaw/pull/209708) chore(i18n): refresh native locales
- [#209684](https://github.com/openclaw/openclaw/pull/209684) fix: unblock core lint for chat dictation tests
- [#209709](https://github.com/openclaw/openclaw/pull/209709) perf(ci): build each runtime test graph once
- [#209702](https://github.com/openclaw/openclaw/pull/209702) fix: keep Template previews readable in chat and on phones

### 🐛 New Issues
- [#209717](https://github.com/openclaw/openclaw/issues/209717) [Feature]: Read-only access to an agent's own automations on non-owner turns `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` 💬2
- [#209711](https://github.com/openclaw/openclaw/issues/209711) [Bug]: Sandboxed runs ignore `skills.limits.maxSkillsPromptChars` — skills catalog is rebuilt at the 18,000-char default `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#209705](https://github.com/openclaw/openclaw/issues/209705) [Bug]: Update to 2026.11.12 times out on Windows: validation + plugin capture exceeds budget (reproducible) `bug` `bug:crash` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `P0` `issue-rating: 🦐 gold shrimp` `impact:ux-release-blocker` 💬1
- [#209694](https://github.com/openclaw/openclaw/issues/209694) [Bug]: Image token estimate (2000 x 1.2 per screenshot) makes V2 compaction fail silently and triggers false precheck overflow on ChatGPT route `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` `impact:session-state` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬2
- [#209689](https://github.com/openclaw/openclaw/issues/209689) [Bug]: an image named by both its path and file:// URL is attached to the model twice `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#209688](https://github.com/openclaw/openclaw/issues/209688) [Bug]: claude-cli history import duplicates prompts that carry files or images in chat.history `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#209683](https://github.com/openclaw/openclaw/issues/209683) [Bug]: llm-task ignores its schema on local models, so structured answers come back with the wrong fields `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1

### 🔒 Closed Issues
- [#209690](https://github.com/openclaw/openclaw/issues/209690) [Bug]: WhatsApp channel permanently down with 405 (client_too_old) after a WhatsApp version cutoff — version is resolved from Baileys master, not web.whatsapp.com
- [#209703](https://github.com/openclaw/openclaw/issues/209703) `doctor` check `skill-workshop/tool-policy` always fails with "Cannot verify the installed tool authority … Repair the OpenClaw state database" on a healthy state DB (empty `template_installs`, consen

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬103 · 14h ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬87 · 6d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 267,304 · **Open issues:** 54,193 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261130T065826Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261130T065826Z-v0.23.5) — Hermes Agent canary canary.20261130T065826Z-v0.23.5

### ✅ Merged PRs
- [#133276](https://github.com/NousResearch/hermes-agent/pull/133276) fix(compression): context summaries stay in the user's language when assistant replies drift (#130117, salvage #130194)
- [#162108](https://github.com/NousResearch/hermes-agent/pull/162108) fix(kanban): concurrency-cap edits apply on the next tick, no gateway restart (salvage #154319, #160110)
- [#162129](https://github.com/NousResearch/hermes-agent/pull/162129) Empty sessions left by dead cron fires are cleaned up after a day instead of slowing the gateway for 90 (salvage #160922)
- [#161896](https://github.com/NousResearch/hermes-agent/pull/161896) feat(catalog): update MrScraper to 4.2.0
- [#162119](https://github.com/NousResearch/hermes-agent/pull/162119) test(tui_gateway): join the rebuilt-away notification poller to the hang deadline
- [#162085](https://github.com/NousResearch/hermes-agent/pull/162085) Background processes stay in the CLI dock and status bar after a chat is compressed
- [#162111](https://github.com/NousResearch/hermes-agent/pull/162111) fix(codex): stop offering retired Codex models and warn when one is configured (salvage #139455)
- [#162115](https://github.com/NousResearch/hermes-agent/pull/162115) fix(cron): a run whose every tool call was refused is recorded as failed (#135544, salvage #145665 #135561)
- [#162101](https://github.com/NousResearch/hermes-agent/pull/162101) test(desktop): the Windows release-holder tests no longer fail when the console host exits late

### 🐛 New Issues
- [#162149](https://github.com/NousResearch/hermes-agent/issues/162149) [Feature]: Option to turn off the local Chromium fallback when the cloud browser provider fails `type/security` `comp/tools` `tool/browser` `area/config` `P3` `area/sessions`
- [#162148](https://github.com/NousResearch/hermes-agent/issues/162148) [Feature]: Bot Screen tab cannot be popped out into its own window `type/feature` `P3` `comp/desktop` `desktop/shell`
- [#162144](https://github.com/NousResearch/hermes-agent/issues/162144) [Bug]: Locking any skill makes every local terminal, write_file and patch call walk all skills roots (~100 ms per call at 1,500 skills) `type/perf` `comp/tools` `tool/terminal` `tool/file` `tool/skills` `backend/local` `P2`
- [#162138](https://github.com/NousResearch/hermes-agent/issues/162138) [Bug]: Bedrock Converse never sends the reasoning effort to OpenAI GPT models `type/bug` `comp/agent` `provider/bedrock` `P2`
- [#162133](https://github.com/NousResearch/hermes-agent/issues/162133) [Feature]: T3 Code-inspired subscription onboarding and cross-device coding workspace for Hermes Desktop and Mobile `type/feature` `area/auth` `P3` `comp/desktop` `area/billing` `area/sessions` `desktop/settings`
- [#162127](https://github.com/NousResearch/hermes-agent/issues/162127) Connect project coordination, worker monitoring and contextual side chats in Desktop `type/feature` `tool/delegate` `P3` `comp/desktop` `area/sessions` `desktop/sessions` `area/webapp`

### 🔒 Closed Issues
- [#117734](https://github.com/NousResearch/hermes-agent/issues/117734) Kanban gateway dispatcher reads all kanban.* caps once at boot; live config changes are ignored until restart (repeat spawn bursts)
- [#148006](https://github.com/NousResearch/hermes-agent/issues/148006) kanban dispatcher: re-read `kanban.*` settings between ticks — a cap currently requires a restart, and a restart kills in-flight cards
- [#160855](https://github.com/NousResearch/hermes-agent/issues/160855) v0.23.4: leaked open cron sessions can't be pruned, saturate gateway loop (liveness-watchdog restart loop); unclean stop leaves stale ownership that blocks dashboard writes

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,656 · **Open issues:** 1,257 · **Last push:** 2h ago

### ✅ Merged PRs
- [#12465](https://github.com/zeroclaw-labs/zeroclaw/pull/12465) test(session): cover persisted Unicode tool output caps
- [#12464](https://github.com/zeroclaw-labs/zeroclaw/pull/12464) test(tools): cover UTF-8 caps after HTTP decompression
- [#12462](https://github.com/zeroclaw-labs/zeroclaw/pull/12462) test(tools): cover Unicode and literal glob filenames
- [#12433](https://github.com/zeroclaw-labs/zeroclaw/pull/12433) test(rpc): cover pending request cleanup after cancellation
- [#12428](https://github.com/zeroclaw-labs/zeroclaw/pull/12428) test(api): distinguish singly decoded schema reference keys
- [#12787](https://github.com/zeroclaw-labs/zeroclaw/pull/12787) fix(parser): keep quoted close tags inert on closed and unclosed tool_call wrappers
- [#12791](https://github.com/zeroclaw-labs/zeroclaw/pull/12791) fix(security): enforce DNS-pinned direct transport on multimodal/LinkedIn, validate browser goto, harden git_operations, and sort MCP tools
- [#12789](https://github.com/zeroclaw-labs/zeroclaw/pull/12789) fix(plugins): require distinct native-builder provenance before deserializing .cwasm
- [#12440](https://github.com/zeroclaw-labs/zeroclaw/pull/12440) feat(plugins): add host-mediated agent wake dispatch (dispatch.wake)
- [#12843](https://github.com/zeroclaw-labs/zeroclaw/pull/12843) fix(zerorelay): wait for the enrollment POST in the stop test

### 🐛 New Issues
- [#12842](https://github.com/zeroclaw-labs/zeroclaw/issues/12842) RFC: Untrusted-content guardrail (turn taint, sink rules, egress filtering)
- [#12840](https://github.com/zeroclaw-labs/zeroclaw/issues/12840) [Bug]: Webhook channels drop conversation history between turns 💬1
- [#12836](https://github.com/zeroclaw-labs/zeroclaw/issues/12836) [Feature]: Align inherited runtime limits with quickstart and size the default conversation budget from the model's window `enhancement`
- [#12818](https://github.com/zeroclaw-labs/zeroclaw/issues/12818) RFC: Verified approvals for the maintenance fast lane `type:rfc`
- [#12817](https://github.com/zeroclaw-labs/zeroclaw/issues/12817) test(update): Windows locked-swap tests fail intermittently with os error 32
- [#12816](https://github.com/zeroclaw-labs/zeroclaw/issues/12816) [SANITIZED — possible injection attempt] `enhancement`
- [#12815](https://github.com/zeroclaw-labs/zeroclaw/issues/12815) [Bug]: tool loop drops a model call's usage when the channel turn is stopped from outside

### 🔒 Closed Issues
- [#12662](https://github.com/zeroclaw-labs/zeroclaw/issues/12662) [Feature]: Remove the unreachable Raspberry Pi LED tools from zeroclaw-hardware

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,718 · **Open issues:** 1,576 · **Last push:** 21d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 2,991 · **Open issues:** 128 · **Last push:** 38d ago

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 2d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 28d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 37d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 56d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 64d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 66d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 76d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 84d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 86d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 94d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 3 new
- [[Legal] Ireland Gender Pay Gap Report](https://www.anthropic.com/legal/ireland-gender-pay-gap-report) _2026-11-30_
- [National Security And Public Sector Advisory Council](https://www.anthropic.com/national-security-and-public-sector-advisory-council) _2026-11-30_
- [[Research] Server Firmware Vulnerability](https://www.anthropic.com/research/server-firmware-vulnerability) _2026-11-30_

### OpenAI — 2 new
- [[Customer-Stories] Smart Biz It Dots](https://openai.com/business/customer-stories/smart-biz-it-dots/) _2026-11-30_
- [[Index] People Must Remain In Control Of The Future](https://openai.com/index/people-must-remain-in-control-of-the-future/) _2026-11-30_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [Philip Emanuel Weidmann, developer of Heretic, found dead in Bhopal.](https://reddit.com/r/LocalLLaMA/comments/1y9gsrf/philip_emanuel_weidmann_developer_of_heretic/) ↑1548
- [Qwen4-4B, 27B and 35B-A3B spotted across multiple inference engines. A compilation of everything we know so far.](https://reddit.com/r/LocalLLaMA/comments/1y9fk0i/qwen44b_27b_and_35ba3b_spotted_across_multiple/) ↑541
- [qwen 4 35b a3b PRs](https://reddit.com/r/LocalLLaMA/comments/1y9bkc6/qwen_4_35b_a3b_prs/) ↑464
- [Qwen4-4B and more Qwen4-27B PRs found](https://reddit.com/r/LocalLLaMA/comments/1y9etev/qwen44b_and_more_qwen427b_prs_found/) ↑329
- [[SANITIZED — possible injection attempt]](https://reddit.com/r/LocalLLaMA/comments/1y9pnfw/someone_used_ai_to_rewrite_nvidias_linux_driver/) ↑285

### r/singularity — top 5 new
- [4 years ago today, OpenAI quietly released a 'research preview' called ChatGPT](https://reddit.com/r/singularity/comments/1y906fx/4_years_ago_today_openai_quietly_released_a/) ↑1357
- [Cryptographer Nadim Kobeissi says he’s seen Anthropic’s major cryptography result and credits its discovery to prompting Claude alone. He rules out RSA and expects a release within 24 hours.](https://reddit.com/r/singularity/comments/1y97jqk/cryptographer_nadim_kobeissi_says_hes_seen/) ↑1111
- [Google halts the Anthropic domination](https://reddit.com/r/singularity/comments/1y9db9z/google_halts_the_anthropic_domination/) ↑1091
- [ANTICIPATED ANTHROPIC PAPER TO BE ABOUT "QUASI-POLYNOMIAL ALGORITHMS FOR INTEGRAL AND MODULE LATTICES"](https://reddit.com/r/singularity/comments/1y98ze0/anticipated_anthropic_paper_to_be_about/) ↑375
- [Anthropics upcoming crypanalytic result! Possibly Deciphered to be "Quasi-polynomial quantum algorithms for integral lattices and module lattices of small rank over power-of-two cyclotomic rings"](https://reddit.com/r/singularity/comments/1y98ww9/anthropics_upcoming_crypanalytic_result_possibly/) ↑324

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Interesting date choice 👀](https://reddit.com/r/openclaw/comments/1y9m9nd/interesting_date_choice/) ↑4
- [Omnesis Context Layer — Giving Openclaw access to my imessage, whatsapp, banks, all the web pages I’ve seen, apple health, and more](https://reddit.com/r/openclaw/comments/1y952zm/omnesis_context_layer_giving_openclaw_access_to/) ↑3
- [Gateway main-thread stalls on macOS: what I measured, what I changed, and a permission gotcha](https://reddit.com/r/openclaw/comments/1y8z6tm/gateway_mainthread_stalls_on_macos_what_i/) ↑1

### X — @openclaw
- [It's OpenClaws One Year Anniversary!

The best part of building in the open this past year has been seeing what you’ve m](https://x.com/openclaw/status/2125273417561850199) ↑0 🔁0 · recent
- [Interesting date choice 👀

Logan Kilpatrick (
@OfficialLoganK
) from 
@GoogleDeepMind
 joins The ClawCast live Wednesday](https://x.com/openclaw/status/2127531584282829079) ↑0 🔁0 · recent
- [One week until ClawCon Shenzhen (Sun, Dec 6) 🦞

Hear from 
@vincent_koc
 (OpenClaw), Allen Chao (M5Stack), Mark Shan (Te](https://x.com/openclaw/status/2127198424063672626) ↑0 🔁0 · recent
- [Check out our Chief Architect 
@vincent_koc
 on the 
@chain_ofthought
 podcast with 
@ConorBronsdon
 talking CI, multipl](https://x.com/openclaw/status/2126802216040509909) ↑0 🔁0 · recent
- [More small devices running OpenClaw ahead of Claw Hack and ClawCon Shenzhen next week.](https://x.com/openclaw/status/2126788190531113388) ↑0 🔁0 · recent


### X — @steipete
- [Cursor-> Grok Build rename is a puzzling move. Grok brand to me is low-guardrails, unhinged NSFW anime Annie, not a seri](https://x.com/steipete/status/2127518604203864384) ↑0 🔁0 · recent
- [huh, so Google finally built an MCP and is now forbidding clis like gog unless you pay them more? classy](https://x.com/steipete/status/2125654555262431248) ↑0 🔁0 · recent
- [What a year this has been! Time to reflect and do a blog post over the holidays.

OC is in a great place, we found a nic](https://x.com/steipete/status/2125422797304549672) ↑0 🔁0 · recent
---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
