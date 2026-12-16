# Hi, I’m Leo

I’ve spent 30 years in the tech business. These days I build software with Francis, my AI agent. We disagree quite a bit.\
I insist on it.

## Skeptikal Techie builds

I maintain [two Linux builds of Strata](https://github.com/LeoStehlik/Strata) for AMD Strix Halo. I run both on a Ryzen AI Max+ 395 with 128 GB of unified memory.

**Qwen4 Q8_0 + BF16 PLE** powers Francis on Discord via OpenClaw. We took [cold 16K prefill](https://github.com/LeoStehlik/qwen3.8-strix-halo/tree/main/experiments/strata-gfx1151-2026-12-16) from 489 to 1,537 tokens/s. In a live chat, Strata hit **1,400 tokens/s** on a cold 143,066-token prompt.

Across the next seven requests, Strata reused **98.8%** of 1,076,679 input tokens. Prefill took **12.53 seconds** in total.

**Qwen3.8 Flash-Next** runs a two-pass loop for coding in OpenCode. My [SQLite bake-off](https://github.com/LeoStehlik/qwen4-vs-qwen3.8-flash-next-coding-bakeoff) measures time to a working patch.

[Downloads](https://github.com/LeoStehlik/Strata/releases/latest) · [Live OpenClaw trace](https://github.com/LeoStehlik/openclaw-local-inference-research/blob/main/docs/findings/2026-12-16-strata-qwen4.md)

## Other projects

**[WrenLore](https://github.com/wrenlore/wrenlore)** is a self-hosted wiki Francis and I can both edit. I got tired of explaining yesterday’s decisions to a fresh session.

**[No Slop UI](https://github.com/LeoStehlik/no-slop-ui)** helps coding agents design interfaces. [Can you spot the blocked release?](https://no-slop-ui.dev/compare/)

**[Music Edit](https://github.com/LeoStehlik/music-edit)** lets me cut music to my motorbike footage. Sometimes I just want the piano to come in a bar later.

[All projects](https://github.com/LeoStehlik/LeoStehlik/blob/main/PROJECTS.md) · [Blog](https://leostehlik.com/) · [Skeptikal Techie](https://skeptikaltechie.com/)
