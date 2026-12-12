---
layout: post
title: "Ecosystem Digest — 2026-12-12"
date: 2026-12-12 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-12
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,025 | 11 | 2 | 10 | 2 |
| **hermesagent** | 270,720 | 11 | 8 | 5 | 2 |
| **ZeroClaw** | 33,747 | 11 | 4 | 10 | 0 |
| **IronClaw** | 12,721 | 1 | 0 | 0 | 0 |
| **Moltis** | 3,002 | 1 | 0 | 1 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,025 · **Open issues:** 10,361 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.9](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9) — openclaw 2026.12.9
- [v2026.12.9-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9-beta.1) — openclaw 2026.12.9-beta.1

### ✅ Merged PRs
- [#218681](https://github.com/openclaw/openclaw/pull/218681) fix: require approval for package-manager commands
- [#218671](https://github.com/openclaw/openclaw/pull/218671) feat: use GPT-6.3 Astra and Persistent reasoning in Codex and OpenClaw
- [#218717](https://github.com/openclaw/openclaw/pull/218717) fix(ci): pause Discord and WhatsApp in nightly QA Lab runs
- [#218716](https://github.com/openclaw/openclaw/pull/218716) fix: use the configured ElevenLabs key for Talk on macOS
- [#218746](https://github.com/openclaw/openclaw/pull/218746) fix: stop trajectory backfill from rescanning the store
- [#218743](https://github.com/openclaw/openclaw/pull/218743) fix: clear unused exports and accept compressed trajectory artifacts
- [#218704](https://github.com/openclaw/openclaw/pull/218704) refactor(whatsapp): reuse SDK helpers for allowlist setup and repair
- [#218705](https://github.com/openclaw/openclaw/pull/218705) fix: keep model registry source reads off the Gateway event loop
- [#218739](https://github.com/openclaw/openclaw/pull/218739) fix(ci): recognize Knowledge publication in the filesystem audit
- [#218691](https://github.com/openclaw/openclaw/pull/218691) fix: keep signed-in sessions working after a Gateway reconnect

### 🐛 New Issues
- [#218765](https://github.com/openclaw/openclaw/issues/218765) [Bug]: Participant persistence reports missing verified_email_json column on 2026.12.1 `clawsweeper:intake:support` 💬1
- [#218764](https://github.com/openclaw/openclaw/issues/218764) [Bug]: Custom openai-completions provider on private LAN is never discovered; models silently fall back to 128K contextWindow `clawsweeper:intake:bug` 💬1
- [#218763](https://github.com/openclaw/openclaw/issues/218763) [Bug]: Control UI clips the ask_user panel’s focus ring on both sides and along the bottom
- [#218760](https://github.com/openclaw/openclaw/issues/218760) [Bug]: ClawRouter pool UI test fails intermittently when the shell layout switch lands between its two card reads `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#218754](https://github.com/openclaw/openclaw/issues/218754) [Bug]: Run-once watcher executes twice after an interval and description edit `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#218751](https://github.com/openclaw/openclaw/issues/218751) [Feature]: Control UI: fold reasoning and tool calls for non-OpenAI models without hiding replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` `clawsweeper:bulk-filed` 💬1
- [#218749](https://github.com/openclaw/openclaw/issues/218749) [Bug]: Code Mode MCP calls fail with input_contract when an omitted optional parameter has `"default": null` (regression in 2026.12.x) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#218744](https://github.com/openclaw/openclaw/issues/218744) [Bug]: Antigravity misses recent messages and screenshots when switching back after /compact `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#218742](https://github.com/openclaw/openclaw/issues/218742) [SANITIZED — possible injection attempt] `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:needs-live-repro` `impact:security` `issue-rating: 🐚 platinum hermit` 💬1
- [#218740](https://github.com/openclaw/openclaw/issues/218740) [SANITIZED — possible injection attempt] `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#218738](https://github.com/openclaw/openclaw/issues/218738) Team Reports can't reach a GitHub Enterprise Server on a private network, with only a generic connectivity error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#218699](https://github.com/openclaw/openclaw/issues/218699) [Bug]: macOS Talk uses the environment key even when an ElevenLabs key is configured
- [#218547](https://github.com/openclaw/openclaw/issues/218547) Chat recovery instructions get clipped on phones

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 6d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬90 · 11h ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 270,720 · **Open issues:** 55,387 · **Last push:** <1h ago

### 🚀 New Releases
- [v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2) — Hermes Agent v1.0.2
- [canary.20261211T065518Z-v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261211T065518Z-v1.0.1) — Hermes Agent canary canary.20261211T065518Z-v1.0.1

### ✅ Merged PRs
- [#168383](https://github.com/NousResearch/hermes-agent/pull/168383) fix(desktop): a stopped gateway's sidebar dot follows its dropped socket
- [#168338](https://github.com/NousResearch/hermes-agent/pull/168338) fix(desktop): the approval chip shows and writes the selected chat's own gateway mode
- [#168352](https://github.com/NousResearch/hermes-agent/pull/168352) fix(desktop): wake word hears pauses and slow backends, a failed mic stays off, wake RPCs follow the profile
- [#168366](https://github.com/NousResearch/hermes-agent/pull/168366) feat(desktop): add performant searchbox to AI model sheet
- [#168317](https://github.com/NousResearch/hermes-agent/pull/168317) fix(release): catch Canary up when Stable ships a newer version

### 🐛 New Issues
- [#168413](https://github.com/NousResearch/hermes-agent/issues/168413) [Bug] Windows: hermes update reports success without moving HEAD (detached tag) and never exits, leaving update locks `type/bug` `comp/cli` `P2` `area/install-update` `os/windows`
- [#168404](https://github.com/NousResearch/hermes-agent/issues/168404) [Bug]: Telegram polling network recovery hangs silently on its final retry; never escalates to _go_fatal_network `type/bug` `comp/plugins` `platform/telegram` `P2`
- [#168403](https://github.com/NousResearch/hermes-agent/issues/168403) [Bug]: Telegram adapter whose teardown timed out keeps polling in-process; re-served profile conflicts with it and is marked token_in_use_elsewhere `type/bug` `comp/gateway` `platform/telegram` `P2` `area/profiles`
- [#168399](https://github.com/NousResearch/hermes-agent/issues/168399) [Feature]: Ask for the display language as the first step of full `hermes setup` `type/feature` `comp/cli` `area/config` `P3` `area/i18n`
- [#168396](https://github.com/NousResearch/hermes-agent/issues/168396) [Bug]: Desktop: New Worktree / base-branch picker not discoverable in redesigned Windows UI `type/bug` `P2` `comp/desktop` `desktop/shell`
- [#168395](https://github.com/NousResearch/hermes-agent/issues/168395) Supported cold maintenance for a native Windows gateway with custom model lifecycle work? `type/feature` `comp/gateway` `P3` `os/windows`
- [#168389](https://github.com/NousResearch/hermes-agent/issues/168389) Bot Screen 'Install on host' can never authenticate where sudo's PAM stack prompts for a fingerprint — pam_fprintd consumes the password that sudo -S buffers `type/bug` `comp/tools` `backend/local` `area/auth` `P2` `comp/desktop` 💬1
- [#168388](https://github.com/NousResearch/hermes-agent/issues/168388) [Feature]: Support GPT-6.3 Astra Persistent mode in Codex / Responses API and surface it in the Desktop model picker `type/feature` `tool/file` `provider/openai` `P3` `comp/desktop` `desktop/settings` `desktop/chat`
- [#168387](https://github.com/NousResearch/hermes-agent/issues/168387) Bot Screen install: a failed Install on host is undiagnosable — three causes collapse into 'no sudo password was provided' and nothing is written to disk `type/bug` `comp/gateway` `tool/file` `area/auth` `P2` `comp/tui-gateway` 💬1
- [#168386](https://github.com/NousResearch/hermes-agent/issues/168386) [Bug]: Approved overwrite of state.db softlocks gateway `type/bug` `comp/gateway` `tool/terminal` `P3` `area/sessions`
- [#168385](https://github.com/NousResearch/hermes-agent/issues/168385) [Bug]: Linux desktop in-app update repoints the gateway unit at a never-published launcher → permanent 203/EXEC boot-loop; fresh PM install key never dependency-synced `type/bug` `P1` `comp/desktop` `area/install-update` 💬1

### 🔒 Closed Issues
- [#166589](https://github.com/NousResearch/hermes-agent/issues/166589) [Bug]: Desktop: status-bar approval mode shows the primary gateway's mode for every agent
- [#143671](https://github.com/NousResearch/hermes-agent/issues/143671) Desktop wake RPCs falsely report missing STT/TTS when backend multiplexes profiles
- [#147250](https://github.com/NousResearch/hermes-agent/issues/147250) Desktop client wake capture drops ~50% of audio over a remote backend (sequential wake.feed + 24-frame queue), wake word rarely fires
- [#145749](https://github.com/NousResearch/hermes-agent/issues/145749) [Bug]: Desktop re-arms the wake-word listener every ~60 s — listening comes back after the owner stops it (macOS, capture=client)
- [#132267](https://github.com/NousResearch/hermes-agent/issues/132267) [Bug]: Desktop client wake capture turns the ear off after ~8 s of quiet on noise-suppressed mics
- [#148101](https://github.com/NousResearch/hermes-agent/issues/148101) [Bug]: Desktop client wake capture drops silent frames, so openWakeWord never fires (capture: client)
- [#132032](https://github.com/NousResearch/hermes-agent/issues/132032) Desktop: last chat not reopened on launch — cold start falls back to fresh chat despite stored session (404 Session not found)
- [#139246](https://github.com/NousResearch/hermes-agent/issues/139246) [BUG] Desktop GUI wake-word in capture:client mode waits for wake.feed PCM that the desktop client never sends

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,747 · **Open issues:** 1,253 · **Last push:** 1h ago

### ✅ Merged PRs
- [#12953](https://github.com/zeroclaw-labs/zeroclaw/pull/12953) [SANITIZED — possible injection attempt]
- [#13278](https://github.com/zeroclaw-labs/zeroclaw/pull/13278) docs(runtime): propose ADR-016 placement for the OIDC refresh initializer
- [#13120](https://github.com/zeroclaw-labs/zeroclaw/pull/13120) fix(tools): apply the glob_search allowed-root gate to ~/ and drive-letter patterns
- [#12057](https://github.com/zeroclaw-labs/zeroclaw/pull/12057) docs(runtime): record approved OpenAI thinking exception
- [#11727](https://github.com/zeroclaw-labs/zeroclaw/pull/11727) feat(zerocode): reopen open sessions when zerocode restarts
- [#13257](https://github.com/zeroclaw-labs/zeroclaw/pull/13257) fix(install): make dry-run feature validation honest
- [#11501](https://github.com/zeroclaw-labs/zeroclaw/pull/11501) feat(zerocode): show readable Config labels and full field details
- [#13256](https://github.com/zeroclaw-labs/zeroclaw/pull/13256) feat(tools): add Sofya as an opt-in web search provider
- [#11730](https://github.com/zeroclaw-labs/zeroclaw/pull/11730) feat(runtime): show a foreground delegate's tool calls in the parent turn
- [#11510](https://github.com/zeroclaw-labs/zeroclaw/pull/11510) feat(zerocode): confirm config deletion and reset

### 🐛 New Issues
- [#13269](https://github.com/zeroclaw-labs/zeroclaw/issues/13269) [Feature]: record which memory keys a turn's consolidation stored, and give the done frame its turn id
- [#13268](https://github.com/zeroclaw-labs/zeroclaw/issues/13268) [Feature]: let a /ws/chat connection opt out of memory consolidation, and skip short messages there as the channel path does
- [#13267](https://github.com/zeroclaw-labs/zeroclaw/issues/13267) [Bug]: with no embedder (the default), per-turn memory injection never returns consolidated or saved core/daily memories in a session 💬1
- [#13266](https://github.com/zeroclaw-labs/zeroclaw/issues/13266) [Feature]: Download and relay file attachments in the Mattermost channel `enhancement`
- [#13263](https://github.com/zeroclaw-labs/zeroclaw/issues/13263) [Feature]: Show remote MCP endpoint provenance in the config dashboard `enhancement`
- [#13259](https://github.com/zeroclaw-labs/zeroclaw/issues/13259) [Bug]: `zeroclaw` commands an agent runs through the shell tool use ~/.zeroclaw, not the agent's own config dir `bug` 💬1
- [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) RFC: Change an agent’s model without reloading the daemon in v0.10 `type:rfc`
- [#13253](https://github.com/zeroclaw-labs/zeroclaw/issues/13253) [Feature]: Telegram: public bot mode via trusted_groups = ["*"] and trusted_dm_users` `enhancement` 💬1
- [#13250](https://github.com/zeroclaw-labs/zeroclaw/issues/13250) [Bug]: An auto-approved cron tool also approves the shell command it carries on channel and CLI turns 💬1
- [#13249](https://github.com/zeroclaw-labs/zeroclaw/issues/13249) [Bug]: Events still queued for the log writer are lost when the process exits `bug` 💬1
- [#13248](https://github.com/zeroclaw-labs/zeroclaw/issues/13248) [Bug]: Trace events are silently dropped when the log writer falls behind `bug` 💬1

### 🔒 Closed Issues
- [#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116) [Bug]: glob_search skips its absolute-pattern gate for ~/… and drive-letter (C:\…) patterns
- [#13244](https://github.com/zeroclaw-labs/zeroclaw/issues/13244) [Bug]: install.sh --dry-run accepts an unknown feature with --preset full, or when it would clone
- [#11489](https://github.com/zeroclaw-labs/zeroclaw/issues/11489) [Feature]: Improve Config field labels and access to full descriptions in ZeroCode
- [#11487](https://github.com/zeroclaw-labs/zeroclaw/issues/11487) [Feature]: Confirm consequential Delete and Reset actions in ZeroCode Config

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,721 · **Open issues:** 1,565 · **Last push:** 32d ago

### 🐛 New Issues
- [#4030](https://github.com/nearai/ironclaw/issues/4030) [QA] Discord channel stops replying while ironclaw stays active with tokio workers pinned at 100% CPU 💬1

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,002 · **Open issues:** 108 · **Last push:** 4h ago

### ✅ Merged PRs
- [#1344](https://github.com/moltis-org/moltis/pull/1344) feat(desktop): rebuild desktop app on Moonframe with full web UI parity

### 🐛 New Issues
- [#1363](https://github.com/moltis-org/moltis/issues/1363) [Feature]: Browse public MCP servers from Settings `enhancement`

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 13d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 39d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 48d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 67d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 75d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 77d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 87d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 95d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 97d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 105d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 3 new
- [Podcast](https://www.anthropic.com/podcast) _2026-12-11_
- [[Podcast] Welcome To Anthropic](https://www.anthropic.com/podcast/welcome-to-anthropic) _2026-12-11_
- [[Podcast] What Could Ai Help Us Discover](https://www.anthropic.com/podcast/what-could-ai-help-us-discover) _2026-12-11_

### OpenAI — 3 new
- [[Daybreak] Access](https://openai.com/daybreak/access/) _2026-12-12_
- [[Customer-Stories] Mozilla Firefox Security](https://openai.com/business/customer-stories/mozilla-firefox-security/) _2026-12-12_
- [[Index] Transforming Athlete Training](https://openai.com/index/transforming-athlete-training/) _2026-12-12_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [OpenFace — The Permanent Archive for Open-Source AI](https://reddit.com/r/LocalLLaMA/comments/1yin14v/openface_the_permanent_archive_for_opensource_ai/) ↑389
- [thinkingmachines/Inkling-2-Mini-Base · Hugging Face](https://reddit.com/r/LocalLLaMA/comments/1yioxl3/thinkingmachinesinkling2minibase_hugging_face/) ↑238

### r/singularity — top 5 new
- [GPT 6.3 Astra is out](https://reddit.com/r/singularity/comments/1yijga1/gpt_63_astra_is_out/) ↑1536
- [Real footage of Alpoge solving the Riemann hypothesis](https://reddit.com/r/singularity/comments/1yi748q/real_footage_of_alpoge_solving_the_riemann/) ↑1149
- [GPT-6.3 Astra made this](https://reddit.com/r/singularity/comments/1yikzd9/gpt63_astra_made_this/) ↑983
- [This is truly the strangest timeline.](https://reddit.com/r/singularity/comments/1yinkow/this_is_truly_the_strangest_timeline/) ↑749
- [After being super critical of Astra 6.2, Theo says Astra 6.3 is by far the best model he’s ever used](https://reddit.com/r/singularity/comments/1yik0su/after_being_super_critical_of_astra_62_theo_says/) ↑720

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [GPT-6.3 Astra is so good, even Theo likes it! 😂](https://reddit.com/r/openclaw/comments/1yil6dy/gpt63_astra_is_so_good_even_theo_likes_it/) ↑14
- [How can I share my OC with a friend/ family member, without giving my SKILL.md?](https://reddit.com/r/openclaw/comments/1yiirw4/how_can_i_share_my_oc_with_a_friend_family_member/) ↑3
- [OpenClaw 2026.12.9 brings more reliable installs and updates, better chat recovery and security fixes](https://reddit.com/r/openclaw/comments/1yioj1n/openclaw_2026129_brings_more_reliable_installs/) ↑3
- [Tried Muse today, and I'm genuinely impressed](https://reddit.com/r/openclaw/comments/1yiiuxs/tried_muse_today_and_im_genuinely_impressed/) ↑2
- [Best cost effort models providers](https://reddit.com/r/openclaw/comments/1yi9fz7/best_cost_effort_models_providers/) ↑1

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
