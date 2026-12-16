# Projects and experiments

[Back to my profile](https://github.com/LeoStehlik) · [Blog](https://leostehlik.com/) · [Skeptikal Techie](https://skeptikaltechie.com/)

## Strata on AMD Strix Halo

I maintain the [Skeptikal Techie fork of Strata](https://github.com/LeoStehlik/Strata). I publish [two Linux builds](https://github.com/LeoStehlik/Strata/releases/latest) for the Radeon 8060S (gfx1151) in my Ryzen AI Max+ 395.

- **Qwen4-35B-A3B** runs in OpenClaw with Q8_0 weights and BF16 per-layer embeddings. We tuned [cold 16K prefill](https://github.com/LeoStehlik/qwen3.8-strix-halo/tree/main/experiments/strata-gfx1151-2026-12-16) from 489 to 1,537 tokens/s.
- **Qwen3.8 Flash-Next** runs in OpenCode with Alexey Fateev’s loop adapter set to two passes. The [build notes](https://github.com/LeoStehlik/Strata/blob/skeptikal-techie-v0.2.32-gfx1151/docs/SKEPTIKAL_TECHIE.md) cover both engines, model files and launch settings.

## Inference experiments

- [OpenClaw at 144K](https://github.com/LeoStehlik/openclaw-local-inference-research/blob/main/docs/findings/2026-12-16-strata-qwen4.md) shows why Qwen4 only had to read 403 new tokens after a tool call.
- [Qwen4 vs Qwen3.8 Flash-Next](https://github.com/LeoStehlik/qwen4-vs-qwen3.8-flash-next-coding-bakeoff) gives both models two SQLite tickets. You can replay their patches against tests they never saw.
- [Local inference with OpenClaw](https://github.com/LeoStehlik/openclaw-local-inference-research) started with a nine-minute wait for the first reply.
- [Qwen3.8 on Strix Halo](https://github.com/LeoStehlik/qwen3.8-strix-halo) compares Strata and llama.cpp as the conversation grows.
- [Earlier Qwen3.6 experiments](https://github.com/LeoStehlik/qwen3.6-35b-a3b-strix-halo) document what went wrong on the same hardware.

## Working with agents

- [WrenLore](https://github.com/wrenlore/wrenlore) is a self-hosted wiki for people and agents. [Try a handover from Codex to OpenCode](https://wrenlore.com/examples/agent-handover/) or read [why I built it](https://leostehlik.com/why-im-building-wrenlore/).
- [Brief Master](https://github.com/LeoStehlik/brief-master) turns a rough request into a brief with testable outcomes.
- [Proof Loop](https://github.com/LeoStehlik/proof-loop) asks a second agent to check the work against the brief. [See the evidence from one review](https://github.com/LeoStehlik/proof-loop/blob/master/examples/demo-repo/tasks/nav-labels-proof/evidence.md).
- [Better Every Run](https://github.com/LeoStehlik/better-every-run) lets you [review a correction](https://leostehlik.com/better-every-run/) before it becomes a standing instruction.
- [Repo Tour](https://github.com/LeoStehlik/repo-tour) turns a codebase into a single HTML walkthrough you can open offline.
- [Visual Architecture](https://github.com/LeoStehlik/visual-architecture) links diagrams back to the code behind them. [Browse the gallery](https://leostehlik.github.io/visual-architecture/).

## Design and music

- [No Slop UI](https://github.com/LeoStehlik/no-slop-ui) helps coding agents design interfaces around what someone needs to do. [Try finding the blocked release](https://no-slop-ui.dev/compare/).
- [Visual DNA](https://github.com/LeoStehlik/visual-dna) extracts reusable design rules from a screenshot or a URL.
- [Music Edit](https://github.com/LeoStehlik/music-edit) cuts music to picture locally. Same mountain pass, same 30 seconds, same last chord. Listen to [the first cut](https://raw.githubusercontent.com/LeoStehlik/music-edit/main/docs/the-last-hairpin.mp3) and [the one where the camera holds the bend for another bar](https://raw.githubusercontent.com/LeoStehlik/music-edit/main/docs/the-last-hairpin-late.mp3).

## Writing and publishing

- [Human Writing](https://github.com/LeoStehlik/human-writing) helps edit drafts where every story ends in a suspiciously tidy life lesson.
- [WordPress Receipts](https://github.com/LeoStehlik/wordpress-receipts) checks that a scheduled post got a WordPress ID and its public URL actually loads.
- [Outlook CLI](https://github.com/LeoStehlik/outlook-cli) searches mail and drafts replies in classic Outlook on Windows when Microsoft Graph is unavailable.
- [X Search OAuth](https://github.com/LeoStehlik/x-search-oauth) searches X from a terminal or OpenClaw using xAI.

## Testing and operations

- [Loopsmith](https://github.com/LeoStehlik/loopsmith) turns recurring mistakes into tests for comparing two versions of an agent.
- [Autoresearch Loop](https://github.com/LeoStehlik/autoresearch-loop) tries one change at a time, measures it and rolls back failed attempts within a fixed budget.
- [OpenClaw Health](https://github.com/LeoStehlik/openclaw-health) checks for stale instructions, oversized startup files and scheduled jobs that can fail quietly.
- [Agent Freeboard](https://github.com/LeoStehlik/agent-freeboard) puts live JSON and MQTT feeds on a dashboard you can host as static files.
- [The Google Search API we scrapped](https://github.com/LeoStehlik/google-serp-egress-canary) worked. Then we priced up running it ourselves.

## Earlier work on memory

- [Sovereign Brain](https://github.com/LeoStehlik/decoupled-agent-memory) traced an agent’s answers back to notes and logs. [Why we stopped using it](https://leostehlik.com/rip-sovereign-brain-we-built-it-then-stopped-needing-it/).
- [Wake-up Memory](https://github.com/LeoStehlik/agents-compact-wakeup-memory) gives a fresh session a short list of priorities and blockers.
- [AutoDream](https://github.com/LeoStehlik/openclaw-autodream) is a nightly prompt for finding decisions buried in daily logs.
- [Skeptical Retrieval](https://github.com/LeoStehlik/openclaw-skeptical-retrieval) weighs the age of a note when ranking search results.
- [Memory Recall Stats](https://github.com/LeoStehlik/memory-recall-stats) shows how to track which retrieved notes actually helped.
- [Manual Dream Cycle](https://github.com/LeoStehlik/manual-dream-cycle) tests whether an earlier reflection changes a later decision.
