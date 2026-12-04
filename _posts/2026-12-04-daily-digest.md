---
layout: post
title: "Ecosystem Digest — 2026-12-04"
date: 2026-12-04 07:45:00 +0530
categories: [digest, daily]
tags: [openclaw, ecosystem, daily-digest]
---

# 🦞 OpenClaw Ecosystem Digest — 2026-12-04
*Generated 07:47 IST by [Haderach-Ram/openclaw-radar](https://github.com/Haderach-Ram/openclaw-radar)*

## 📊 24h Snapshot

| Framework | ⭐ Stars | New Issues | Closed | Merged PRs | New Releases |
|-----------|---------|-----------|--------|-----------|-------------|
| **OpenClaw** | 395,626 | 15 | 5 | 10 | 1 |
| **hermesagent** | 268,108 | 9 | 6 | 10 | 0 |
| **ZeroClaw** | 33,674 | 1 | 2 | 8 | 0 |
| **IronClaw** | 12,720 | 0 | 0 | 0 | 0 |
| **Moltis** | 2,996 | 1 | 0 | 0 | 0 |

---
## OpenClaw (`openclaw/openclaw`)
**Stars:** 395,626 · **Open issues:** 9,787 · **Last push:** <1h ago

### 🚀 New Releases
- [v2026.12.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2) — openclaw 2026.12.2

### ✅ Merged PRs
- [#211897](https://github.com/openclaw/openclaw/pull/211897) fix(control-ui): read-only settings state for config.get projection
- [#211916](https://github.com/openclaw/openclaw/pull/211916) chore(ui): refresh control ui locales
- [#211826](https://github.com/openclaw/openclaw/pull/211826) fix(ci): check additive agent schema bumps by content
- [#211901](https://github.com/openclaw/openclaw/pull/211901) fix: make Ctrl+Home and Ctrl+End work in terminal pickers
- [#211635](https://github.com/openclaw/openclaw/pull/211635) fix: let Doctor repair other sessions when a saved input result is unreadable
- [#211903](https://github.com/openclaw/openclaw/pull/211903) fix: clarify how subagents return task results
- [#211882](https://github.com/openclaw/openclaw/pull/211882) fix: let new sessions start after an interrupted checkout
- [#211842](https://github.com/openclaw/openclaw/pull/211842) fix: keep the local Gateway stopped when Doctor repairs a remote profile
- [#211875](https://github.com/openclaw/openclaw/pull/211875) fix: copy and paste text between a remote desktop and your computer
- [#211896](https://github.com/openclaw/openclaw/pull/211896) fix(slack): keep final answers below thread clarifications

### 🐛 New Issues
- [#211925](https://github.com/openclaw/openclaw/issues/211925) [Bug]: fal lists unsupported video settings for MiniMax Live and HeyGen
- [#211922](https://github.com/openclaw/openclaw/issues/211922) Gateway start reports “still starting” when the installed service is ready on a different port `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` 💬1
- [#211919](https://github.com/openclaw/openclaw/issues/211919) [Bug]: Gateway does not handle SIGHUP — terminates immediately with no graceful drain, leaves -wal/-shm `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬1
- [#211918](https://github.com/openclaw/openclaw/issues/211918) [Bug]: openclaw chat / terminal (tui --local) writes TUI escape codes to non-TTY stdout and exits 0 instead of refusing `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211917](https://github.com/openclaw/openclaw/issues/211917) [Bug]: Node < 20 crashes at startup inside the Node-runtime recovery path — toSorted is not a function `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#211914](https://github.com/openclaw/openclaw/issues/211914) Update failure: gateway-recovery-verification (2026.12.2) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#211912](https://github.com/openclaw/openclaw/issues/211912) [Docs Bug]: vLLM page starts the server without `--enable-auto-tool-choice` / `--tool-call-parser`; agent turns then get HTTP 400 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211910](https://github.com/openclaw/openclaw/issues/211910) [Bug]: Ollama model listed in config as the docs show (`params.keep_alive` only) is sent without `num_ctx` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#211909](https://github.com/openclaw/openclaw/issues/211909) Moving a daily reminder earlier leaves its queued notice at the old time `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#211905](https://github.com/openclaw/openclaw/issues/211905) A checkout that stops retrying can indefinitely block cleanup of healthy archived siblings `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211904](https://github.com/openclaw/openclaw/issues/211904) [Bug]: ACP session/prompt on claude-cli runtime returns end_turn at the first text delta after a tool call; rest of the reply is never streamed `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬1
- [#211902](https://github.com/openclaw/openclaw/issues/211902) [Bug]: LM Studio: `infer model run --local` skips the model preload that agent turns do, so it fails when the model is not loaded `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211898](https://github.com/openclaw/openclaw/issues/211898) [Bug]: Custom local provider without an `api` field fails with "No API key found", though docs say `api` defaults to `openai-completions` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#211894](https://github.com/openclaw/openclaw/issues/211894) A full runtime-only worker image cannot be rebuilt from a clean base while retaining rollback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬1
- [#211893](https://github.com/openclaw/openclaw/issues/211893) Cloud worker setup suggests installing tar when extraction fails for another reason `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1

### 🔒 Closed Issues
- [#211895](https://github.com/openclaw/openclaw/issues/211895) Ctrl+Home and Ctrl+End sent through OpenClaw leave the middle item selected in fzf
- [#211350](https://github.com/openclaw/openclaw/issues/211350) [Bug]: Corrupt completion outcome aborts the pending input repair pass
- [#203932](https://github.com/openclaw/openclaw/issues/203932) Docker: a hard-killed Gateway container cannot restart (GatewayLockNamespaceError on its own previous PID 1)
- [#211866](https://github.com/openclaw/openclaw/issues/211866) A failed checkout can keep the last slot and make a new session report the wrong branch
- [#211828](https://github.com/openclaw/openclaw/issues/211828) Doctor --fix restarts a stopped local Gateway after switching to remote mode

### 🔥 Hot Issues (most commented)
- [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates (state, ownership and plan) — 💬110 · 5h ago
- [#160959](https://github.com/openclaw/openclaw/issues/160959) [Bug]: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) — 💬89 · 4h ago

---
## hermesagent (`NousResearch/hermes-agent`)
**Stars:** 268,108 · **Open issues:** 54,343 · **Last push:** <1h ago

### ✅ Merged PRs
- [#163786](https://github.com/NousResearch/hermes-agent/pull/163786) fix(update): resolve per-install update channels from root config
- [#163806](https://github.com/NousResearch/hermes-agent/pull/163806) feat(desktop): remove catalog list view option and toggle in Portal redesign
- [#163797](https://github.com/NousResearch/hermes-agent/pull/163797) fix(desktop): rename Plugins & skills to Hermes Market and stop clipping its toolbar
- [#163623](https://github.com/NousResearch/hermes-agent/pull/163623) fix(desktop): let tool labels and model names claim free row width
- [#163801](https://github.com/NousResearch/hermes-agent/pull/163801) fix(mcp): tool calls during an MCP reconnect wait for the fresh connection instead of failing
- [#163748](https://github.com/NousResearch/hermes-agent/pull/163748) fix(desktop): unify redesign amber surfaces on --portal-status-attention (HADESK-302)
- [#163676](https://github.com/NousResearch/hermes-agent/pull/163676) fix(whatsapp): a bridge that cannot decrypt inbound reports unhealthy instead of connected
- [#163116](https://github.com/NousResearch/hermes-agent/pull/163116) fix(telegram): an idle restart no longer loses messages Telegram already delivered
- [#159768](https://github.com/NousResearch/hermes-agent/pull/159768) fix(prompt-cache): keep-alives survive a credential renewal on every provider
- [#163190](https://github.com/NousResearch/hermes-agent/pull/163190) fix(desktop): long pastes, /btw, /bg and preview restart no longer fail with permission_denied

### 🐛 New Issues
- [#163834](https://github.com/NousResearch/hermes-agent/issues/163834) Custom endpoint ignores the exact models.dev entry it already has on disk: qwen4-max resolves to the bare "qwen" catch-all (131,072 instead of 1,000,000)
- [#163833](https://github.com/NousResearch/hermes-agent/issues/163833) A git pre-commit hook in a fresh checkout or worktree runs the runtime setup against the default Hermes home
- [#163825](https://github.com/NousResearch/hermes-agent/issues/163825) [Bug]: Docker backend: browser_exec screenshots are written under the host's .config/browser-harness, so the agent can't use or send them `type/bug` `comp/tools` `tool/browser` `tool/file` `tool/vision` `backend/docker` `P2`
- [#163824](https://github.com/NousResearch/hermes-agent/issues/163824) [Feature]: post-build (memory-provider / context-engine) tools should follow the default deferral policy, and ignored `defer` names should warn `type/feature` `comp/agent` `comp/tools` `tool/memory` `area/config` `P3`
- [#163818](https://github.com/NousResearch/hermes-agent/issues/163818) [Bug]: Plugin API hot mount answers 404 to a second concurrent first request `type/bug` `comp/cli` `P2` `comp/dashboard`
- [#163817](https://github.com/NousResearch/hermes-agent/issues/163817) browser-harness --update fails on app installs: pypi mode assumes a uv-tool layout (FileNotFoundError on Windows) `type/bug` `P2` `area/install-update` `os/windows`
- [#163813](https://github.com/NousResearch/hermes-agent/issues/163813) [Feature]: Give web providers bounded request-policy context and scope web_search memo entries `type/feature` `comp/agent` `tool/web` `P3`
- [#163812](https://github.com/NousResearch/hermes-agent/issues/163812) Desktop app (macOS): no spellcheck squiggles in composer, and no Edit → Spelling and Grammar menu to enable it `type/bug` `tool/file` `P2` `comp/desktop` `desktop/chat` `desktop/shell` `os/macos`
- [#163810](https://github.com/NousResearch/hermes-agent/issues/163810) Kanban retry guidance hardcodes lifecycle tools for custom-finalizer workers `type/bug` `comp/cli` `comp/cron` `tool/file` `P3` `area/profiles`

### 🔒 Closed Issues
- [#133406](https://github.com/NousResearch/hermes-agent/issues/133406) Built-in `anthropic` provider silently borrows Claude Code's OAuth token — ToS/account risk; point users to the official DirectSDK plugin
- [#163445](https://github.com/NousResearch/hermes-agent/issues/163445) [Bug]: Desktop (redesign) - tool step labels and the model picker cut text short while space is free
- [#148036](https://github.com/NousResearch/hermes-agent/issues/148036) Desktop (Linux): running `hermes update` while Hermes Desktop is open crashes it with "GPU process isn't usable. Goodbye." (SIGTRAP)
- [#144163](https://github.com/NousResearch/hermes-agent/issues/144163) Desktop: the session.archive hotkey archives the sidebar selection, not the focused pane
- [#162955](https://github.com/NousResearch/hermes-agent/issues/162955) [Bug]: Redesigned sidebar mixes cron run sessions into each agent's chat list
- [#163178](https://github.com/NousResearch/hermes-agent/issues/163178) WhatsApp bridge sessions corrupt silently after reconnect (Bad MAC / registered=false loop)

---
## ZeroClaw (`zeroclaw-labs/zeroclaw`)
**Stars:** 33,674 · **Open issues:** 1,322 · **Last push:** 3h ago

### ✅ Merged PRs
- [#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792) fix(gateway): harden admin locality, Gmail webhook fail-closed, rate-limiter capacity, and WebAuthn isolation/atomicity
- [#12955](https://github.com/zeroclaw-labs/zeroclaw/pull/12955) test(telegram): bound waits in mock channel tests
- [#12949](https://github.com/zeroclaw-labs/zeroclaw/pull/12949) fix(tools): bind file_edit reads and atomic writes to cap-std handles
- [#12911](https://github.com/zeroclaw-labs/zeroclaw/pull/12911) test(providers): verify OpenRouter image policy from factory to tool request
- [#12954](https://github.com/zeroclaw-labs/zeroclaw/pull/12954) fix(providers): prevent blocking HTTP client panics and offload async provider construction
- [#12952](https://github.com/zeroclaw-labs/zeroclaw/pull/12952) perf(providers): reuse pooled HTTP clients on Anthropic, OpenAI Responses, and compatible streams
- [#12951](https://github.com/zeroclaw-labs/zeroclaw/pull/12951) fix(memory): fail closed on unattributed entries in AgentScopedMemory
- [#11661](https://github.com/zeroclaw-labs/zeroclaw/pull/11661) fix(web): return focus to the chat message box when a turn ends

### 🐛 New Issues
- [#12998](https://github.com/zeroclaw-labs/zeroclaw/issues/12998) [Bug]: Discord and Matrix multi-message mode drop pre-tool narration after #12992 `bug` `channel:discord` `channel:matrix`

### 🔒 Closed Issues
- [#12350](https://github.com/zeroclaw-labs/zeroclaw/issues/12350) [Bug]: Telegram channel tests hang in CI's Parallel Runtime Test until the 30-minute job timeout
- [#11658](https://github.com/zeroclaw-labs/zeroclaw/issues/11658) [Bug]: Web chat input doesn't regain focus after a reply finishes

---
## IronClaw (`nearai/ironclaw`)
**Stars:** 12,720 · **Open issues:** 1,576 · **Last push:** 24d ago

---
## Moltis (`moltis-org/moltis`)
**Stars:** 2,996 · **Open issues:** 130 · **Last push:** 41d ago

### 🐛 New Issues
- [#1333](https://github.com/moltis-org/moltis/issues/1333) [Bug]: Matrix: Preserve direct-chat classification so operators can use tools in 1:1 DMs `bug` 💬1

---
## 🎯 Our Filed Issues (Haderach-Ram on openclaw/openclaw)

- ⚫ [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries — 💬6 · 5d ago
- ⚫ [#164461](https://github.com/openclaw/openclaw/pull/164461) fix: surface holder pid/createdAt in offline-maintenance lock error — 💬3 · 31d ago
- ⚫ [#93140](https://github.com/openclaw/openclaw/issues/93140) Bug: v2026.6.6 apply_patch and write tool fail for paths outside workspace sandbox (/tmp, absolute paths) — 💬4 · 40d ago
- ⚫ [#86451](https://github.com/openclaw/openclaw/issues/86451) Bug: openclaw update creates duplicate cron entries — no deduplication check on re-creation — 💬2 · 59d ago
- ⚫ [#87318](https://github.com/openclaw/openclaw/issues/87318) [SANITIZED — possible injection attempt] — 💬12 · 67d ago
- ⚫ [#134866](https://github.com/openclaw/openclaw/pull/134866) fix(agents): trust sandbox bridge for apply_patch on writable bind mounts — 💬4 · 69d ago
- ⚫ [#81567](https://github.com/openclaw/openclaw/issues/81567) GPT-4o agent sessions exit after single text response instead of continuing tool-use loop — 💬6 · 79d ago
- ⚫ [#139026](https://github.com/openclaw/openclaw/issues/139026) Internal runtime-context block (<<<BEGIN_OPENCLAW_INTERNAL_CONTEXT>>>) leaks visibly into Telegram on stalled/partial-turn replies — 💬2 · 87d ago
- ⚫ [#139028](https://github.com/openclaw/openclaw/issues/139028) [SANITIZED — possible injection attempt] — 💬1 · 89d ago
- ⚫ [#93033](https://github.com/openclaw/openclaw/issues/93033) [Bug] v2026.6.6: BWS secret resolution order changed — gateways without BWS_ACCESS_TOKEN in plist fail after cache expiry (~4h) — 💬3 · 97d ago

---
## 🏛️ Official Content — Anthropic + OpenAI

### Anthropic — 3 new
- [[News] Joint Statement Post Quantum Cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) _2026-12-03_
- [[Research] 2026 Midterms](https://www.anthropic.com/research/2026-midterms) _2026-12-03_
- [[Research] Honeytokens](https://www.anthropic.com/research/honeytokens) _2026-12-03_

### OpenAI — 16 new
- [[Form] Aws Appeal](https://openai.com/form/aws-appeal/) _2026-12-03_
- [[Customer-Stories] Intuit](https://openai.com/business/customer-stories/intuit/) _2026-12-03_
- [[Customer-Stories] Pillsbury](https://openai.com/business/customer-stories/pillsbury/) _2026-12-03_
- [[Ads] Blog](https://openai.com/ads/blog/)
- [[Customers] Angi](https://openai.com/ads/customers/angi/)
- [[Ads] Customers](https://openai.com/ads/customers/)
- [[Customers] Jotform](https://openai.com/ads/customers/jotform/)
- [[Customers] Legalnature](https://openai.com/ads/customers/legalnature/)
- [[Customers] Loop](https://openai.com/ads/customers/loop/)
- [[Customers] Newegg](https://openai.com/ads/customers/newegg/)
- [[Customers] Omnilux](https://openai.com/ads/customers/omnilux/)
- [[Customers] Stream](https://openai.com/ads/customers/stream/)
- [[Customers] Talkpal](https://openai.com/ads/customers/talkpal/)
- [[Ads] Holiday](https://openai.com/ads/holiday/)
- [Ads](https://openai.com/ads/)
- [[Ads] Webinars](https://openai.com/ads/webinars/)

---
## 🤖 Reddit Pulse — r/LocalLLaMA · r/singularity

### r/LocalLLaMA — top 2 new
- [Qwen4 support merged in llama.cpp](https://reddit.com/r/LocalLLaMA/comments/1yc3q8w/qwen4_support_merged_in_llamacpp/) ↑633
- [Qwen/Qwen4-35B-A3B · Hugging Face](https://reddit.com/r/LocalLLaMA/comments/1ycc36w/qwenqwen435ba3b_hugging_face/) ↑188

### r/singularity — top 5 new
- [roasted the entire AI industry 😭](https://reddit.com/r/singularity/comments/1y9vmn9/roasted_the_entire_ai_industry/) ↑4719
- [CEO of Cloudflare on Joint Statement](https://reddit.com/r/singularity/comments/1ybkgwp/ceo_of_cloudflare_on_joint_statement/) ↑3197
- [The developer behind an unofficial GTA 6 PC port has allegedly been arrested after exploiting a vulnerability in Claude AI that reportedly gave him access to virtually unlimited tokens, leaving him fa](https://reddit.com/r/singularity/comments/1ybzd69/the_developer_behind_an_unofficial_gta_6_pc_port/) ↑1750
- [This is what’s happening right now.](https://reddit.com/r/singularity/comments/1ybnfho/this_is_whats_happening_right_now/) ↑1270
- [Cloudflare CEO on the recent joint statement!](https://reddit.com/r/singularity/comments/1ybmkg8/cloudflare_ceo_on_the_recent_joint_statement/) ↑1248

---
## 🌐 Community Pulse — OpenClaw Ecosystem

### r/openclaw — top new posts
- [MiniMax M4 from the MiniMax team just dropped! Try it out now in OpenClaw 🦞](https://reddit.com/r/openclaw/comments/1ybwmiu/minimax_m4_from_the_minimax_team_just_dropped_try/) ↑15
- [The first harness may need some optimization.](https://reddit.com/r/openclaw/comments/1ybubbe/the_first_harness_may_need_some_optimization/) ↑7
- [We just expanded ShellBench to 19 models and 84,600 attempts across 5 agent harnesses](https://reddit.com/r/openclaw/comments/1yc39ua/we_just_expanded_shellbench_to_19_models_and/) ↑6
- [Sorry folks, we’ve got to move Logan Kilpatrick’s ClawCast again. New time is Wednesday, Dec 9 at 1 p.m. PT](https://reddit.com/r/openclaw/comments/1ybm2t5/sorry_folks_weve_got_to_move_logan_kilpatricks/) ↑3
- [went in blind, now here. still can't tell if this is good or bad](https://reddit.com/r/openclaw/comments/1ybovz5/went_in_blind_now_here_still_cant_tell_if_this_is/) ↑2

### X — @openclaw
- [Following last week’s ShellBench release, we’ve added 7
models: now 19 across five agent harnesses and 84,600 attempts.
](https://x.com/openclaw/status/2128539116946276458) ↑0 🔁0 · recent
- [2/ Here is what "every check" means. One released task: book dinner within a budget and a schedule, and show the records](https://x.com/openclaw/status/2128539128619037110) ↑0 🔁0 · recent
- [MiniMax M4 from 
@MiniMax_AI
 just dropped! Try it out now in OpenClaw 🦞

Read the official announcement 👇

https://
git](https://x.com/openclaw/status/2128509024182382852) ↑0 🔁0 · recent
- [OpenClaw now supports PostgresDB for storage. 🦞+🐘=🫶](https://x.com/openclaw/status/2128399579704119614) ↑0 🔁0 · recent
- [Sorry folks, we told you Thursday and now we’ve got to move it again. Logan Kilpatrick (
@OfficialLoganK
) is joining us](https://x.com/openclaw/status/2128356118586147016) ↑0 🔁0 · recent


### X — @steipete
- [nature is healing](https://x.com/steipete/status/2128313928493195622) ↑0 🔁0 · recent
---
*Next digest: tomorrow 07:45 IST · [Radar repo](https://github.com/Haderach-Ram/openclaw-radar)*
