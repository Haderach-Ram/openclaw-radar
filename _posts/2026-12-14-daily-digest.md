---
layout: post
title: "Ecosystem Digest — 2026-12-14"
date: 2026-12-14 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-14
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 396,129 | 10 | 6 | 10 | 0 |
| **hermesagent** | 271,701 | 14 | 3 | 10 | 1 |
| **ZeroClaw** | 33,764 | 4 | 1 | 4 | 1 |
| **IronClaw** | 12,722 | 0 | 0 | 0 | 0 |
| **Moltis** | 3,006 | 0 | 0 | 2 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 396,129 · **Open issues:** 10,716 · **Last push:** <1h ago

### ✅ Merged PRs
- [#222021](https://github.com/openclaw/openclaw/pull/222021) chore: drop explanatory source comments from recent fixes
- [#219244](https://github.com/openclaw/openclaw/pull/219244) fix: deliver deferred webhooks at the next paced check
- [#221613](https://github.com/openclaw/openclaw/pull/221613) refactor: streamline embedded reply delivery and recovery
- [#218087](https://github.com/openclaw/openclaw/pull/218087) fix: explain why SQLite page reclamation cannot run
- [#221906](https://github.com/openclaw/openclaw/pull/221906) fix: keep stalled lease renewals from blocking other SQLite writes indefinitely
- [#221972](https://github.com/openclaw/openclaw/pull/221972) fix: stop early retries when a server wait exceeds the retry limit
- [#211036](https://github.com/openclaw/openclaw/pull/211036) fix: let Fedora Atomic users install the bundled runtime from the Linux app
- [#217611](https://github.com/openclaw/openclaw/pull/217611) fix(state): update rolls back on PostgreSQL when agent schemas declare memory.vector
- [#221761](https://github.com/openclaw/openclaw/pull/221761) fix(sessions): reject unrepresentable --agent ids instead of falling back to main
- [#152131](https://github.com/openclaw/openclaw/pull/152131) fix(acp): let discard-close proceed past owner-repair verdicts

### 🐛 New Issues
- [#222045](https://github.com/openclaw/openclaw/issues/222045) [Feature]: Receive MCP Events over push streams in the mcp-events plugin `clawsweeper:intake:feature` 💬1
- [#222043](https://github.com/openclaw/openclaw/issues/222043) [Bug]: Git pruning during project session startup can leave an unregistered worktree `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#222039](https://github.com/openclaw/openclaw/issues/222039) [Bug]: Uninstalling only a workspace deletes the project’s local Gateway state and sessions `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:data-loss` `P0` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#222032](https://github.com/openclaw/openclaw/issues/222032) OC Path JSONL tests duplicate the edit used to check line endings `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#222031](https://github.com/openclaw/openclaw/issues/222031) [Docs Bug]: msteams typingIndicator, File Transfer denyPaths/maxBytes, and talk.voice / sessions.github.action RPCs are undocumented `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` 💬1
- [#222030](https://github.com/openclaw/openclaw/issues/222030) [Feature]: make the web_search output character budget configurable `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#222029](https://github.com/openclaw/openclaw/issues/222029) [Bug]: Retrying uninstall --state deletes the agent workspaces the first run preserved `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:data-loss` `P0` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#222026](https://github.com/openclaw/openclaw/issues/222026) Windows 11 RedirectionGuard crashes release launcher and update slot readers on NTFS junction `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬1
- [#222019](https://github.com/openclaw/openclaw/issues/222019) [Bug]: Changing a setting can send an unexpected restart notice to chat `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#222016](https://github.com/openclaw/openclaw/issues/222016) openclaw update hangs until timeout and exits 0 after a rolled-back trial when Gateway stays unreachable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `issue-rating: 🦞 diamond lobster` `impact:other` `maturity:stable` 💬1

### 🔒 Closed Issues
- [#219227](https://github.com/openclaw/openclaw/issues/219227) Deferred webhook skips the next paced check and waits until tomorrow
- [#217312](https://github.com/openclaw/openclaw/issues/217312) [Bug]: Cold transcript maintenance reports a failed pass when SQLite page reclamation is unavailable
- [#210716](https://github.com/openclaw/openclaw/issues/210716) [Bug]: Linux AppImage: "Install bundled OpenClaw" fails with "Runtime directory is unavailable or redirected: /home" when /home is a symlink (Fedora Atomic)
- [#217338](https://github.com/openclaw/openclaw/issues/217338) [Bug]: 2026.12.6 and 2026.12.7 updates roll back (exit 78): PostgreSQL port verification rejects agent schemas missing memory_index_chunks_vec
- [#221760](https://github.com/openclaw/openclaw/issues/221760) [Bug]: sessions cleanup --agent with non-ASCII or invalid id silently deletes main agent sessions and transcripts
- [#219389](https://github.com/openclaw/openclaw/issues/219389) Apple Watch hides earlier /btw answers when Chat is reopened

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 8d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬92 · 1d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 271,701 · **Open issues:** 55,950 · **Last push:** <1h ago

### 🚀 New Releases
- [canary.20261213T065224Z-v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261213T065224Z-v1.0.3) — Hermes Agent canary canary.20261213T065224Z-v1.0.3

### ✅ Merged PRs
- [#169389](https://github.com/NousResearch/hermes-agent/pull/169389) fix(desktop): guard preview webview controls and loads before attach
- [#169576](https://github.com/NousResearch/hermes-agent/pull/169576) test(install-e2e): v1.0.3 signed-package update legs pass as known by reopening Hermes from Start
- [#169575](https://github.com/NousResearch/hermes-agent/pull/169575) fix(skills): skill_view always loads the whole skill, like hermes -s
- [#169465](https://github.com/NousResearch/hermes-agent/pull/169465) fix(desktop): opening a long chat no longer snaps a reader who scrolls up back to the bottom
- [#169535](https://github.com/NousResearch/hermes-agent/pull/169535) feat(desktop): show folded chat counts and direct Load more after expanding an agent
- [#169475](https://github.com/NousResearch/hermes-agent/pull/169475) fix(desktop): mouse Back steps sessions in the order they were used
- [#161350](https://github.com/NousResearch/hermes-agent/pull/161350) fix(desktop): exclude live pin backfill from archived palette results
- [#169461](https://github.com/NousResearch/hermes-agent/pull/169461) fix(delegation): avoid spilling replies when siblings leave headroom unused
- [#167829](https://github.com/NousResearch/hermes-agent/pull/167829) fix(desktop): treat a Hermes Cloud-served Webapp's own bots as managed in Bot Screen
- [#169185](https://github.com/NousResearch/hermes-agent/pull/169185) perf(gateway): run latency-critical authority storage on the store's own pool

### 🐛 New Issues
- [#169580](https://github.com/NousResearch/hermes-agent/issues/169580) [Bug]: Desktop voice settings appear in search but lack a discoverable entry in main Settings `type/bug` `tool/tts` `P2` `comp/desktop` `desktop/settings`
- [#169579](https://github.com/NousResearch/hermes-agent/issues/169579) [Bug]: Desktop: clicking a sidebar chat already open in a tab shows "Couldn't open this chat — same ID is already open" instead of fronting the tab (two gateways) `type/bug` `P2` `comp/desktop` `desktop/sessions` `area/webapp`
- [#169573](https://github.com/NousResearch/hermes-agent/issues/169573) Worker placement fails only inside hermes-gateway.service — systemd-run --user --scope probe succeeds in every other context, so the embedded kanban dispatcher defers all spawns `type/bug` `comp/gateway` `comp/plugins` `P2` 💬1
- [#169572](https://github.com/NousResearch/hermes-agent/issues/169572) Child final-turn reasoning-only empties replay 3x then silent cross-host fallback — one-shot reasoning-off continuation (turn_truncation) is never consulted `type/perf` `comp/agent` `tool/delegate` `P2` `area/local-models` 💬1
- [#169571](https://github.com/NousResearch/hermes-agent/issues/169571) delegate_task: free-form object tool properties are grammar-constrained to {} on llama.cpp — output_schema becomes un-emittable `type/bug` `comp/tools` `tool/delegate` `P2` `area/local-models`
- [#169569](https://github.com/NousResearch/hermes-agent/issues/169569) [Bug]: Gateway dash normalization changes strings inside JSON slash arguments `type/bug` `comp/gateway` `P2`
- [#169568](https://github.com/NousResearch/hermes-agent/issues/169568) [SANITIZED — possible injection attempt] `type/bug` `comp/gateway` `P3` `area/compression`
- [#169567](https://github.com/NousResearch/hermes-agent/issues/169567) [Bug]: Atomic skill batch fails when two valid skill locators collide in its snapshot directory `type/bug` `comp/tools` `tool/skills` `P2`
- [#169566](https://github.com/NousResearch/hermes-agent/issues/169566) [Bug]: PM sync stops recovering at the fourth distinct stale wheel cache entry `type/bug` `P2` `area/install-update`
- [#169564](https://github.com/NousResearch/hermes-agent/issues/169564) [Bug]: `hermes-agent:latest` (e9dd9c02a654) hangs at s6 preinit in OCI/LXC container — dashboard never starts `type/bug` `P2` `area/install-update`
- [#169559](https://github.com/NousResearch/hermes-agent/issues/169559) [Bug]: A routing peer write with user_id=None erases a session's proven owner stamp, and the row upsert never fills it back — the /resume owner guard then fails closed `type/bug` `comp/gateway` `platform/webhook` `P2` `area/sessions`
- [#169557](https://github.com/NousResearch/hermes-agent/issues/169557) [Bug]: dashboard-auth-basic logs the raw configured basic-auth username on every registration burst `type/security` `comp/plugins` `area/auth` `P3` `comp/dashboard`
- [#169556](https://github.com/NousResearch/hermes-agent/issues/169556) [Bug]: Kanban notifier wake-retry livelock — a notify+wake subscription on a chat whose local receipt can never exist rewinds the event cursor every 5 s, forever `type/bug` `comp/gateway` `P2` `area/sessions`
- [#169551](https://github.com/NousResearch/hermes-agent/issues/169551) [Bug]: twin credential-pool entries sharing one key defeat sole-credential cooldown — transient 429 benches pool for 1h, new sessions die instantly `type/bug` `comp/agent` `area/auth` `P2`

### 🔒 Closed Issues
- [#169482](https://github.com/NousResearch/hermes-agent/issues/169482) [Bug]: Desktop: opening a long chat and scrolling up right away snaps the view back to the bottom
- [#169479](https://github.com/NousResearch/hermes-agent/issues/169479) [Bug]: Desktop: one mouse Back press skips the chat you just left and lands on an older or pinned session
- [#168193](https://github.com/NousResearch/hermes-agent/issues/168193) [Bug]: Desktop 1.0: ended-but-not-archived chats unreachable via list, search, or filters

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,764 · **Open issues:** 1,316 · **Last push:** <1h ago

### 🚀 New Releases
- [v0.9.1](https://github.com/zeroclaw-labs/zeroclaw/releases/tag/v0.9.1) — v0.9.1

### ✅ Merged PRs
- [#12174](https://github.com/zeroclaw-labs/zeroclaw/pull/12174) fix(channels): keep Lark markdown chunks on UTF-8 boundaries
- [#13243](https://github.com/zeroclaw-labs/zeroclaw/pull/13243) refactor(runtime): share announcement delivery outside cron
- [#13242](https://github.com/zeroclaw-labs/zeroclaw/pull/13242) refactor(runtime): select CLI capabilities after execution admission
- [#13306](https://github.com/zeroclaw-labs/zeroclaw/pull/13306) fix(ci): bound Android dist builds like other Linux ARM64 legs

### 🐛 New Issues
- [#13345](https://github.com/zeroclaw-labs/zeroclaw/issues/13345) [Feature]: Optional IANA timezone for SOP cron triggers, which are always evaluated in UTC
- [#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) [Bug]: Cross-Platform Build retries reject archives from successful sibling targets
- [#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332) [Bug]: Stable can publish a verification-only release when the notes output is missing
- [#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331) [Bug]: OTP `gated_actions`, emergency-stop `tool-freeze` / `domain-block` and `forbidden_commands` have no effect; the shell path check can be raced `bug`

### 🔒 Closed Issues
- [#12173](https://github.com/zeroclaw-labs/zeroclaw/issues/12173) [Bug]: Lark card chunking panics when a byte budget lands inside a multi-byte character

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,722 · **Open issues:** 1,565 · **Last push:** 34d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 3,006 · **Open issues:** 132 · **Last push:** <1h ago

### ✅ Merged PRs
- [#1389](https://github.com/moltis-org/moltis/pull/1389) feat(desktop): add native onboarding, rich replies and shared chat organization
- [#1390](https://github.com/moltis-org/moltis/pull/1390) feat(ci): publish signed desktop and CLI betas after main passes CI

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 15d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 41d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 50d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 69d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 77d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 79d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 89d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 97d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 99d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 107d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

_No new official content detected in the last 24h._

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/singularity — top 2 new
- [GPT 6.3 Astra + Unreal + Blender + fal, made in 18 hours by @kevin_t_ngo](https://reddit.com/r/singularity/comments/1yjzp22/gpt_63_astra_unreal_blender_fal_made_in_18_hours/) ↑1422
- [GPT-6.3 Astra just skipped human programming languages completely and typed raw machine code byte by byte to build a 1-minute 3D demo with half a million particles per frame and stereo music inside a ](https://reddit.com/r/singularity/comments/1yk5e49/gpt63_astra_just_skipped_human_programming/) ↑721

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [I built open source MCP server that connects OpenClaw to your Apple apps](https://reddit.com/r/openclaw/comments/1yk3o7h/i_built_open_source_mcp_server_that_connects/) ↑7
- [Let OpenClaw publish HTML pages and images to a live link with no signup or API key (GitHub)](https://reddit.com/r/openclaw/comments/1yjs86y/let_openclaw_publish_html_pages_and_images_to_a/) ↑5
- [شركةالتركيب والصيانة الصناعية](https://reddit.com/r/openclaw/comments/1yk4a43/شركةالتركيب_والصيانة_الصناعية/) ↑0

### X — @openclaw
_No tweets found on profile (fetch may have failed)._

### X — @steipete
_No tweets found on profile (fetch may have failed)._

---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
