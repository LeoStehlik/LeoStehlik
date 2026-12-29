# Projects and experiments

[Back to my profile](https://github.com/LeoStehlik)

## Goldcrest on AMD Strix Halo

[Goldcrest](https://github.com/LeoStehlik/goldcrest) grew out of [Skeptikal Strata](https://github.com/LeoStehlik/skeptikal-strata), my fork of [Niko Veit’s Strata](https://github.com/Niko1221/Strata). Development now lives in its own repository. The [Linux downloads and setup guides](https://github.com/LeoStehlik/goldcrest#run-a-model) cover the Radeon 8060S (gfx1151) in my Ryzen AI Max+ 395.

- **[Muse Glimmer 1.5 30B INT4](https://github.com/LeoStehlik/goldcrest/blob/main/docs/GLIMMER_ORDER.md)** runs with DFlash-2. The [loop adapter](https://huggingface.co/skeptikaltechie/Muse-Glimmer-1.5-30B-INT4-Two-Pass-Loop-Adapter) adds a second pass and leaves the original INT4 weights untouched.
- **[Qwen4-35B-A3B](https://github.com/LeoStehlik/goldcrest/blob/main/docs/QWEN4_PREFILL.md)** runs in OpenClaw with Q8_0 weights and BF16 per-layer embeddings. On [v0.2.33](https://github.com/LeoStehlik/qwen-strix-halo/tree/main/experiments/strata-v0.2.33-2026-12-17#which-drafter-for-qwen4), the mix of cold 4K and 16K prompts averaged 1,662.9 tok/sec for prefill and 63.8 tok/sec for generation.
- **[Qwen3.8 Flash-Next](https://github.com/LeoStehlik/goldcrest/blob/main/docs/SKEPTIKAL_TECHIE.md#flash-next-t2)** runs in OpenCode with Alexey Fateev’s loop adapter set to two passes. On [one tool follow-up](https://github.com/LeoStehlik/qwen-strix-halo/tree/main/experiments/strata-v0.2.33-2026-12-17#live-checks-on-tiercel) it reused 5,915 of 5,962 input tokens and read just 47.

### What made Qwen4 faster?

- [2026.12.4 on the same hardware](https://github.com/LeoStehlik/goldcrest/tree/main/docs/bench-results/2026-12-29-qwen4-prefill) took cold 32K prefill from **1,760 to 2,044 tok/sec**. At 128K, reading time fell from **79.32 to 68.48 seconds**. The generated token IDs matched on all 131 paired requests.
- [The first round of tuning](https://github.com/LeoStehlik/qwen-strix-halo/tree/main/experiments/strata-gfx1151-2026-12-16) took cold 16K prefill from **489 to 1,537 tok/sec** on the same prompt.
- [The v0.2.32 R2 kernel](https://github.com/LeoStehlik/qwen-strix-halo/tree/main/experiments/qwen4-exact-injection-2026-12-16) cut a cold 64K request from **44.55 to 40.89 seconds**. All 40,654,080 intermediate FP32 values matched the reference bit for bit.
- On v0.2.33, [cold 64K prefill](https://github.com/LeoStehlik/qwen-strix-halo/tree/main/experiments/strata-v0.2.33-2026-12-17#64k-and-sql-checks) averaged **1,617 tok/sec**.

### How many crates?

In [one dispatch lookup](https://github.com/LeoStehlik/qwen-strix-halo/tree/main/experiments/strata-v0.2.33-2026-12-17#the-tool-turn), Qwen4 reread 5,681 tokens just to tell me there were 38 crates. The client could turn `True` into `true` and reorder the arguments. Same meaning, different text. That was enough to break the prompt cache.

We enabled [Strata’s fix](https://github.com/Niko1221/Strata/pull/9857) to keep the original argument text. How much did Qwen4 have to read? **42 tokens. Both times.** The average wait for that reply fell from 3.779 s to 0.383 s.

[Counting the first request too](https://github.com/LeoStehlik/qwen-strix-halo/tree/main/experiments/strata-v0.2.33-2026-12-17#both-requests-together), the two calls took 41.2% less time. We ran each setting twice with the same input and tool result, excluding the tool’s own runtime.

## Inference experiments

- [OpenClaw at 144K](https://github.com/LeoStehlik/openclaw-local-inference-research/blob/main/docs/findings/2026-12-16-strata-qwen4.md) shows why Qwen4 only had to read 403 new tokens after a tool call.
- [Local LLM Coding Bake-off](https://github.com/LeoStehlik/local-llm-coding-bakeoff) covers Muse Glimmer, Qwen4, Qwen3.8 Flash-Next and GLM-5.3-Flash. Replay the SQLite patches, inspect the WrenLore UI checks or see which defects each reviewer caught before voting to merge.
- [Local inference with OpenClaw](https://github.com/LeoStehlik/openclaw-local-inference-research) started with a nine-minute wait for the first reply.
- [Qwen on AMD Strix Halo](https://github.com/LeoStehlik/qwen-strix-halo) compares Strata and llama.cpp as the conversation grows.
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

I write [a blog](https://leostehlik.com/) and make videos as [Skeptikal Techie](https://skeptikaltechie.com/).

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
