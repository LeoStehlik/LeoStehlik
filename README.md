# Hi, I’m Leo

I’m a solo founder. I work with an AI agent called Francis, sometimes in Discord, sometimes in a terminal. I got tired of explaining to a fresh session why we’d already ruled out the very thing it was suggesting.

That’s how a bloke who works alone ends up building a collaborative wiki.

**[WrenLore](https://github.com/wrenlore/wrenlore)** is a self-hosted wiki where people and their agents can read and update the same project decisions.<br>[Try the handover from Codex to OpenCode](https://wrenlore.com/examples/agent-handover/) or read [why I built it](https://leostehlik.com/why-im-building-wrenlore/).

A dashboard can look lovely and still make it impossible to see who’s holding up a release.<br>I built **[No Slop UI](https://github.com/LeoStehlik/no-slop-ui)** to help coding agents spot problems like that. [Drag the slider and find the blocked release](https://no-slop-ui.dev/compare/).

## Working with coding agents

| What went wrong? | What helps? |
| --- | --- |
| The agent says “done”. What did it actually check? | [Proof Loop](https://github.com/LeoStehlik/proof-loop) gives a second agent the acceptance criteria to check. [See a real check](https://github.com/LeoStehlik/proof-loop/blob/master/examples/demo-repo/tasks/nav-labels-proof/evidence.md). |
| I’ve corrected the same mistake three times. | [Better Every Run](https://github.com/LeoStehlik/better-every-run) lets you review a correction before it becomes a rule. [Try it](https://leostehlik.com/better-every-run/). |
| It built exactly what I asked for. Pity I was vague. | [Brief Master](https://github.com/LeoStehlik/brief-master) turns a rough request into a brief with testable outcomes. |
| The new page looks like it belongs to a different app. | [Visual DNA](https://github.com/LeoStehlik/visual-dna) extracts reusable design rules from a screenshot or URL. |
| I’ve cloned the repo. Where on earth do I start? | [Repo Tour](https://github.com/LeoStehlik/repo-tour) turns the code into a single offline HTML walkthrough. |

## Research and experiments

- **[Qwen4 vs Qwen3.8 Flash-Next](https://github.com/LeoStehlik/qwen4-vs-qwen3.8-flash-next-coding-bakeoff)**<br>Two real SQLite tickets, an hour each. Which patches passed the tests the agents never saw?
- **[Local inference with OpenClaw](https://github.com/LeoStehlik/openclaw-local-inference-research)**<br>Why did the first reply take nine minutes? I looked at what the model had to read before it could say a word.
- **Qwen on AMD Strix Halo**<br>[What went wrong with 3.6](https://github.com/LeoStehlik/qwen3.6-35b-a3b-strix-halo) and [how 3.8 runs on Strata and llama.cpp](https://github.com/LeoStehlik/qwen3.8-strix-halo).
- **[The Google Search API we scrapped](https://github.com/LeoStehlik/google-serp-egress-canary)**<br>The prototype worked. Then we priced up running it ourselves.

## Sometimes I just want the piano to come in later

[Music Edit](https://github.com/LeoStehlik/music-edit) lets you cut music to picture locally. Same mountain pass, same 30 seconds, same last chord. Listen for the difference between [the first cut](https://raw.githubusercontent.com/LeoStehlik/music-edit/main/docs/the-last-hairpin.mp3) and [the one where the camera holds the bend for another bar](https://raw.githubusercontent.com/LeoStehlik/music-edit/main/docs/the-last-hairpin-late.mp3).

<details>
<summary><strong>More tools for writing, publishing, email and dashboards</strong></summary>

- [Human Writing](https://github.com/LeoStehlik/human-writing) helps edit drafts where every story ends in a suspiciously tidy life lesson.
- [WordPress Receipts](https://github.com/LeoStehlik/wordpress-receipts) checks that a scheduled post got a WordPress ID and its public URL actually loads.
- [Outlook CLI](https://github.com/LeoStehlik/outlook-cli) searches mail and drafts replies in classic Outlook on Windows when Microsoft Graph is unavailable.
- [X Search OAuth](https://github.com/LeoStehlik/x-search-oauth) searches X from a terminal or OpenClaw using xAI.
- [Agent Freeboard](https://github.com/LeoStehlik/agent-freeboard) puts live JSON and MQTT feeds on a dashboard you can host as static files.

</details>

<details>
<summary><strong>Architecture, testing and OpenClaw maintenance</strong></summary>

- [Visual Architecture](https://github.com/LeoStehlik/visual-architecture) links diagrams back to the code behind them. [Browse the gallery](https://leostehlik.github.io/visual-architecture/).
- [Loopsmith](https://github.com/LeoStehlik/loopsmith) turns recurring mistakes into test cases so you can compare two versions of an agent.
- [Autoresearch Loop](https://github.com/LeoStehlik/autoresearch-loop) tries one change at a time, measures it and rolls back failed attempts within a fixed budget.
- [OpenClaw Health](https://github.com/LeoStehlik/openclaw-health) checks a workspace for stale instructions, oversized startup files and scheduled jobs that can fail quietly.

</details>

<details>
<summary><strong>Earlier work on agent memory</strong></summary>

- [Sovereign Brain](https://github.com/LeoStehlik/decoupled-agent-memory) traced an agent’s answers back to notes and logs. [Why we stopped using it](https://leostehlik.com/rip-sovereign-brain-we-built-it-then-stopped-needing-it/).
- [Wake-up Memory](https://github.com/LeoStehlik/agents-compact-wakeup-memory) gives a fresh session a short list of priorities and blockers.
- [AutoDream](https://github.com/LeoStehlik/openclaw-autodream) is a nightly prompt for finding decisions buried in daily logs.
- [Skeptical Retrieval](https://github.com/LeoStehlik/openclaw-skeptical-retrieval) weighs the age of a note when ranking search results.
- [Memory Recall Stats](https://github.com/LeoStehlik/memory-recall-stats) shows how to track which retrieved notes actually helped.
- [Manual Dream Cycle](https://github.com/LeoStehlik/manual-dream-cycle) tests whether an earlier reflection changes a later decision.

</details>

[Leo’s blog](https://leostehlik.com/) · [Skeptikal Techie](https://skeptikaltechie.com/)
