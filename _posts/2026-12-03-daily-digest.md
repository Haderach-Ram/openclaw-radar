---
layout: post
title: "Ecosystem Digest — 2026-12-03"
date: 2026-12-03 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-03
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,586 | 6 | 5 | 10 | 2 |
| **hermesagent** | 267,824 | 15 | 1 | 7 | 1 |
| **ZeroClaw** | 33,668 | 6 | 4 | 10 | 0 |
| **IronClaw** | 12,718 | 0 | 0 | 0 | 0 |
| **Moltis** | 2,994 | 1 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,586 · **Open issues:** 9,614 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1) — openclaw 2026.12.1
- [v2026.12.1-beta.4](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.4) — openclaw 2026.12.1-beta.4

### ✅ Merged PRs
- [#210973](https://github.com/openclaw/openclaw/pull/210973) fix: tell the agent who a WhatsApp group message mentions
- [#211142](https://github.com/openclaw/openclaw/pull/211142) docs: keep contributor skills focused on what to do now
- [#211144](https://github.com/openclaw/openclaw/pull/211144) chore(ui): refresh control ui locales
- [#211082](https://github.com/openclaw/openclaw/pull/211082) fix: finish turning on Skill Workshop when the Gateway is busy
- [#210927](https://github.com/openclaw/openclaw/pull/210927) fix: identify the empty search string in native edit retries
- [#210633](https://github.com/openclaw/openclaw/pull/210633) fix: explain why oMLX setup cannot select a chat model
- [#211035](https://github.com/openclaw/openclaw/pull/211035) fix: let a chat paused on provider review be reset
- [#210893](https://github.com/openclaw/openclaw/pull/210893) fix(update): honor the overall timeout during release checks
- [#210863](https://github.com/openclaw/openclaw/pull/210863) feat(models): resolve Tool Search defaults from model profiles
- [#211126](https://github.com/openclaw/openclaw/pull/211126) fix: keep chat drafts intact when repairing broken skill links

### 🐛 New Issues
- [#211146](https://github.com/openclaw/openclaw/issues/211146) [Feature]: Add native memory-wiki entity upserts `clawsweeper:intake:feature` 💬1
- [#211135](https://github.com/openclaw/openclaw/issues/211135) [Bug]: Session-row preview shows literal tool-call markup from an unsuccessful text-only finalizer `P2` `clawsweeper:needs-live-repro` `impact:session-state` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬1
- [#211132](https://github.com/openclaw/openclaw/issues/211132) Doctor lint still writes a full private SQLite copy per complete diagnostic run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211120](https://github.com/openclaw/openclaw/issues/211120) [Bug]: Stop does not end the model loop, and a run starts with continuation=restart without a gateway restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦐 gold shrimp` 💬1
- [#211116](https://github.com/openclaw/openclaw/issues/211116) [Bug]: 2026.12.1 budget auto-compaction repeatedly exhausts the transcript worker heap after admission on a long-lived chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` `impact:session-state` `impact:crash-loop` `issue-rating: 🦪 silver shellfish` 💬1
- [#211107](https://github.com/openclaw/openclaw/issues/211107) [Bug]: Knowledge search still returns a hold after the user lifts it `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` 💬1

### 🔒 Closed Issues
- [#122073](https://github.com/openclaw/openclaw/issues/122073) [Bug]: WhatsApp inbound group bodies keep raw @<LID> mention tokens — never resolved to a participant identity, and no structured mentions[] exists, though the channel's own LID→PN store and the outbo
- [#211058](https://github.com/openclaw/openclaw/issues/211058) [Bug]: Turning on Skill Workshop can fail while another plugin or config operation is running
- [#210617](https://github.com/openclaw/openclaw/issues/210617) [Bug]: oMLX setup says no chat models were found when it cannot read the model catalog
- [#210847](https://github.com/openclaw/openclaw/issues/210847) [Bug]: Control UI: provider-review thread mismatch leaves session stuck paused after update
- [#210471](https://github.com/openclaw/openclaw/issues/210471) [Bug]: Gateway returns HTTP 200 with too few dimensions for native Ollama embeddings

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬108 · 1h ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬87 · 8d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 267,824 · **Open issues:** 54,044 · **Last push:** <1h ago

### 🚀 New Releases
- [v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6) — Hermes Agent v0.23.6

### ✅ Merged PRs
- [#163180](https://github.com/NousResearch/hermes-agent/pull/163180) fix(desktop): keep folded sidebar chats in place and bound unread lift by age
- [#163191](https://github.com/NousResearch/hermes-agent/pull/163191) perf(bundles): pack pure-Python SDKs into .hpkg and trim PortableGit Tcl/Tk
- [#163237](https://github.com/NousResearch/hermes-agent/pull/163237) fix(desktop): keep redesign card and sidebar agent tokens in the navy family
- [#163207](https://github.com/NousResearch/hermes-agent/pull/163207) fix(cron): don't share a route snapshot read without the managed layer
- [#162895](https://github.com/NousResearch/hermes-agent/pull/162895) A Hermes token refresh no longer signs Claude Code out or drops its plan (salvage #157269, #123199)
- [#162894](https://github.com/NousResearch/hermes-agent/pull/162894) A /model switch keeps the credential of the route it lands on (salvage #126534, #154392, #56489, #44521)
- [#162164](https://github.com/NousResearch/hermes-agent/pull/162164) fix(auth): on Windows, reading auth.json during another process's save no longer fails (salvage #100737)

### 🐛 New Issues
- [#163260](https://github.com/NousResearch/hermes-agent/issues/163260) [Feature]: Show distinct states for long-running Discord turns
- [#163259](https://github.com/NousResearch/hermes-agent/issues/163259) [Bug]: MCP login with no oauth.scope requests the server-wide scope list (Gmail MCP: 20 scopes incl. gmail.send), plus two follow-ups to #162898
- [#163256](https://github.com/NousResearch/hermes-agent/issues/163256) Desktop: editing/resending a composer message with an attachment throws "session not found" `type/bug` `P2` `comp/desktop` `area/sessions` `desktop/chat` `comp/tui-gateway` `desktop/files` 💬1
- [#163254](https://github.com/NousResearch/hermes-agent/issues/163254) [Bug]: Desktop repeats one completed reply's native notification and drops the next `type/bug` `P2` `comp/desktop` `desktop/shell`
- [#163249](https://github.com/NousResearch/hermes-agent/issues/163249) Gateway: orphaned _keep_typing task keeps Telegram 'typing…' alive for hours after the turn ends (lost cancellation) `type/bug` `comp/gateway` `platform/telegram` `P3` 💬1
- [#163241](https://github.com/NousResearch/hermes-agent/issues/163241) [Bug]: ACPClient cancels every session/request_permission unconditionally, denying all of a provider CLI's own tools (no hook to answer) `type/bug` `comp/agent` `comp/acp` `tool/file` `P2`
- [#163240](https://github.com/NousResearch/hermes-agent/issues/163240) [Feature]: Suggest delegate_task handoff for oversized prose spillover files `type/feature` `comp/agent` `comp/tools` `tool/delegate` `P3` `area/billing` `area/compression`
- [#163239](https://github.com/NousResearch/hermes-agent/issues/163239) [Feature]: Structured JSON previews and read_file paging for spilled JSON tool results `type/feature` `comp/tools` `tool/file` `tool/code-exec` `P3`
- [#163235](https://github.com/NousResearch/hermes-agent/issues/163235) [Bug]: Desktop REST transport stays wedged ~50 min after a transient webapp-listener stall (pooled keep-alive sockets only drain one per timeout) `type/bug` `tool/mcp` `P2` `comp/desktop` `desktop/connection`
- [#163234](https://github.com/NousResearch/hermes-agent/issues/163234) [Bug]: Desktop (redesign) - in a narrow or split chat, the active tab is squeezed down to one character `type/bug` `P2` `comp/desktop` `desktop/shell` `area/webapp`
- [#163233](https://github.com/NousResearch/hermes-agent/issues/163233) [Bug]: Desktop (redesign) - Library image detail: the selected thumbnail's blue ring is clipped top and bottom `type/bug` `P3` `comp/desktop` `desktop/files` `area/webapp`
- [#163232](https://github.com/NousResearch/hermes-agent/issues/163232) [Bug]: Desktop (redesign) - Agent Settings: the header is clipped at the top, and switches stack under their labels in a narrow panel `type/bug` `P3` `comp/desktop` `desktop/settings`
- [#163231](https://github.com/NousResearch/hermes-agent/issues/163231) [Bug]: Desktop (redesign) - background artwork looks pixelated on 4K displays `type/bug` `P2` `comp/desktop` `comp/portal` `area/webapp`
- [#163230](https://github.com/NousResearch/hermes-agent/issues/163230) [Bug]: Desktop (redesign, Linux/Windows) - in Simple mode the right-panel toggle sits under the window close button and can't be clicked `type/bug` `P2` `comp/desktop` `desktop/chat` `desktop/shell`
- [#163227](https://github.com/NousResearch/hermes-agent/issues/163227) redact_terminal_output: secret-named NAME=value lines leak unless the command is classified as an env dump (/proc/*/environ, docker inspect, systemctl show) `type/security` `comp/agent` `tool/terminal` `backend/local` `area/auth` `P3`

### 🔒 Closed Issues
- [#163238](https://github.com/NousResearch/hermes-agent/issues/163238) terminal tool: notify (anyOf bool|array) always rejected — value arrives as string; heartbeat workaround works

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,668 · **Open issues:** 1,276 · **Last push:** 1h ago

### ✅ Merged PRs
- [#12914](https://github.com/zeroclaw-labs/zeroclaw/pull/12914) chore(deps): bump the rust-minor group with 10 updates
- [#12907](https://github.com/zeroclaw-labs/zeroclaw/pull/12907) ci(comment-hygiene): scan web TypeScript comments
- [#12942](https://github.com/zeroclaw-labs/zeroclaw/pull/12942) fix(config): keep retired channel tables as V3 evidence in unversioned configs
- [#12906](https://github.com/zeroclaw-labs/zeroclaw/pull/12906) ci: gate dead path rules, unused dashboard i18n keys and orphan Rust sources
- [#12905](https://github.com/zeroclaw-labs/zeroclaw/pull/12905) refactor(lint): require reasoned #[expect] in hardware, infra, log, providers and zerorelay
- [#12921](https://github.com/zeroclaw-labs/zeroclaw/pull/12921) fix(runtime): trim peer handles before denying an outbound send
- [#12936](https://github.com/zeroclaw-labs/zeroclaw/pull/12936) fix(deps): update yanked pin-project-lite to 0.2.19
- [#12904](https://github.com/zeroclaw-labs/zeroclaw/pull/12904) fix(runtime): honour memory_recall_limit on the CLI, webhook and channel paths
- [#12800](https://github.com/zeroclaw-labs/zeroclaw/pull/12800) fix(security): enforce SecurityPolicy path checks on MCP tool args
- [#12515](https://github.com/zeroclaw-labs/zeroclaw/pull/12515) fix(web): show the typed prompt and stored times in a reloaded chat

### 🐛 New Issues
- [#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) [Bug]: config migrate keeps both channels and channels_config, and the result fails to load `bug`
- [#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) [Bug]: An empty channel section in a config with no schema_version becomes a broken default alias `bug`
- [#12939](https://github.com/zeroclaw-labs/zeroclaw/issues/12939) [Feature]: Retire the unused gateway voice duplex protocol and VAD trait `enhancement`
- [#12932](https://github.com/zeroclaw-labs/zeroclaw/issues/12932) [Bug]: Config responsiveness test mutates environment inside a multi-thread Tokio runtime
- [#12924](https://github.com/zeroclaw-labs/zeroclaw/issues/12924) [Bug]: Telegram approval card truncates tool arguments to 80 chars with no config knob
- [#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) [Bug]: approval prompts on Slack, Discord, Lark and other channels render model-written arguments as markup

### 🔒 Closed Issues
- [#12941](https://github.com/zeroclaw-labs/zeroclaw/issues/12941) [Bug]: A config with no schema_version is read as V1 when its only V3 evidence is an IRC, Twitch or WATI alias
- [#12889](https://github.com/zeroclaw-labs/zeroclaw/issues/12889) resolve_peer_set doesn't trim `ignore` entries, so a padded wildcard or name doesn't block an outbound send
- [#12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799) [Bug]:  `forbidden_paths` and `workspace_only` do not apply to MCP tool arguments
- [#12638](https://github.com/zeroclaw-labs/zeroclaw/issues/12638) [Bug]: Agent cards show "<$0.01" for an agent that has spent nothing

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,718 · **Open issues:** 1,576 · **Last push:** 23d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 2,994 · **Open issues:** 129 · **Last push:** 40d ago

### 🐛 New Issues
- [#1332](https://github.com/moltis-org/moltis/issues/1332) [Bug]: openai-codex provider sends no prompt_cache_key, prompt cache almost never hits on gpt-6.2 models

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 4d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 30d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 39d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 58d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 66d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 68d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 78d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 86d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 88d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 96d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 2 new
- [[Research] Finding Logic Bugs](https://www.anthropic.com/research/finding-logic-bugs) _2026-12-02_
- [[Research] Wellbeing Ai Use](https://www.anthropic.com/research/wellbeing-ai-use) _2026-12-02_

### OpenAI — 5 new
- [[Customer-Stories] Godaddy](https://openai.com/business/customer-stories/godaddy/) _2026-12-03_
- [[Customer-Stories] Leave A Nest](https://openai.com/business/customer-stories/leave-a-nest/) _2026-12-03_
- [[Security-And-Privacy] Dots Privacy](https://openai.com/security-and-privacy/dots-privacy/) _2026-12-02_
- [[Customers] Mandarinoriental](https://openai.com/ads/customers/mandarinoriental/)
- [[Index] Expanding Our Salesforce Partnership](https://openai.com/index/expanding-our-salesforce-partnership/) _2026-12-02_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [AWS will let you run Claude on-prem so you don't have to trust Anthropic with your data](https://reddit.com/r/LocalLLaMA/comments/1yb76rp/aws_will_let_you_run_claude_onprem_so_you_dont/) ↑442
- [Data point: Moderna says it doesn't trust cloud and is going local](https://reddit.com/r/LocalLLaMA/comments/1ybd6vd/data_point_moderna_says_it_doesnt_trust_cloud_and/) ↑398

### r/singularity — top 5 new
- [It's actually happening lads. It's coming for the wordcels.](https://reddit.com/r/singularity/comments/1yay34u/its_actually_happening_lads_its_coming_for_the/) ↑1281
- [​He wanted Tesla features in his 1994 Jeep, so he had Claude tell him which wires to cut for a week—now ChatGPT starts the engine, checks his gas, rolls down the windows, and puts it into a custom eco](https://reddit.com/r/singularity/comments/1yax62h/he_wanted_tesla_features_in_his_1994_jeep_so_he/) ↑499
- [Neon takes it personally w Claude](https://reddit.com/r/singularity/comments/1ybaxuw/neon_takes_it_personally_w_claude/) ↑498
- [2027 is going to be The Year](https://reddit.com/r/singularity/comments/1yb78p4/2027_is_going_to_be_the_year/) ↑446
- [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](https://reddit.com/r/singularity/comments/1yb6uyx/nsa_advises_immediate_transition_to_postquantum/) ↑373

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [OpenClaw 2026.12.1 brings faster multi-step tasks, faster chats as you connect more apps, and ready-made agents with Templates](https://reddit.com/r/openclaw/comments/1yay2q3/openclaw_2026121_brings_faster_multistep_tasks/) ↑34
- [Gemini OAuth support in new OpenClaw update](https://reddit.com/r/openclaw/comments/1ybak7v/gemini_oauth_support_in_new_openclaw_update/) ↑5
- [How do I get my orchestrator to send requests to other agents as background sessions, or something other than main sessions?](https://reddit.com/r/openclaw/comments/1yb95rb/how_do_i_get_my_orchestrator_to_send_requests_to/) ↑4
- [Sorry for the last-minute change. Logan Kilpatrick’s live ClawCast is moving to Thursday, Dec 3 at noon PT](https://reddit.com/r/openclaw/comments/1yb639u/sorry_for_the_lastminute_change_logan_kilpatricks/) ↑4
- [Problems setting up gmail](https://reddit.com/r/openclaw/comments/1ybah2c/problems_setting_up_gmail/) ↑1

### X — @openclaw
- [The OpenClaw team is landing in Shenzhen 🦞

Claw Hack kicks off Friday (Dec 4) at muShenzhen, and ClawCon runs Sunday af](https://x.com/openclaw/status/2128285589375987916) ↑0 🔁0 · recent
- [Sorry to move today’s ClawCast with Logan Kilpatrick (
@OfficialLoganK
) at the last minute. If you made time for us tod](https://x.com/openclaw/status/2128191132995875265) ↑0 🔁0 · recent
- [Building OpenClaw with OpenClaw!](https://x.com/openclaw/status/2128157009082196478) ↑0 🔁0 · recent
- [What would you ask Logan Kilpatrick (
@OfficialLoganK
)?

Join us on The ClawCast today at 11:30 a.m. PT and ask Logan i](https://x.com/openclaw/status/2128152712961540509) ↑0 🔁0 · recent
- [We’re sorry for the last-minute change, especially if you set aside time to join us today. Our ClawCast with Logan Kilpa](https://x.com/openclaw/status/2128191558872953195) ↑0 🔁0 · recent


### X — @steipete
- ["Imagine how much more powerful these calls for regulation would be if they came jointly from Anthropic, OpenAI, and Goo](https://x.com/steipete/status/2127986497282580686) ↑0 🔁0 · recent
- ["Imagine what computing would look like if every software manufacturer possessed an unrestricted veto over independent c](https://x.com/steipete/status/2127983650272919662) ↑0 🔁0 · recent
- [I love how codex still talks about "handwritten code" 😅](https://x.com/steipete/status/2127976238937784585) ↑0 🔁0 · recent
---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
