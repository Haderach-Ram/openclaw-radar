---
layout: post
title: "Ecosystem Digest — 2026-12-08"
date: 2026-12-08 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-08
*Generated 07:46 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,819 | 5 | 6 | 10 | 0 |
| **hermesagent** | 269,042 | 9 | 4 | 10 | 0 |
| **ZeroClaw** | 33,707 | 7 | 0 | 0 | 0 |
| **IronClaw** | 12,722 | 1 | 0 | 0 | 0 |
| **Moltis** | 2,998 | 15 | 8 | 10 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,819 · **Open issues:** 9,776 · **Last push:** <1h ago

### ✅ Merged PRs
- [#215265](https://github.com/openclaw/openclaw/pull/215265) chore(release): close out 2026.12.4 on main
- [#215297](https://github.com/openclaw/openclaw/pull/215297) refactor(linux): codify packaged runtime smoke expectations
- [#215308](https://github.com/openclaw/openclaw/pull/215308) fix: honor sandbox roles for saved command automations
- [#215299](https://github.com/openclaw/openclaw/pull/215299) chore(ui): remove explanatory comments from clipboard copying
- [#215251](https://github.com/openclaw/openclaw/pull/215251) fix: reveal Chat Find matches inside table equations
- [#215313](https://github.com/openclaw/openclaw/pull/215313) chore: remove redundant comments from model usage cost tests
- [#215228](https://github.com/openclaw/openclaw/pull/215228) fix(codex): avoid failure warnings when Codex finishes a reply
- [#215225](https://github.com/openclaw/openclaw/pull/215225) fix(discord): keep slash replies with more than ten attachments
- [#215101](https://github.com/openclaw/openclaw/pull/215101) fix: keep macOS Quick Chat model changes with their conversation after reconnecting
- [#215307](https://github.com/openclaw/openclaw/pull/215307) fix: keep internal attempt markers out of model requests

### 🐛 New Issues
- [#215343](https://github.com/openclaw/openclaw/issues/215343) Shell installer upgrades can fail during Gateway startup maintenance
- [#215334](https://github.com/openclaw/openclaw/issues/215334) Telegram loses the second photo in batched replies from another private chat `clawsweeper:intake:bug` 💬1
- [#215330](https://github.com/openclaw/openclaw/issues/215330) [Bug]: Release validation times out during large SQLite inspection copies (fixed 180s deadline) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` `P0` `issue-rating: 🐚 platinum hermit` `maturity:stable` `impact:ux-release-blocker` 💬1
- [#215325](https://github.com/openclaw/openclaw/issues/215325) Chat messages fail while another session is cloning the same project `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215318](https://github.com/openclaw/openclaw/issues/215318) [Bug]: Windows installer activates a deliberately disabled Gateway task `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1

### 🔒 Closed Issues
- [#215247](https://github.com/openclaw/openclaw/issues/215247) [Bug]: Chat Find leaves equation matches hidden inside table cells
- [#215060](https://github.com/openclaw/openclaw/issues/215060) [Bug]: Codex inference relay logs 'HTTP relay failed stage=response reason=aborted' on every turn when the client closes after response.completed
- [#215212](https://github.com/openclaw/openclaw/issues/215212) Discord slash replies lose their caption and files above 10 attachments
- [#214941](https://github.com/openclaw/openclaw/issues/214941) macOS Quick Chat can change the wrong conversation’s model after reconnecting
- [#215233](https://github.com/openclaw/openclaw/issues/215233) Doctor platform-note tests miss Linux service fixtures
- [#205386](https://github.com/openclaw/openclaw/issues/205386) [Bug]: sessions_search without sessionKey fails with "Session search scope changed while reading" on a busy gateway (2026.11.7)

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 2d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬89 · 4d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 269,042 · **Open issues:** 54,640 · **Last push:** <1h ago

### ✅ Merged PRs
- [#165914](https://github.com/NousResearch/hermes-agent/pull/165914) fix(desktop): make self-drawn window controls clickable in Chats on Windows and align right corner
- [#165854](https://github.com/NousResearch/hermes-agent/pull/165854) fix(webapp): allow absent-origin native clients on plugin websockets
- [#165894](https://github.com/NousResearch/hermes-agent/pull/165894) fix(cron): pass run session_id in live delivery metadata to prevent duplicate push sessions (#165500)
- [#165891](https://github.com/NousResearch/hermes-agent/pull/165891) fix(gateway): offload profile reconcile filesystem I/O off event loop (#165417)
- [#165882](https://github.com/NousResearch/hermes-agent/pull/165882) fix(gateway): resolve image.attach_bytes staging dir via get_hermes_dir (#165780)
- [#165849](https://github.com/NousResearch/hermes-agent/pull/165849) feat(desktop): self-drawn Windows/Linux window controls with full-height right sheets (HADESK-278, HADESK-599)
- [#165872](https://github.com/NousResearch/hermes-agent/pull/165872) fix(desktop): restore three-dot context menu on chat search results (HADESK-608)
- [#165887](https://github.com/NousResearch/hermes-agent/pull/165887) fix(releases): fall back to single-stream GET on truncated ranged parts
- [#165890](https://github.com/NousResearch/hermes-agent/pull/165890) fix(kanban): self-register worker client PID and pause unrecorded started reclaims
- [#165889](https://github.com/NousResearch/hermes-agent/pull/165889) fix(desktop): exclude provisional draft rows from sidebar chat caps

### 🐛 New Issues
- [#165915](https://github.com/NousResearch/hermes-agent/issues/165915) Background CLI children can run indefinitely: no wall-clock or step budget, and the loop detector misses repeated multi-call batches `type/bug` `comp/agent` `tool/terminal` `tool/delegate` `backend/local` `area/config` `P2`
- [#165910](https://github.com/NousResearch/hermes-agent/issues/165910) One-click relay join for self-hosted Hermes: self-provision already works, two pieces are missing `type/feature` `comp/cli` `comp/gateway` `tool/web` `area/auth` `area/config` `P3` `comp/desktop` `desktop/settings` `desktop/shell`
- [#165903](https://github.com/NousResearch/hermes-agent/issues/165903) [Regression] Desktop /goal no longer queues during an active turn after Unified Gateway migration — existing regression tests mock away the rejection `type/bug` `comp/gateway` `P2` 💬1
- [#165898](https://github.com/NousResearch/hermes-agent/issues/165898) Plugin skills registered without description= show a blank entry in <available_skills> `type/bug` `comp/cli` `P2` 💬2
- [#165896](https://github.com/NousResearch/hermes-agent/issues/165896) pm: declare the Playwright Python package as an extra (PM ships its browser, never the package) `type/bug` `comp/tools` `tool/browser` `P2` `area/install-update`
- [#165883](https://github.com/NousResearch/hermes-agent/issues/165883) API server runs: let an opted-in client answer masked sudo/secret prompts `type/security` `comp/gateway` `tool/terminal` `area/auth` `P3`
- [#165880](https://github.com/NousResearch/hermes-agent/issues/165880) [Bug]: Desktop (Deepin/Linux): "Open containing folder" opens the grandparent when portal lacks OpenURI `type/bug` `P3` `comp/desktop` `cause/upstream` `desktop/files`
- [#165877](https://github.com/NousResearch/hermes-agent/issues/165877) [Bug]: Messaging /stop can let the stopped process start another turn `type/bug` `comp/gateway` `P2`
- [#165875](https://github.com/NousResearch/hermes-agent/issues/165875) [Bug]: Desktop long-frame telemetry is attributed to the backend's OS, not the Desktop's `type/bug` `P2` `comp/desktop`

### 🔒 Closed Issues
- [#165223](https://github.com/NousResearch/hermes-agent/issues/165223) [Bug]: Desktop redesign — close button on the AI Model panel does nothing
- [#165500](https://github.com/NousResearch/hermes-agent/issues/165500) [Bug]: agent cron runs show up twice in the session list when delivered through hermes-mobile-push (scheduler passes no run session id)
- [#165780](https://github.com/NousResearch/hermes-agent/issues/165780) [Bug]: Image attachments always fail with invalid_params when legacy image_cache/ is populated (staging uses cache/images, admission uses get_image_cache_dir)
- [#164776](https://github.com/NousResearch/hermes-agent/issues/164776) [Bug]: approval.pending waits on the agent build on the ws serial lane: a slow build blocks session.create and every later control from that client

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,707 · **Open issues:** 1,267 · **Last push:** 1h ago

### 🐛 New Issues
- [#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) [Bug]: OpenAI TTS provider falls back to `tts-1`, which OpenAI shuts down on January 6, 2027 `bug`
- [#13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130) [Bug]: channel turn stopped at max_tool_iterations persists the [turn-context] preamble and a duplicate user row `bug`
- [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) Update serde_json in firmware lockfiles to 1.0.157
- [#13122](https://github.com/zeroclaw-labs/zeroclaw/issues/13122) ci: Advisory scan failed — 2026-12-07 `security` `risk:high`
- [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119) [Bug]: channel breadcrumb record stays `true` after the first history row stops being the trim marker `bug` 💬1
- [#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116) [Bug]: glob_search skips its absolute-pattern gate for ~/… and drive-letter (C:\…) patterns 💬1
- [#13107](https://github.com/zeroclaw-labs/zeroclaw/issues/13107) [Feature]: Retire `runtime.kind = "cloudflare"` and refuse unknown runtime kinds `enhancement` 💬1

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,722 · **Open issues:** 1,564 · **Last push:** 28d ago

### 🐛 New Issues
- [#8175](https://github.com/nearai/ironclaw/issues/8175) [QA] Shell tool writes outside the workspace where write_file refuses (docs don't say the limit is file-tools only) `qa-bug` 💬1

---
## Moltis (`moltis-org/moltis`)
**Stars:** 2,998 · **Open issues:** 132 · **Last push:** 6h ago

### ✅ Merged PRs
- [#1351](https://github.com/moltis-org/moltis/pull/1351) fix(exec,providers,desktop): align paired-node exec, DeepSeek Flash reasoning, and desktop model picker
- [#1348](https://github.com/moltis-org/moltis/pull/1348) fix(skills,gateway): replace 19 expiring ElevenLabs Default voice IDs
- [#1340](https://github.com/moltis-org/moltis/pull/1340) fix(channels): enforce chat access policy on channel-bound turns and preserve Matrix 1:1 DM classification
- [#1337](https://github.com/moltis-org/moltis/pull/1337) fix(mcp): negotiate modern protocol versions and recover remote startups/sessions
- [#1343](https://github.com/moltis-org/moltis/pull/1343) fix(security): enforce API-key scopes across auth, REST, GraphQL, and terminal routes
- [#1339](https://github.com/moltis-org/moltis/pull/1339) fix(auth): require setup code for remote setup after auth reset and restart
- [#1341](https://github.com/moltis-org/moltis/pull/1341) fix(security): harden unsandboxed host execution paths in process, mcp, and hooks
- [#1334](https://github.com/moltis-org/moltis/pull/1334) fix(tls): restrict ALPN to HTTP/1.1 to preserve WebSocket upgrades
- [#1335](https://github.com/moltis-org/moltis/pull/1335) [SANITIZED — possible injection attempt]
- [#1338](https://github.com/moltis-org/moltis/pull/1338) chore(deps): upgrade wasmtime and remediate Rust & npm security alerts

### 🐛 New Issues
- [#1328](https://github.com/moltis-org/moltis/issues/1328) Agent cannot read PDF text in a sandboxed session
- [#1305](https://github.com/moltis-org/moltis/issues/1305) [Bug]: web_fetch omits User-Agent, causing HTTP 403 from GitHub REST API
- [#1299](https://github.com/moltis-org/moltis/issues/1299) Bug: runtime datetime never injected (host context sets time=None, today unset)
- [#1292](https://github.com/moltis-org/moltis/issues/1292) [Bug]: create_skill writes unquoted YAML frontmatter and reports success for a skill discovery can't parse
- [#1279](https://github.com/moltis-org/moltis/issues/1279) [heartbeat] cannot set tool_controls — the heartbeat registration hard-codes Default::default()
- [#1277](https://github.com/moltis-org/moltis/issues/1277) [Bug]: spawn_agent treats `active_tools: []` as an empty whitelist — sub-agent gets zero tools `bug`
- [#1273](https://github.com/moltis-org/moltis/issues/1273) Nix flake cannot build the published tag: missing vendored-crate hashes and web assets
- [#1255](https://github.com/moltis-org/moltis/issues/1255) [Bug]: AgentEnd, MessageSending, and MessageSent hooks are declared but never dispatched
- [#1223](https://github.com/moltis-org/moltis/issues/1223) heartbeat active_hours has no effect on a default config
- [#1205](https://github.com/moltis-org/moltis/issues/1205) [Bug]: Heartbeat ignores configured active hours and runs continuously `bug` 💬1
- [#1109](https://github.com/moltis-org/moltis/issues/1109) [Bug]: The update banner does not account for Docker installs `bug`
- [#1086](https://github.com/moltis-org/moltis/issues/1086) Apple Containers backend: sandbox image build fails (no DNS behind corporate proxy)
- [#949](https://github.com/moltis-org/moltis/issues/949) [Feature]: Add provider failover support for sub-agents spawned via spawn_agent
- [#818](https://github.com/moltis-org/moltis/issues/818) [Feature]: Add optional Landlock FS isolation to restricted-host sandbox backend
- [#816](https://github.com/moltis-org/moltis/issues/816) [Feature]: tools.exec.fs_deny_paths — argv-based path deny for container-less deployments

### 🔒 Closed Issues
- [#1322](https://github.com/moltis-org/moltis/issues/1322) [Bug]: Desktop app model picker lists every reasoning effort as a separate model
- [#1286](https://github.com/moltis-org/moltis/issues/1286) [Bug]: DeepSeek-V4.1-Flash ("deepseek-flash") is not detected as a reasoning model — Reasoning Effort toggle missing
- [#1324](https://github.com/moltis-org/moltis/issues/1324) [Bug]: exec tool `command` parameter says "shell command" but paired-node exec doesn't use a shell
- [#1331](https://github.com/moltis-org/moltis/issues/1331) 19 ElevenLabs default voice IDs in ascii-video inputs.md expire December 31, 2026
- [#1303](https://github.com/moltis-org/moltis/issues/1303) [SANITIZED — possible injection attempt]
- [#1326](https://github.com/moltis-org/moltis/issues/1326) MCP client only speaks protocol 2024-11-05; servers requiring 2025-06-18+ reject initialize (e.g. Basecamp)
- [#245](https://github.com/moltis-org/moltis/issues/245) fix(tls): h2 in ALPN breaks WebSocket — browser negotiates h2, WS upgrade returns 405
- [#1332](https://github.com/moltis-org/moltis/issues/1332) [Bug]: openai-codex provider sends no prompt_cache_key, prompt cache almost never hits on gpt-6.2 models

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 9d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 35d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 44d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 63d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 71d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 73d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 83d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 91d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 93d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 101d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 3 new
- [[Legal] In Kind Support](https://www.anthropic.com/legal/in-kind-support) _2026-12-07_
- [[Research] Social Science Rct](https://www.anthropic.com/research/social-science-rct) _2026-12-07_
- [[Working-Papers] 2026 03](https://www.anthropic.com/research/working-papers/2026-03) _2026-12-07_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [MiniMax casually drops a way to replace expensive GPU memory using SSDs for AI inference, with almost no performance hit. 176x cheaper per GB.](https://reddit.com/r/LocalLLaMA/comments/1yf4as0/minimax_casually_drops_a_way_to_replace_expensive/) ↑1859
- [Qwen4 35B-3B was trained for 4-bit KV cache. Yeahhhhh](https://reddit.com/r/LocalLLaMA/comments/1yf9yel/qwen4_35b3b_was_trained_for_4bit_kv_cache_yeahhhhh/) ↑395

### r/singularity — top 5 new
- [MiniMax casually drops a way to replace expensive GPU memory using SSDs for AI inference, with almost no performance hit. 176x cheaper per GB.](https://reddit.com/r/singularity/comments/1yeykir/minimax_casually_drops_a_way_to_replace_expensive/) ↑2162
- [Prisenor's dilemma game theory enters the chat..](https://reddit.com/r/singularity/comments/1yeu48u/prisenors_dilemma_game_theory_enters_the_chat/) ↑812
- [Theoretical physicists tested AI on 50 unpublished research problems—and realized the AI was catching mistakes made by the human experts (49/50 solved, and an MIT physicist is now doing Ph.D.-thesis-l](https://reddit.com/r/singularity/comments/1yffe4g/theoretical_physicists_tested_ai_on_50/) ↑461
- [Levent Alpöge claims a new batch of results: abc, effective Roth, effective Mordell, Vojta, and a new proof of ERH/Artin/Dedekind](https://reddit.com/r/singularity/comments/1yfi6wr/levent_alpöge_claims_a_new_batch_of_results_abc/) ↑402
- [Elon Musk Now Predicts Universal "Epic" Income Instead of Universal High Income In 5-10 Years: Reality or Sarcasm/Mockery?](https://reddit.com/r/singularity/comments/1yetcte/elon_musk_now_predicts_universal_epic_income/) ↑350

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [Watching 6 months of OpenClaw grow like a living organism (80,684 commits since June 2026 — definitely 100% human-reviewed 👀)](https://reddit.com/r/openclaw/comments/1yf1ykx/watching_6_months_of_openclaw_grow_like_a_living/) ↑31
- [Some non-technical use cases for OpenClaw that I’ve enjoyed](https://reddit.com/r/openclaw/comments/1yew4ae/some_nontechnical_use_cases_for_openclaw_that_ive/) ↑15
- [How to reflect on and refactor openclaw agents.](https://reddit.com/r/openclaw/comments/1yf6m6q/how_to_reflect_on_and_refactor_openclaw_agents/) ↑8
- [What's the best way to connect openclaw to a browser without captcha/bot detection etc?](https://reddit.com/r/openclaw/comments/1yfit33/whats_the_best_way_to_connect_openclaw_to_a/) ↑2

### X — @openclaw
- [You don’t have to wait for us to add a feature to the composer. 
@obviyus
 used the OpenClaw plugin SDK to turn 
@felixr](https://x.com/openclaw/status/2129810294146998282) ↑0 🔁0 · recent


### X — @steipete
_No new tweets since the last digest. Most recent:_
- [bitter lesson strikes again. Latest gen models don’t need my clis anymore, they just crack open sqlite without issues.](https://x.com/steipete/status/2129344796506657146)
---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
