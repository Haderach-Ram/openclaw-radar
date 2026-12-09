---
layout: post
title: "Ecosystem Digest — 2026-12-09"
date: 2026-12-09 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-09
*Generated 07:47 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,877 | 8 | 3 | 10 | 3 |
| **hermesagent** | 269,387 | 11 | 7 | 6 | 1 |
| **ZeroClaw** | 33,717 | 6 | 5 | 10 | 0 |
| **IronClaw** | 12,720 | 0 | 0 | 0 | 0 |
| **Moltis** | 2,999 | 0 | 10 | 9 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,877 · **Open issues:** 10,195 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.6-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.3) — openclaw 2026.12.6-beta.3
- [v2026.12.5](https://github.com/openclaw/openclaw/releases/tag/v2026.12.5) — openclaw 2026.12.5
- [v2026.12.6-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.2) — openclaw 2026.12.6-beta.2

### ✅ Merged PRs
- [#216500](https://github.com/openclaw/openclaw/pull/216500) improve: reduce Gateway memory churn when publishing session events
- [#216254](https://github.com/openclaw/openclaw/pull/216254) fix(ui): distinguish unconfirmed plugin credential saves
- [#216281](https://github.com/openclaw/openclaw/pull/216281) UI: clearer session progress error messages
- [#216495](https://github.com/openclaw/openclaw/pull/216495) fix(ci): let cross-OS packaged upgrades restore bundles from the candidate tarball
- [#216419](https://github.com/openclaw/openclaw/pull/216419) fix: preserve compaction summaries when new messages arrive
- [#216316](https://github.com/openclaw/openclaw/pull/216316) UI: clearer memory and settings recovery
- [#216499](https://github.com/openclaw/openclaw/pull/216499) chore(ui): refresh control ui locales
- [#216477](https://github.com/openclaw/openclaw/pull/216477) fix(ui): stop the catalog resize browser test from flaking
- [#216466](https://github.com/openclaw/openclaw/pull/216466) improve: reduce SQLite worker admission allocation
- [#216458](https://github.com/openclaw/openclaw/pull/216458) fix: keep a Gateway disabled during a macOS Bun install

### 🐛 New Issues
- [#216505](https://github.com/openclaw/openclaw/issues/216505) First chat turn after a gateway restart takes 4 to 7 s: the Git content worker and reply modules start lazily inside the turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬1
- [#216497](https://github.com/openclaw/openclaw/issues/216497) [Bug]: Native iOS/iPadOS effort popup hides Speed while Safari Control UI shows Fast for the same session `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` `impact:ux-friction` 💬1
- [#216484](https://github.com/openclaw/openclaw/issues/216484) [Bug]: Windows Startup-folder Gateway update requires a missing Scheduled Task definition `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216482](https://github.com/openclaw/openclaw/issues/216482) `approvals allowlist add` accepts a pattern with arguments that can never match, and marks new entries "used just now" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216480](https://github.com/openclaw/openclaw/issues/216480) [Bug]: Labeled screenshots of remote existing-session Chrome time out before capture starts `bug` `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬1
- [#216479](https://github.com/openclaw/openclaw/issues/216479) `approvals allowlist`: help says the default example targets the main agent but it writes to `"*"`, and `remove` says "Pattern not found." for entries under another agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216478](https://github.com/openclaw/openclaw/issues/216478) [Bug]: MCP prompt forms fail before users can answer `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216476](https://github.com/openclaw/openclaw/issues/216476) [Bug]: Control UI Context panel never shows reports for claude-cli sessions (report provider "claude-cli" vs session modelProvider "anthropic") `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#216424](https://github.com/openclaw/openclaw/issues/216424) macOS Bun installer re-enables a Gateway disabled during package download
- [#215249](https://github.com/openclaw/openclaw/issues/215249) [Bug]: Tool Search answers "Unknown tool id" for a tool kept out by tools.toolSearch.exclude (direct-tool guidance from #161055 misses it)
- [#216416](https://github.com/openclaw/openclaw/issues/216416) iOS hides cached pinned chats when switching agents offline

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬111 · 3d ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬89 · 5d ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 269,387 · **Open issues:** 54,765 · **Last push:** <1h ago

### 🚀 New Releases
- [v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0) — Hermes Agent v1.0.0 — The Olympus Release

### ✅ Merged PRs
- [#165756](https://github.com/NousResearch/hermes-agent/pull/165756) fix(security): credentialed callers drop their bearer on cross-origin redirects (salvage #158391)
- [#165759](https://github.com/NousResearch/hermes-agent/pull/165759) fix(cron): a crashed script or monitor is reported as a script failure, not a provider one, and its output stays out of chat (salvage #162265)
- [#165744](https://github.com/NousResearch/hermes-agent/pull/165744) fix(auth): keep each custom route, alias and switched provider on its own credential
- [#146149](https://github.com/NousResearch/hermes-agent/pull/146149) docs: migrate to Fumadocs in apps/docs
- [#166327](https://github.com/NousResearch/hermes-agent/pull/166327) fix(steer): preserve sent history and hand back undelivered input
- [#166443](https://github.com/NousResearch/hermes-agent/pull/166443) fix(config): refuse overwriting populated config.yaml from a blank read

### 🐛 New Issues
- [#166549](https://github.com/NousResearch/hermes-agent/issues/166549) api_server: a client disconnect on streaming /v1/responses leaves the request unanswered in the conversation, the turn keeps running, and the next message replays it
- [#166547](https://github.com/NousResearch/hermes-agent/issues/166547) [bug][Windows] _kill_windows_process_tree: literal sig==9 gets the graceful pass only — force kill degrades to terminate-only
- [#166546](https://github.com/NousResearch/hermes-agent/issues/166546) [bug][Windows] cron children under lower-integrity chains die on SQLite temp files — and job script args are silently dropped by the runner
- [#166545](https://github.com/NousResearch/hermes-agent/issues/166545) [security][Windows] open_exclusive() follows dangling symlinks: O_EXCL treats a planted link as absent and creates its TARGET
- [#166544](https://github.com/NousResearch/hermes-agent/issues/166544) [security][Windows] runtime self-protection misses drive-path rm/rd commands: POSIX tokenizing mangles backslash paths
- [#166543](https://github.com/NousResearch/hermes-agent/issues/166543) [bug][Windows] file-tools baseline never records: fstat vs stat disagree on st_ctime for renamed-into-place files — every second write_file refused
- [#166542](https://github.com/NousResearch/hermes-agent/issues/166542) [bug][Windows] file:// media URLs decoded with unquote instead of url2pathname in all six platform adapters
- [#166541](https://github.com/NousResearch/hermes-agent/issues/166541) [bug][Windows] dead-connection detection silently disabled: socket.MSG_DONTWAIT does not exist on Windows
- [#166534](https://github.com/NousResearch/hermes-agent/issues/166534) [Bug][Desktop]: turn-duration footer measures from a stale origin (88:33 for a ~22 s turn), and M:SS has no hours field `type/bug` `P2` `comp/desktop` `area/sessions` `area/streaming` `desktop/chat`
- [#166533](https://github.com/NousResearch/hermes-agent/issues/166533) [Bug]: Exa provider inherits exa-py's 600s timeout — one wedged proxy stalls web_search for 10 minutes `type/bug` `comp/plugins` `tool/web` `area/config` `P2`
- [#166532](https://github.com/NousResearch/hermes-agent/issues/166532) [Bug]: Chat input flickers after Ctrl+Z on a new line in UI version on Windows 11 `type/bug` `P3` `comp/desktop` `desktop/chat`

### 🔒 Closed Issues
- [#166513](https://github.com/NousResearch/hermes-agent/issues/166513) tests: home_io_guard trips on the install's own payload manifest — 33 aux tests cannot pass on a default install
- [#156227](https://github.com/NousResearch/hermes-agent/issues/156227) Cron: a crashed script is reported as a provider failure and its output is echoed
- [#164650](https://github.com/NousResearch/hermes-agent/issues/164650) [SANITIZED — possible injection attempt]
- [#124593](https://github.com/NousResearch/hermes-agent/issues/124593) [Bug]: Restore after fallback, delegation and direct alias still match a bare-custom pool by base_url alone
- [#124527](https://github.com/NousResearch/hermes-agent/issues/124527) [Bug]: A bare `custom` model and a named provider on the same base_url use each other's key; openrouter.ai ignores the configured model key
- [#161848](https://github.com/NousResearch/hermes-agent/issues/161848) [Bug]: live /model switch between a custom_providers entry and a model_aliases endpoint sends the previous route's credential/endpoint (401/403), while headless switch_model() resolves correctly
- [#166500](https://github.com/NousResearch/hermes-agent/issues/166500) [Feature]: Desktop redesign sidebar: flat "Updated" view of recent chats (classic Grouping → Updated)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,717 · **Open issues:** 1,269 · **Last push:** <1h ago

### ✅ Merged PRs
- [#13139](https://github.com/zeroclaw-labs/zeroclaw/pull/13139) test(gateway): re-record ACP golden fixture for usage _meta
- [#13138](https://github.com/zeroclaw-labs/zeroclaw/pull/13138) fix(tools): stop logging web_search queries in plaintext
- [#13137](https://github.com/zeroclaw-labs/zeroclaw/pull/13137) fix(config): refuse an unknown web_search.search_provider
- [#13136](https://github.com/zeroclaw-labs/zeroclaw/pull/13136) fix(tools): keep web_search result fields on one line
- [#13131](https://github.com/zeroclaw-labs/zeroclaw/pull/13131) fix(channels): keep the max-iteration summary prompt out of the channel transcript
- [#13118](https://github.com/zeroclaw-labs/zeroclaw/pull/13118) fix(openapi): describe the plugin TLS mutation response
- [#13109](https://github.com/zeroclaw-labs/zeroclaw/pull/13109) fix(runtime): bound unlimited memory recall and follow channel config reloads
- [#13105](https://github.com/zeroclaw-labs/zeroclaw/pull/13105) fix(plugins): serialize legacy migration
- [#13102](https://github.com/zeroclaw-labs/zeroclaw/pull/13102) fix(plugins): report strict-refused packages in plugin info and list --verify
- [#13097](https://github.com/zeroclaw-labs/zeroclaw/pull/13097) fix(runtime): accept TOKEN_OWNER in Windows ACL-hardening guard

### 🐛 New Issues
- [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) [Bug]: `zeroclaw migrate openclaw` files imported memory under an agent named `default`, which the user's agent cannot read `bug`
- [#13170](https://github.com/zeroclaw-labs/zeroclaw/issues/13170) [Bug]: sop_workshop reject/quarantine can overwrite an applied SOP proposal `bug`
- [#13168](https://github.com/zeroclaw-labs/zeroclaw/issues/13168) [Bug]: paced channel recipient stays "in flight" after a notice send times out `bug`
- [#13166](https://github.com/zeroclaw-labs/zeroclaw/issues/13166) [Bug]: SOP approval-timeout cancel is reported as a completed run action `bug`
- [#13154](https://github.com/zeroclaw-labs/zeroclaw/issues/13154) [Bug]: Shell policy refuses quoted heredocs whose body contains parentheses, globs or $VAR `bug`
- [#13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) [Bug]: A V2 config using [channels_config] loses its channels on config migrate `bug`

### 🔒 Closed Issues
- [#13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130) [Bug]: channel turn stopped at max_tool_iterations persists the [turn-context] preamble and a duplicate user row
- [#13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094) [Bug]: Tool schema cleaning drops constraints beside anyOf and oneOf
- [#11817](https://github.com/zeroclaw-labs/zeroclaw/issues/11817) [Bug]: under signature_mode = strict, plugin info and plugin list --verify report an installed unsigned package as not installed
- [#11358](https://github.com/zeroclaw-labs/zeroclaw/issues/11358) [Bug]: `plugin migrate` moves packages without the package lock and can merge into a destination created meanwhile
- [#12139](https://github.com/zeroclaw-labs/zeroclaw/issues/12139) [Bug]: default forbidden_paths miss the macOS homes of user secrets (`~/Library/Keychains`, `~/Library/Application Support`, `~/Library/Cookies`) and the credential dotfiles that live outside `~/.conf

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,720 · **Open issues:** 1,564 · **Last push:** 29d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 2,999 · **Open issues:** 101 · **Last push:** 20h ago

### ✅ Merged PRs
- [#1355](https://github.com/moltis-org/moltis/pull/1355) fix(security): harden local-LLM templates, webhooks, and container-less exec
- [#1349](https://github.com/moltis-org/moltis/pull/1349) fix(tools): ignore empty active_tools and add provider failover for spawn_agent
- [#1350](https://github.com/moltis-org/moltis/pull/1350) fix(runtime): inject datetime, send web_fetch User-Agent, quote skill YAML, and dispatch lifecycle hooks
- [#1347](https://github.com/moltis-org/moltis/pull/1347) fix(tools): support reading PDF text in sandboxed sessions (#1328)
- [#1352](https://github.com/moltis-org/moltis/pull/1352) fix(cron): enforce heartbeat active_hours and wire tool_controls
- [#1354](https://github.com/moltis-org/moltis/pull/1354) fix(packaging): fix Nix flake, Docker update banner, Windows hooks, and Apple Container proxy/DNS
- [#1353](https://github.com/moltis-org/moltis/pull/1353) fix(security): resolve open CodeQL security scanning alerts
- [#1342](https://github.com/moltis-org/moltis/pull/1342) fix(security): harden SSRF guards, restricted-host sandbox, SVG media, and proxy XFF parsing
- [#1346](https://github.com/moltis-org/moltis/pull/1346) chore(deps): upgrade zip 9.9 and eliminate legacy rustls 0.22 / rustls-webpki 0.102

### 🔒 Closed Issues
- [#818](https://github.com/moltis-org/moltis/issues/818) [Feature]: Add optional Landlock FS isolation to restricted-host sandbox backend
- [#816](https://github.com/moltis-org/moltis/issues/816) [Feature]: tools.exec.fs_deny_paths — argv-based path deny for container-less deployments
- [#815](https://github.com/moltis-org/moltis/issues/815) [Feature]: Opt-in strict allowlist mode that gates SAFE_BINS
- [#1277](https://github.com/moltis-org/moltis/issues/1277) [Bug]: spawn_agent treats `active_tools: []` as an empty whitelist — sub-agent gets zero tools
- [#949](https://github.com/moltis-org/moltis/issues/949) [Feature]: Add provider failover support for sub-agents spawned via spawn_agent
- [#1292](https://github.com/moltis-org/moltis/issues/1292) [Bug]: create_skill writes unquoted YAML frontmatter and reports success for a skill discovery can't parse
- [#1255](https://github.com/moltis-org/moltis/issues/1255) [Bug]: AgentEnd, MessageSending, and MessageSent hooks are declared but never dispatched
- [#1305](https://github.com/moltis-org/moltis/issues/1305) [Bug]: web_fetch omits User-Agent, causing HTTP 403 from GitHub REST API
- [#1299](https://github.com/moltis-org/moltis/issues/1299) Bug: runtime datetime never injected (host context sets time=None, today unset)
- [#1328](https://github.com/moltis-org/moltis/issues/1328) Agent cannot read PDF text in a sandboxed session

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 10d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 36d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 45d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 64d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 72d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 74d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 84d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 92d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 94d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 102d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 1 new
- [[Research] New Dwarf Planet Hidden In Public Data](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data) _2026-12-08_

### OpenAI — 4 new
- [[Solutions] Real Estate](https://openai.com/business/solutions/real-estate/) _2026-12-09_
- [[Compute-Campus] Project Primrose](https://openai.com/compute-campus/project-primrose/) _2026-12-09_
- [[Form] Eastland County Community Survey](https://openai.com/form/eastland-county-community-survey/) _2026-12-09_
- [[Index] Millennium Expands Openai Access](https://openai.com/index/millennium-expands-openai-access/) _2026-12-09_

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [2.5 years ago, Claude Instant offered 100k context at a time GPT-4 had 8k. This month, Qwen4 offer 1mil on 35b MOE. How far we've come.](https://reddit.com/r/LocalLLaMA/comments/1yg37j3/25_years_ago_claude_instant_offered_100k_context/) ↑972
- [10,000 tps Qwen 4 35b with 2GB VRAM](https://reddit.com/r/LocalLLaMA/comments/1yg94ud/10000_tps_qwen_4_35b_with_2gb_vram/) ↑261

### r/singularity — top 5 new
- [​Someone just "debugged" all of U.S. federal law like computer code—finding 65,000+ errors, including 1,500+ logic bugs like a real child disability rule that says it "applies only to a child it does ](https://reddit.com/r/singularity/comments/1yftsvv/someone_just_debugged_all_of_us_federal_law_like/) ↑2657
- [Cognitive offload](https://reddit.com/r/singularity/comments/1yg45df/cognitive_offload/) ↑2062
- [The Great Filter is fully optimized.](https://reddit.com/r/singularity/comments/1yg7ecf/the_great_filter_is_fully_optimized/) ↑734
- [I propose: Inverted spiky frontier of capabilities growth](https://reddit.com/r/singularity/comments/1yftr6o/i_propose_inverted_spiky_frontier_of_capabilities/) ↑669
- [Johnson & Johnson CEO: AI has cut the time to turn a promising molecule into a drug candidate by nearly half for some drugs](https://reddit.com/r/singularity/comments/1yg2arz/johnson_johnson_ceo_ai_has_cut_the_time_to_turn_a/) ↑490

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [What our community has been improving through OpenClaw Focus Weeks](https://reddit.com/r/openclaw/comments/1yg9x80/what_our_community_has_been_improving_through/) ↑5
- [Is Meta's Muse basically an older version of OpenClaw?](https://reddit.com/r/openclaw/comments/1yg4pga/is_metas_muse_basically_an_older_version_of/) ↑3
- [I LOVE GLM 5.3 by hetzner](https://reddit.com/r/openclaw/comments/1yg1rwy/i_love_glm_53_by_hetzner/) ↑3
- [Social Media Skills Repo](https://reddit.com/r/openclaw/comments/1yg8gif/social_media_skills_repo/) ↑2
- [Openclaw use case as the husband of an orchestra teacher](https://reddit.com/r/openclaw/comments/1ygefc0/openclaw_use_case_as_the_husband_of_an_orchestra/) ↑2

### X — @openclaw
- [We appreciate the hell outta this community! 🦞

You don’t have to write code to help make OpenClaw better. Testing thing](https://x.com/openclaw/status/2130432026797052309) ↑0 🔁0 · recent
- [And we’re just getting started 🦞](https://x.com/openclaw/status/2130146019665178834) ↑0 🔁0 · recent
- [Long agent runs tend to drift when nobody is watching, and you usually only notice after they burn a bunch of time and t](https://x.com/openclaw/status/2130143852715806732) ↑0 🔁0 · recent


### X — @steipete
_No new tweets since the last digest. Most recent:_
- [bitter lesson strikes again. Latest gen models don’t need my clis anymore, they just crack open sqlite without issues.](https://x.com/steipete/status/2129344796506657146)
---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
