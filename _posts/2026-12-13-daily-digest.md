---
layout: post
title: "Ecosystem Digest — 2026-12-13"
date: 2026-12-13 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-13
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,076 | 9 | 6 | 10 | 3 |
| **hermesagent** | 271,153 | 15 | 5 | 8 | 3 |
| **ZeroClaw** | 33,757 | 5 | 1 | 2 | 0 |
| **IronClaw** | 12,721 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,003 | 0 | 0 | 1 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,076 · **Open issues:** 10,638 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.12-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12-beta.2) — openclaw 2026.12.12-beta.2
- [v2026.12.10](https://github.com/openclaw/openclaw/releases/tag/v2026.12.10) — openclaw 2026.12.10
- [v2026.12.12-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12-beta.1) — openclaw 2026.12.12-beta.1

### ✅ Merged PRs
- [#219882](https://github.com/openclaw/openclaw/pull/219882) refactor: share setup across simple completion tests
- [#219059](https://github.com/openclaw/openclaw/pull/219059) improve(ios): reduce the work of following a reply in a long chat
- [#219878](https://github.com/openclaw/openclaw/pull/219878) refactor: simplify QA Lab CLI suite fixtures
- [#219044](https://github.com/openclaw/openclaw/pull/219044) fix(ios): hold the current reply in place when older messages load
- [#219876](https://github.com/openclaw/openclaw/pull/219876) refactor: reuse Talk handlers in browser defaults tests
- [#218983](https://github.com/openclaw/openclaw/pull/218983) fix: let a chat receive messages again when its history index has a gap
- [#219875](https://github.com/openclaw/openclaw/pull/219875) refactor: use real media helpers in ACP reply tests
- [#219032](https://github.com/openclaw/openclaw/pull/219032) improve(ios): calculate spacing only for requested chat rows
- [#219014](https://github.com/openclaw/openclaw/pull/219014) improve(ios): finish direct replies without regrouping earlier messages
- [#207090](https://github.com/openclaw/openclaw/pull/207090) fix(agents): CLI backend runs never report the serving model while they work

### 🐛 New Issues
- [#219899](https://github.com/openclaw/openclaw/issues/219899) iOS chat makes it hard to compare photos in a message
- [#219898](https://github.com/openclaw/openclaw/issues/219898) cron receipts record ok/succeeded for runs the runner terminated as non_deliverable_terminal_turn (empty assistant turn, stopReason=toolUse)
- [#219897](https://github.com/openclaw/openclaw/issues/219897) iOS keeps Stop visible while typing a follow-up that cannot be sent yet `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#219893](https://github.com/openclaw/openclaw/issues/219893) CLI tests miss incorrect documentation link destinations in search and help `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` 💬1
- [#219890](https://github.com/openclaw/openclaw/issues/219890) iOS: The notice above a restored draft repeats where the text went and gets cut off `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `maturity:stable` `impact:ux-friction` 💬1
- [#219885](https://github.com/openclaw/openclaw/issues/219885) iOS: tapping a failed message status retries it immediately `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#219881](https://github.com/openclaw/openclaw/issues/219881) Inspect cloud workspace conflicts in iOS chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#219879](https://github.com/openclaw/openclaw/issues/219879) [Bug]: Feishu DM: deep_research start fails with “This operation requires a current authenticated profile” for an explicit command owner `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` 💬1
- [#219868](https://github.com/openclaw/openclaw/issues/219868) Simplify CLI session recovery and reply handling `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1

### 🔒 Closed Issues
- [#219560](https://github.com/openclaw/openclaw/issues/219560) iOS following the latest question repeatedly collects every chat row ID
- [#219557](https://github.com/openclaw/openclaw/issues/219557) iOS chat loses the current line when older messages change how a reply is grouped
- [#218556](https://github.com/openclaw/openclaw/issues/218556) [Bug]: One missing active-events row dead-letters every message to a channel; reconciler never repairs it (still on 2026.12.7)
- [#219556](https://github.com/openclaw/openclaw/issues/219556) iOS chat calculates spacing for every row on each list update
- [#219554](https://github.com/openclaw/openclaw/issues/219554) iOS finishing a direct reply regroups the entire conversation
- [#206980](https://github.com/openclaw/openclaw/issues/206980) [Bug]: CLI backend runs never report the serving model while they work (no lifecycle model phase, activeModel stays null)

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 7d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬92 · 7h ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 271,153 · **Open issues:** 55,571 · **Last push:** <1h ago

### 🚀 New Releases
- [v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3) — Hermes Agent v1.0.3
- [canary.20261212T203744Z-v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261212T203744Z-v1.0.3) — Hermes Agent canary canary.20261212T203744Z-v1.0.3
- [canary.20261212T065149Z-v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261212T065149Z-v1.0.2) — Hermes Agent canary canary.20261212T065149Z-v1.0.2

### ✅ Merged PRs
- [#168990](https://github.com/NousResearch/hermes-agent/pull/168990) fix(voice): GPT-Live runs on gpt-live-1.1 on both the API key and the ChatGPT sign-in
- [#168981](https://github.com/NousResearch/hermes-agent/pull/168981) fix(pm): a worker dead before its request is written fails as the transport
- [#168957](https://github.com/NousResearch/hermes-agent/pull/168957) fix(voice): a GPT-Live hand-off it promises but never opens still reaches Hermes
- [#168938](https://github.com/NousResearch/hermes-agent/pull/168938) fix(voice): Gemini Live says Hermes' whole answer, not just its last sentence
- [#168934](https://github.com/NousResearch/hermes-agent/pull/168934) test(e2e): check the exact ACP version at release tags
- [#168930](https://github.com/NousResearch/hermes-agent/pull/168930) test(desktop): follow the compact menu while Hermes Market loads
- [#168928](https://github.com/NousResearch/hermes-agent/pull/168928) test(webapp): verify sign-out before revisiting the protected page
- [#168913](https://github.com/NousResearch/hermes-agent/pull/168913) fix(voice): Gemini Live stops failing its own repeated request; GPT-Live and Gemini Live go quiet when you talk over them

### 🐛 New Issues
- [#168997](https://github.com/NousResearch/hermes-agent/issues/168997) [Bug]: interrupted `hermes update` (Linux, 2217-commit catch-up): 5 s dependency-follow-up timeout leaves no receipt, standalone idle-exit gateways never come back, and the "did not restart" warning n `type/bug` `comp/cli` `comp/gateway` `P2` `area/install-update` `area/profiles`
- [#168993](https://github.com/NousResearch/hermes-agent/issues/168993) computer_use tool not exposed in desktop chat with remote agent (device="user") `type/bug` `comp/tools` `P3`
- [#168988](https://github.com/NousResearch/hermes-agent/issues/168988) [Bug] Webapp typing is janky in long sessions: ~130 ms of full-document style recalculation per keystroke `type/perf` `tool/browser` `P2` `comp/dashboard` `area/webapp`
- [#168987](https://github.com/NousResearch/hermes-agent/issues/168987) [Bug]: Cache eviction (`release_clients` / `session_execution`) does not cancel active `background_review`, causing concurrent-turn Relay skips and closed shared OpenAI client collisions `type/bug` `comp/agent` `comp/gateway` `provider/openai` `P2`
- [#168985](https://github.com/NousResearch/hermes-agent/issues/168985) [Bug]: `pre_verify` (`verify_hook_continue`) drops the intercepted answer and `MEDIA:` attachments on the follow-up reply `type/bug` `comp/agent` `P2`
- [#168984](https://github.com/NousResearch/hermes-agent/issues/168984) [Bug]: hermes-desktop-unexpected-model-route-bug-report `type/bug` `area/config` `P3` `comp/desktop` `area/sessions` `desktop/sessions`
- [#168980](https://github.com/NousResearch/hermes-agent/issues/168980) [Bug]: a cron job accepts a delivery target it cannot reach, and only finds out when it fires `type/bug` `comp/tools` `comp/cron` `platform/telegram` `P3`
- [#168978](https://github.com/NousResearch/hermes-agent/issues/168978) [macOS] Hermes preview and web_extract tools cannot access local LAN devices — missing NSLocalNetworkUsageDescription `type/bug` `tool/browser` `tool/web` `P3` `comp/desktop` `os/macos`
- [#168975](https://github.com/NousResearch/hermes-agent/issues/168975) [Bug] tool-gate logs cannot attribute a stall: anonymous <lambda> gates and a silent slow gate `type/bug` `comp/tools` `tool/file` `tool/mcp` `P3` `area/sessions` 💬1
- [#168973](https://github.com/NousResearch/hermes-agent/issues/168973) [Feature]: Desktop: Add an option to display automated tool and one-shot sessions in the agent sidebar `type/feature` `area/config` `P3` `comp/desktop` `area/sessions` `desktop/sessions`
- [#168972](https://github.com/NousResearch/hermes-agent/issues/168972) a2a adapter: reply write crashes on the caller's closed socket after the task was already persisted `type/bug` `comp/plugins` `P2`
- [#168971](https://github.com/NousResearch/hermes-agent/issues/168971) [Feature]: optional description field for cron jobs, especially no_agent script jobs `type/feature` `comp/cron` `P3`
- [#168970](https://github.com/NousResearch/hermes-agent/issues/168970) [Feature]: per-session toolset restriction for `hermes chat -q` one-shot runs (parity with cron enabled_toolsets) `type/feature` `comp/cli` `P2`
- [#168969](https://github.com/NousResearch/hermes-agent/issues/168969) session_search: exclude_session_ids capped at 20 entries — insufficient to isolate long benchmark/eval runs `type/bug` `P2` `comp/tui-gateway`
- [#168968](https://github.com/NousResearch/hermes-agent/issues/168968) skill_manage: `file_path` silently dropped from operations — reference-file edits retarget SKILL.md `type/bug` `comp/tools` `tool/file` `tool/skills` `P2`

### 🔒 Closed Issues
- [#168986](https://github.com/NousResearch/hermes-agent/issues/168986) [Bug]: Desktop preview tile crashes with Electron `<webview>` pre-`dom-ready` error on `loadURL` / `reloadIgnoringCache`
- [#168967](https://github.com/NousResearch/hermes-agent/issues/168967) memory tool: `patch` operations lose their `content` field — replacement text never reaches the op
- [#141967](https://github.com/NousResearch/hermes-agent/issues/141967) fix(gateway): recover_local_sessions restores every local receipt at boot, so ended and never-used sessions stay live forever
- [#168949](https://github.com/NousResearch/hermes-agent/issues/168949) [Feature]: add the option to delete or rename agent sections
- [#66986](https://github.com/NousResearch/hermes-agent/issues/66986) Desktop App: user messages disappear from screen after assistant response

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,757 · **Open issues:** 1,271 · **Last push:** 5h ago

### ✅ Merged PRs
- [#13302](https://github.com/zeroclaw-labs/zeroclaw/pull/13302) chore(release): bump version to v0.9.1
- [#13280](https://github.com/zeroclaw-labs/zeroclaw/pull/13280) test(cron): pin timestamp and timezone behavior before migration

### 🐛 New Issues
- [#13301](https://github.com/zeroclaw-labs/zeroclaw/issues/13301) Let the model pass an optional `objective` to the Keenable search provider
- [#13287](https://github.com/zeroclaw-labs/zeroclaw/issues/13287) [Feature]: Opt-in masking of personal identity numbers in requests to model providers
- [#13284](https://github.com/zeroclaw-labs/zeroclaw/issues/13284) [Feature]: Poll a channel plugin when one of its HTTP requests is answered `enhancement`
- [#13269](https://github.com/zeroclaw-labs/zeroclaw/issues/13269) [Feature]: record which memory keys a turn's consolidation stored, and give the done frame its turn id 💬1
- [#13268](https://github.com/zeroclaw-labs/zeroclaw/issues/13268) [Feature]: let a /ws/chat connection opt out of memory consolidation, and skip short messages there as the channel path does `enhancement` 💬1

### 🔒 Closed Issues
- [#9779](https://github.com/zeroclaw-labs/zeroclaw/issues/9779) [sop] sops_dir: documented default is not honoured by the daemon, so SOPs silently never load

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,721 · **Open issues:** 1,565 · **Last push:** 33d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,003 · **Open issues:** 131 · **Last push:** 3h ago

### ✅ Merged PRs
- [#1387](https://github.com/moltis-org/moltis/pull/1387) feat: integrate Moltis v2 desktop, guests, relay, mobile sessions and deployment

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 14d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 40d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 49d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 68d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 76d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 78d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 88d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 96d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 98d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 106d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [Qwen4: You can use a higher quant engram table](https://reddit.com/r/LocalLLaMA/comments/1yjbkpv/qwen4_you_can_use_a_higher_quant_engram_table/) ↑343
- [Someone finally figured out how to make NVLINK bridges. Heck yeah.](https://reddit.com/r/LocalLLaMA/comments/1yja32n/someone_finally_figured_out_how_to_make_nvlink/) ↑228

### r/singularity — top 2 new
- [Terence Tao, the world's greatest living mathematician, says humanity is no longer the center of the intellectual universe](https://reddit.com/r/singularity/comments/1yje6i8/terence_tao_the_worlds_greatest_living/) ↑1502
- [GPT 6.3 Astra figures out what the use⁠⁠⁠r was typing even though their h⁠ands were partially blocked, no keyboard visible](https://reddit.com/r/singularity/comments/1yjf9oq/gpt_63_astra_figures_out_what_the_user_was_typing/) ↑916

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [OpenClaw 2026.12.10 fixes GPT-6.3 Astra chats with a ChatGPT subscription](https://reddit.com/r/openclaw/comments/1yixauv/openclaw_20261210_fixes_gpt63_astra_chats_with_a/) ↑21
- [How do long-term OpenClaw users manage their growing main session? I've spent three weekends trying to figure this out.](https://reddit.com/r/openclaw/comments/1yj97jc/how_do_longterm_openclaw_users_manage_their/) ↑10
- [We brought our robot lamp to ClawCon. Here's how OpenClaw plugs into it](https://reddit.com/r/openclaw/comments/1yi0zsh/we_brought_our_robot_lamp_to_clawcon_heres_how/) ↑2
- [Feedback on Tiny PC & Intended Use Case](https://reddit.com/r/openclaw/comments/1yj7nqj/feedback_on_tiny_pc_intended_use_case/) ↑1
- [When your agent compacts or starts a new session, what does it forget that actually hurts?](https://reddit.com/r/openclaw/comments/1yiotid/when_your_agent_compacts_or_starts_a_new_session/) ↑1

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
