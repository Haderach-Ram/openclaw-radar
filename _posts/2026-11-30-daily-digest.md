---
layout: post
title: "Ecosystem Digest — 2026-11-30"
date: 2026-11-30 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-11-30
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,444 | 9 | 1 | 10 | 2 |
| **hermesagent** | 267,023 | 9 | 10 | 4 | 2 |
| **ZeroClaw** | 33,654 | 3 | 1 | 10 | 0 |
| **IronClaw** | 12,718 | 0 | 0 | 0 | 0 |
| **Moltis** | 2,991 | 1 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,444 · **Open issues:** 9,454 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.11.12](https://github.com/openclaw/openclaw/releases/tag/v2026.11.12) — openclaw 2026.11.12
- [v2026.12.1-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.2) — openclaw 2026.12.1-beta.2

### ✅ Merged PRs
- [#208220](https://github.com/openclaw/openclaw/pull/208220) test(gateway): remove unused approval request default
- [#208717](https://github.com/openclaw/openclaw/pull/208717) fix(test): expect the selected agent in Quick Chat sends
- [#208711](https://github.com/openclaw/openclaw/pull/208711) fix: test guest dictation in a session the guest owns
- [#208014](https://github.com/openclaw/openclaw/pull/208014) fix: show agent names when choosing a terminal session
- [#208454](https://github.com/openclaw/openclaw/pull/208454) fix: let Logbook pause capture while analysis is pending
- [#208050](https://github.com/openclaw/openclaw/pull/208050) fix: show the assigned agent name on dashboard cards
- [#208043](https://github.com/openclaw/openclaw/pull/208043) fix: show the creator’s name in the Settings agent picker
- [#208027](https://github.com/openclaw/openclaw/pull/208027) fix: show agent names in Current work
- [#207996](https://github.com/openclaw/openclaw/pull/207996) fix: show tool names when choosing which plugin tools to allow
- [#208442](https://github.com/openclaw/openclaw/pull/208442) fix: name the WhatsApp account before logging it out

### 🐛 New Issues
- [#208718](https://github.com/openclaw/openclaw/issues/208718) [Bug]: Each channel restart on config hot reload retains ~5 MiB of heap; toggling a channel config eventually OOMs the gateway
- [#208716](https://github.com/openclaw/openclaw/issues/208716) [Bug]: macOS app: ApplicationRelocator re-validates the entire bundle forever when code-signing validation fails `clawsweeper:intake:bug` 💬1
- [#208715](https://github.com/openclaw/openclaw/issues/208715) [Bug]: macOS app: menu-bar critter icon animation keeps main thread in status-item layout (CPU spikes, credential owner stalls) `clawsweeper:intake:bug` 💬1
- [#208709](https://github.com/openclaw/openclaw/issues/208709) [Bug]: A run that requires a subscription account tells the sender to sign in again when the model route needs an API key `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#208707](https://github.com/openclaw/openclaw/issues/208707) [Bug]: macOS app update to 2026.11.10 shows "client credentials need recovery" while bundled CLI rejects retired hooks.allowPromptInjection `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `P0` `issue-rating: 🦞 diamond lobster` `impact:ux-release-blocker` 💬1
- [#208705](https://github.com/openclaw/openclaw/issues/208705) [Feature]: DeepSeek provider does not declare webFetchProviders — web_fetch cannot use DeepSeek /v1/tools/fetch `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬2
- [#208689](https://github.com/openclaw/openclaw/issues/208689) [Bug]: DeepSeek Responses loses reasoning_text on stateless tool continuation in 2026.11.12 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#208686](https://github.com/openclaw/openclaw/issues/208686) 2026.11.12: session permanently fails with AsyncWorkScopeClosedError after a scheduler job's work scope is drained `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `impact:message-loss` `issue-rating: 🦐 gold shrimp` 💬1
- [#208678](https://github.com/openclaw/openclaw/issues/208678) [Bug]: 64-tool catalog advisory counts the whole searchable catalog under Code Mode / Tool Search `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1

### 🔒 Closed Issues
- [#208690](https://github.com/openclaw/openclaw/issues/208690) [Bug]: Cron isolated run: announce fallback re-sends a message the agent already sent with the message tool (user receives the same message twice)

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬100 · 3h ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬87 · 5d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 267,023 · **Open issues:** 54,621 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261129T161541Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261129T161541Z-v0.23.5) — Hermes Agent canary canary.20261129T161541Z-v0.23.5
- [canary.20261129T064533Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261129T064533Z-v0.23.5) — Hermes Agent canary canary.20261129T064533Z-v0.23.5

### ✅ Merged PRs
- [#161601](https://github.com/NousResearch/hermes-agent/pull/161601) Catalog: Claude subscription plugin 0.5.0 — several logins per profile
- [#161398](https://github.com/NousResearch/hermes-agent/pull/161398) feat(plugins): host side-thread plugins (/btw --explore) on the published plugin API
- [#161439](https://github.com/NousResearch/hermes-agent/pull/161439) fix(deps): pywinpty 3.1.2, so a Windows terminal no longer opens with its output already cut off
- [#161419](https://github.com/NousResearch/hermes-agent/pull/161419) feat(credential-pool): one profile can hold several logins for an agent-CLI provider (Claude subscription plugin)

### 🐛 New Issues
- [#161666](https://github.com/NousResearch/hermes-agent/issues/161666) Desktop: model label renders MTP builds as "Mtp" (add to VENDOR_CASING) `type/bug` `tool/file` `P3` `comp/desktop`
- [#161658](https://github.com/NousResearch/hermes-agent/issues/161658) [Feature]: Allow option for read-only Docker bind mounts to preserve normal sandbox approval behavior `type/feature` `comp/tools` `tool/terminal` `backend/docker` `area/config` `P3`
- [#161657](https://github.com/NousResearch/hermes-agent/issues/161657) [Feature]: Chat completions: distinguish client chats, follow compression, and omit resent inline images `type/feature` `comp/gateway` `P2` `area/sessions` `area/compression`
- [#161655](https://github.com/NousResearch/hermes-agent/issues/161655) [Feature]: revus Faggart house `P3`
- [#161650](https://github.com/NousResearch/hermes-agent/issues/161650) Windows: terminal wrapper fails at line 68 with `unexpected EOF` (exit_code forced to 2; write_file reports bytes_written: 0) `type/bug` `comp/tools` `tool/terminal` `tool/file` `backend/local` `P2` `os/windows`
- [#161646](https://github.com/NousResearch/hermes-agent/issues/161646) platform_toolsets: webapp sessions resolve the shared "cli" key — no separate surface pin `type/feature` `comp/tools` `area/config` `P3` `area/webapp`
- [#161642](https://github.com/NousResearch/hermes-agent/issues/161642) Desktop/Studio: no way to declare reasoning-effort options for a self-hosted model, and the unknown-metadata fallback omits "off" `type/feature` `area/config` `P3` `comp/desktop` `desktop/settings` `desktop/chat` `area/webapp`
- [#161636](https://github.com/NousResearch/hermes-agent/issues/161636) [Bug]: Windows desktop freezes the whole OS on launch after updating to main@64a0dbbced (non-ASCII profile; regression vs v0.23.2, both on Electron 44.10.2) `type/bug` `P2` `comp/desktop` `os/windows` `desktop/shell` 💬1
- [#161635](https://github.com/NousResearch/hermes-agent/issues/161635) [Feature] Portuguese (pt-BR) support for Desktop/Web Panel `type/feature` `P3` `comp/dashboard` `area/i18n` `area/webapp`

### 🔒 Closed Issues
- [#161664](https://github.com/NousResearch/hermes-agent/issues/161664) gateway: async bot_roster calls sync relay_operation -> fsync on the event loop; watchdog exits 75 under disk pressure
- [#161660](https://github.com/NousResearch/hermes-agent/issues/161660) Desktop chat: add reply/quote to a specific message (threaded context)
- [#156361](https://github.com/NousResearch/hermes-agent/issues/156361) feat(fallback): support per-entry for_models glob selector in fallback_providers across startup and mid-turn failover
- [#141659](https://github.com/NousResearch/hermes-agent/issues/141659) The API-call log line does not say which pooled credential served the call
- [#141660](https://github.com/NousResearch/hermes-agent/issues/141660) "Fallback activated" does not say why
- [#155933](https://github.com/NousResearch/hermes-agent/issues/155933) fix(desktop): preserve multi-column layout and focused chat column when creating a session from a sidebar folder
- [#156363](https://github.com/NousResearch/hermes-agent/issues/156363) fix(desktop): prevent duplicate replies across boundary-cut reasoning folds and off-page in-flight journals
- [#158252](https://github.com/NousResearch/hermes-agent/issues/158252) Enforce same-family fallback bounds when fallback_providers entries omit for_models
- [#157223](https://github.com/NousResearch/hermes-agent/issues/157223) feat(gateway,updater,desktop): add gateway.client_only mode so remote-primary Desktop hosts skip local gateway auto-spawn and update resume
- [#158254](https://github.com/NousResearch/hermes-agent/issues/158254) [Feature]: Structured outline auto-formatting in Desktop chat composer (Tab, Shift-Tab, Shift-Enter)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,654 · **Open issues:** 1,305 · **Last push:** 1h ago

### ✅ Merged PRs
- [#12805](https://github.com/zeroclaw-labs/zeroclaw/pull/12805) feat(oidc): redeem refresh grants through a versioned state machine (#12707 slice 2b)
- [#12028](https://github.com/zeroclaw-labs/zeroclaw/pull/12028) test(session): cover multiline Unicode JSONL framing
- [#12811](https://github.com/zeroclaw-labs/zeroclaw/pull/12811) fix(deps): patch curve25519-dalek for RUSTSEC-2026-0620
- [#12804](https://github.com/zeroclaw-labs/zeroclaw/pull/12804) fix(auth): implement OpenAI Codex deviceauth device-code login flow
- [#12795](https://github.com/zeroclaw-labs/zeroclaw/pull/12795) fix(channels): read Telegram/QQ attachments via cap-std handle and enforce Slack block_actions allowlist
- [#12788](https://github.com/zeroclaw-labs/zeroclaw/pull/12788) fix(docker): enable gateway pairing by default in container images and docs
- [#12790](https://github.com/zeroclaw-labs/zeroclaw/pull/12790) fix(providers): harden auth-profiles/kilocli, fix compatible proxy key & SSE decoding, and improve OpenAI wire handling
- [#12443](https://github.com/zeroclaw-labs/zeroclaw/pull/12443) chore(channels)!: move IRC and Twitch out of the binary into registry plugins
- [#12717](https://github.com/zeroclaw-labs/zeroclaw/pull/12717) feat(oidc): hold, seal and store refresh grants in the certificate ledger (#12707 slices 2–3)
- [#12716](https://github.com/zeroclaw-labs/zeroclaw/pull/12716) feat(oidc): add refresh and revocation requests to enrollment (#12707 slice 1)

### 🐛 New Issues
- [#12810](https://github.com/zeroclaw-labs/zeroclaw/issues/12810) [Bug]: cron `delivery.to` accepts any recipient, so a job can message an address outside the agent's peer groups
- [#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802) [Bug]: Status and dashboard report the per-agent memory selector instead of the effective backend `bug`
- [#12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799) [Bug]:  `forbidden_paths` and `workspace_only` do not apply to MCP tool arguments `bug` 💬1

### 🔒 Closed Issues
- [#12719](https://github.com/zeroclaw-labs/zeroclaw/issues/12719) test(tunnel): start_forwarder_rechecks_the_process_after_the_probe fails on macOS runners (200 ms timing window)

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,718 · **Open issues:** 1,576 · **Last push:** 20d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 2,991 · **Open issues:** 128 · **Last push:** 37d ago

### 🐛 New Issues
- [#1331](https://github.com/moltis-org/moltis/issues/1331) 19 ElevenLabs default voice IDs in ascii-video inputs.md expire December 31, 2026

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 1d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 27d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 36d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 55d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 63d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 65d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 75d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 83d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 85d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 93d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 5 new
- [GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims](https://reddit.com/r/LocalLLaMA/comments/1y7fupb/gguf_llm_models_with_hidden_malware_on_hugging/) ↑1015
- [This PCIe 5.0 Expansion Card Turns A Single x16 Slot Into Four GPU Connections, Opening Up New Possibilities For Local AI Rigs](https://reddit.com/r/LocalLLaMA/comments/1y8bk3b/this_pcie_50_expansion_card_turns_a_single_x16/) ↑468
- [Qwat's happening? Qwhy the qwait?](https://reddit.com/r/LocalLLaMA/comments/1y8ifrq/qwats_happening_qwhy_the_qwait/) ↑404
- [Hugging Face disables five poisoned models but a copy stayed on Ollama](https://reddit.com/r/LocalLLaMA/comments/1y8939x/hugging_face_disables_five_poisoned_models_but_a/) ↑345
- [Looped Qwen3.8-27B: Retrofitting Recurrent Depth onto a Frozen Open Model](https://reddit.com/r/LocalLLaMA/comments/1y8t2wh/looped_qwen3827b_retrofitting_recurrent_depth/) ↑143

### r/singularity — top 5 new
- [Demis Hassabis reposted this, lmao.](https://reddit.com/r/singularity/comments/1y8aq67/demis_hassabis_reposted_this_lmao/) ↑2353
- [Anthropic has likely made a major breakthrough in theoretical cryptanalysis](https://reddit.com/r/singularity/comments/1y8ogeu/anthropic_has_likely_made_a_major_breakthrough_in/) ↑1084
- [A top mathematician confirms OpenAI just cracked 4 famous unsolved math problems in a single week, including a decades-old "Holy Grail" behind global logistics and airline scheduling](https://reddit.com/r/singularity/comments/1y8ij65/a_top_mathematician_confirms_openai_just_cracked/) ↑729
- [First came the rumors that AI cracked RSA. Now Anthropic engineer Steve Weis has shared a new panel of 21 cryptographers with its first statement on the way](https://reddit.com/r/singularity/comments/1y8dedc/first_came_the_rumors_that_ai_cracked_rsa_now/) ↑690
- [Google DeepMind chief Kavukcuoglu says the recent leap in AI capabilities comes from recursive self-improvement](https://reddit.com/r/singularity/comments/1y8pqh5/google_deepmind_chief_kavukcuoglu_says_the_recent/) ↑426

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Customized / modded my OpenClaw](https://reddit.com/r/openclaw/comments/1y8d7sp/customized_modded_my_openclaw/) ↑21
- [OpenClaw 2026.11.11 and 2026.11.12 patch releases are out](https://reddit.com/r/openclaw/comments/1y8szmo/openclaw_20261111_and_20261112_patch_releases_are/) ↑5
- [Help me understand openclaw?](https://reddit.com/r/openclaw/comments/1y8n2ld/help_me_understand_openclaw/) ↑1

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
