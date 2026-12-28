---
layout: post
title: "Ecosystem Digest — 2026-12-28"
date: 2026-12-28 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-28
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,935 | 12 | 5 | 10 | 0 |
| **hermesagent** | 276,712 | 4 | 5 | 10 | 1 |
| **ZeroClaw** | 33,928 | 5 | 1 | 10 | 0 |
| **IronClaw** | 12,726 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,041 | 0 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,935 · **Open issues:** 10,320 · **Last push:** <1h ago

### ✅ Merged PRs
- [#234152](https://github.com/openclaw/openclaw/pull/234152) fix: match retry account numbers to the saved account list
- [#234366](https://github.com/openclaw/openclaw/pull/234366) fix(plugins): release source captures after the last caller finishes
- [#234299](https://github.com/openclaw/openclaw/pull/234299) refactor: reuse Git setup in template prewarm tests
- [#234367](https://github.com/openclaw/openclaw/pull/234367) test(ios): expect the Max effort label
- [#234321](https://github.com/openclaw/openclaw/pull/234321) fix: tell agents when a PixVerse template ignores the audio setting
- [#234352](https://github.com/openclaw/openclaw/pull/234352) fix: keep the person you mentioned when you undo in a queued message
- [#234297](https://github.com/openclaw/openclaw/pull/234297) fix(update): let --dry-run preview a prepared release while the Gateway runs
- [#234332](https://github.com/openclaw/openclaw/pull/234332) fix: stop re-sending answered Slack DM requests that had a link preview
- [#233922](https://github.com/openclaw/openclaw/pull/233922) fix: keep chats and automations running after tool history is compacted
- [#234308](https://github.com/openclaw/openclaw/pull/234308) fix(ui): open a new chat with /new during history refresh

### 🐛 New Issues
- [#234397](https://github.com/openclaw/openclaw/issues/234397) [Bug]: Claude CLI fork loses a stopped turn's screenshot after a scheduled script notice `bug`
- [#234392](https://github.com/openclaw/openclaw/issues/234392) [Bug]: Android chat jitters scrolled-up text 19-29 px on every streaming chunk before snapping back `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `maturity:stable` `impact:ux-friction` 💬1
- [#234390](https://github.com/openclaw/openclaw/issues/234390) [Bug]: Doctor backup scratch repair hint omits the active --profile / --container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `maturity:stable` `impact:ux-friction` 💬1
- [#234389](https://github.com/openclaw/openclaw/issues/234389) [Bug]: Linked-plugin incomplete-install hint omits the active --profile / --container (copied doctor --fix repairs another context) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#234388](https://github.com/openclaw/openclaw/issues/234388) Failed Run now on a future one-shot reminder uses up its scheduled retries `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#234386](https://github.com/openclaw/openclaw/issues/234386) [Bug]: Control UI Devices page repeats 5 requests on revisit when no nodes are paired `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#234381](https://github.com/openclaw/openclaw/issues/234381) fix(pr): handle a stale canonical bootstrap inventory `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` `status: ⏳ waiting on maintainer` 💬1
- [#234379](https://github.com/openclaw/openclaw/issues/234379) [Bug]: OTel labels Chat Completions model calls text_completion and Vertex calls chat `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#234376](https://github.com/openclaw/openclaw/issues/234376) [Bug]: `openclaw infer image describe` and `model run --local` fail in agent exec when the secret egress proxy is on `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` `status: ⏳ waiting on maintainer` 💬1
- [#234375](https://github.com/openclaw/openclaw/issues/234375) [Bug]: Sign out of OpenClaw ID disappears from the menu while the Control UI is reconnecting `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬2
- [#234372](https://github.com/openclaw/openclaw/issues/234372) Linux Quick Chat sends a draft to the same agent on a new Primary Gateway without asking `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:security` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#234368](https://github.com/openclaw/openclaw/issues/234368) CLI: blank --agent in openclaw tools usage commands silently targets main `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:data-loss` `issue-rating: 🦞 diamond lobster` 💬1

### 🔒 Closed Issues
- [#234351](https://github.com/openclaw/openclaw/issues/234351) Undo in a queued message's edit field drops the person you mentioned
- [#234189](https://github.com/openclaw/openclaw/issues/234189) [Bug]: On Linux without systemd, `openclaw update --dry-run` fails while a foreground Gateway is running, although the real update succeeds
- [#233819](https://github.com/openclaw/openclaw/issues/233819) [Bug]: Overflow-recovery retry reuses pre-compaction history for non-replay-safe attempts; successful compaction is followed by terminal "Auto-compaction failed" (2026.12.21)
- [#234307](https://github.com/openclaw/openclaw/issues/234307) [Bug]: Control UI can drop /new with text while chat history refreshes
- [#195898](https://github.com/openclaw/openclaw/issues/195898) [Bug]: Cron previous-run lookup throws for leap-day schedules (e.g. `0 0 29 2 *`), breaking catch-up and missed-run detection

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 22d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 276,712 · **Open issues:** 59,336 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261227T064431Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261227T064431Z-v1.1.1) — Hermes Agent canary canary.20261227T064431Z-v1.1.1

### ✅ Merged PRs
- [#176082](https://github.com/NousResearch/hermes-agent/pull/176082) plugin-catalog: bump agent-galaxy to 0.1.3
- [#176105](https://github.com/NousResearch/hermes-agent/pull/176105) fix(plugin-catalog): update 0xarchive sign-in command and pin
- [#176150](https://github.com/NousResearch/hermes-agent/pull/176150) feat(plugin-catalog): add compatify
- [#177647](https://github.com/NousResearch/hermes-agent/pull/177647) feat(catalog): add ArabyBot, SkillGuard and LLM Wiki Inspector
- [#169415](https://github.com/NousResearch/hermes-agent/pull/169415) fix(desktop): clarify answers and "Always allow" are no longer silently lost after a reconnect
- [#177646](https://github.com/NousResearch/hermes-agent/pull/177646) fix(desktop): a finished answer no longer gets replaced by the tool step before it when you return to a chat
- [#176314](https://github.com/NousResearch/hermes-agent/pull/176314) plugin-catalog: bump worknext to 0.1.1
- [#175867](https://github.com/NousResearch/hermes-agent/pull/175867) feat(plugin-catalog): update whiteboard to 0.1.12
- [#175866](https://github.com/NousResearch/hermes-agent/pull/175866) feat(plugin-catalog): update data to 0.1.10
- [#177192](https://github.com/NousResearch/hermes-agent/pull/177192) chore(catalog): update hermes-attention to v1.6.0

### 🐛 New Issues
- [#177656](https://github.com/NousResearch/hermes-agent/issues/177656) [Feature]: clean process listing for the hermes processes
- [#177650](https://github.com/NousResearch/hermes-agent/issues/177650) Bot Chat delivery: session_bot._deliver re-reads every settled receipt in runtime/bot_live_delivery/ on each delivery
- [#177638](https://github.com/NousResearch/hermes-agent/issues/177638) [Bug][Mobile iOS]: File path in inline code is missing from agent reply; Webapp shows it `type/bug` `P3`
- [#177636](https://github.com/NousResearch/hermes-agent/issues/177636) [Bug]: Telegram: second of two quick messages stays queued while the first turn blocks on clarify, so the agent asks for what the user already sent `type/bug` `comp/gateway` `platform/telegram` `P2` 💬1

### 🔒 Closed Issues
- [#177154](https://github.com/NousResearch/hermes-agent/issues/177154) [Bug]: Desktop silently dismisses “Always allow” when approval.respond returns already_resolved
- [#169095](https://github.com/NousResearch/hermes-agent/issues/169095) [Bug][Desktop]: clicking "Confirm and Continue" on a clarify card can silently drop the answer — card shows submitted state while the lock request is never sent, turn later reports timed_out/unanswere
- [#168519](https://github.com/NousResearch/hermes-agent/issues/168519) [Bug]: Desktop drops a settled reply at turn completion when a mid-turn compaction renumbered its row (guard checks only rowId <= page max)
- [#170860](https://github.com/NousResearch/hermes-agent/issues/170860) [Bug]: Rendered chat messages silently vanish mid-session after a background-review interrupt or WS reconnect — only an app restart brings them back
- [#168199](https://github.com/NousResearch/hermes-agent/issues/168199) [Bug]: Desktop drops an assistant message's rendered text when its clarify request times out (content still in state.db)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,928 · **Open issues:** 1,076 · **Last push:** 6h ago

### ✅ Merged PRs
- [#13433](https://github.com/zeroclaw-labs/zeroclaw/pull/13433) docs(runtime): propose the scoped listener lifecycle boundary
- [#13736](https://github.com/zeroclaw-labs/zeroclaw/pull/13736) fix(channels/whatsapp-web): persist inbound documents and inject markers
- [#13748](https://github.com/zeroclaw-labs/zeroclaw/pull/13748) test(quickstart): build the editor test on macOS
- [#13741](https://github.com/zeroclaw-labs/zeroclaw/pull/13741) fix(web): use one refresh button in the chat usage panel
- [#13759](https://github.com/zeroclaw-labs/zeroclaw/pull/13759) fix(channels/dingtalk): forward the text of richText messages
- [#13758](https://github.com/zeroclaw-labs/zeroclaw/pull/13758) fix(cost): distinguish missing cache-read counts from reported zero in the ledger
- [#13757](https://github.com/zeroclaw-labs/zeroclaw/pull/13757) fix(providers/transcription): send local_whisper language hint
- [#13755](https://github.com/zeroclaw-labs/zeroclaw/pull/13755) fix(channels/slack): decode &amp;, &lt; and &gt; in inbound message text
- [#13721](https://github.com/zeroclaw-labs/zeroclaw/pull/13721) fix(channels): stop typing when a message task is aborted
- [#13753](https://github.com/zeroclaw-labs/zeroclaw/pull/13753) fix(channels/matrix): strip rich-reply fallback from inbound body

### 🐛 New Issues
- [#13794](https://github.com/zeroclaw-labs/zeroclaw/issues/13794) [Feature]: Show unbound cron_result events as a dashboard notification `enhancement`
- [#13791](https://github.com/zeroclaw-labs/zeroclaw/issues/13791) [Bug]: Matrix replies lose legitimate leading Markdown blockquotes `bug` `channel:matrix`
- [#13788](https://github.com/zeroclaw-labs/zeroclaw/issues/13788) [Feature]: Document model-specific output budgets for a GreenPT custom endpoint
- [#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786) [Bug]: Skills are silently dropped when the max_system_promp_chars budget (64000 by default) is exceeded which happens always if all tools are enabled `bug` 💬1
- [#13779](https://github.com/zeroclaw-labs/zeroclaw/issues/13779) [Bug]: llama.cpp, vLLM, LM Studio and custom entries still cut a local model off at 120 s when `timeout_secs` is unset `bug` `provider` 💬1

### 🔒 Closed Issues
- [#9198](https://github.com/zeroclaw-labs/zeroclaw/issues/9198) [Bug]: Discord typing indicator remains stuck after dashboard daemon reload

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,726 · **Open issues:** 1,570 · **Last push:** 48d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,041 · **Open issues:** 124 · **Last push:** 2d ago

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 29d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 55d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 64d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 83d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 91d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 93d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 103d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 111d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 113d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 121d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [Recursive Self Improvement is a huge threat……to Anthropic and OpenAI](https://reddit.com/r/LocalLLaMA/comments/1yuktf1/recursive_self_improvement_is_a_huge_threatto/) ↑1004
- [New California law may force HuggingFace to delete certain image, video, or audio models](https://reddit.com/r/LocalLLaMA/comments/1yuka58/new_california_law_may_force_huggingface_to/) ↑962
- [Welp... happened to me, Claude has been subtly building censorship rules into my phone app project.](https://reddit.com/r/LocalLLaMA/comments/1yul0nl/welp_happened_to_me_claude_has_been_subtly/) ↑750
- [How can one of the best Muse Glimmer 1.5 quants only be 10gb in size? What kind of dark magic is that?](https://reddit.com/r/LocalLLaMA/comments/1yusp8m/how_can_one_of_the_best_muse_glimmer_15_quants/) ↑643
- [Asus server motherboard ditches onboard PCIe slots entirely for copper cables — AMD EPYC 'Venice' server uses MCIO and MXIO to route 192 PCIe 6.0 lanes instead](https://reddit.com/r/LocalLLaMA/comments/1yuystp/asus_server_motherboard_ditches_onboard_pcie/) ↑209

### r/singularity — top 5 new
- [GPT-Ada built this rally car scene in Blender, down to the way reflections shift as the driver turns their head](https://reddit.com/r/singularity/comments/1yq7ymd/gptada_built_this_rally_car_scene_in_blender_down/) ↑6533
- [Anthropic engineer claims its models should be allowed to kill people and become a part of the ruling class in Twitter tirade](https://reddit.com/r/singularity/comments/1yuu165/anthropic_engineer_claims_its_models_should_be/) ↑1323
- [xQc vibe codes a virtual studio office building for the AI agents working on his games](https://reddit.com/r/singularity/comments/1yutlg6/xqc_vibe_codes_a_virtual_studio_office_building/) ↑1065
- [A new House bill says downloading DeepSeek or Qwen should work the same as opening a bank account. This is essentially a pure compliance moat around closed US API models and nothing else.](https://reddit.com/r/singularity/comments/1yuou87/a_new_house_bill_says_downloading_deepseek_or/) ↑694
- [SpaceX trashed Python and rewrote its entire stack in C++; they now expect to train the 3.6T-parameter Grok model in just 20 days, instead of taking more than 6 months](https://reddit.com/r/singularity/comments/1yv62el/spacex_trashed_python_and_rewrote_its_entire/) ↑436

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [agent-pocket-money: a small local wallet for your OpenClaw agent, with limits you name in chat (open source)](https://reddit.com/r/openclaw/comments/1yuklbi/agentpocketmoney_a_small_local_wallet_for_your/) ↑15
- [Connecting OpenClaw Windows Companion through Cloudflare Tunnel & Access (x64 and ARM64)](https://reddit.com/r/openclaw/comments/1yv1bvl/connecting_openclaw_windows_companion_through/) ↑0
- [You all love a team of agents, but what's the point?](https://reddit.com/r/openclaw/comments/1yuyr2n/you_all_love_a_team_of_agents_but_whats_the_point/) ↑0

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
