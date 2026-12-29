# Hi, I’m Leo

I build software with Francis, my AI agent. Including the bits he runs on.\
We disagree quite a bit. I insist on it.

## Skeptikal Techie builds

[**Goldcrest**](https://github.com/LeoStehlik/goldcrest) is my inference engine for AMD Strix Halo. You might know it as Skeptikal Strata. I build and test it on Tiercel, my Ryzen AI Max+ 395 with 128 GB of unified memory.

On that one box, **Qwen4 Q8_0 + BF16 PLE** reads [32,768 tokens in 16.03 seconds](https://github.com/LeoStehlik/goldcrest/blob/main/docs/QWEN4_PREFILL.md). That’s **2,044 tok/sec**. At 131,072 tokens we got **10.84 seconds** back.

**Muse Glimmer 1.5 30B INT4** runs on the Radeon 8060S with DFlash-2. I trained a [two-pass loop adapter](https://huggingface.co/skeptikaltechie/Muse-Glimmer-1.5-30B-INT4-Two-Pass-Loop-Adapter) on this box. [Linux setup](https://github.com/LeoStehlik/goldcrest/blob/main/docs/GLIMMER_ORDER.md#install).

I ran Francis on Discord with Qwen4 via OpenClaw. Back on v0.2.33, [cold 64K prefill](https://github.com/LeoStehlik/qwen-strix-halo/tree/main/experiments/strata-v0.2.33-2026-12-17#64k-and-sql-checks) averaged **1,617 tok/sec**.

In [one tool-call test](https://github.com/LeoStehlik/qwen-strix-halo/tree/main/experiments/strata-v0.2.33-2026-12-17#the-tool-turn), Qwen4 reread 5,681 tokens just to tell me there were 38 crates. We kept the original argument text and ran the test twice more. **42 tokens. Both bloody times.** The average wait for that reply fell from 3.779 s to 0.383 s.

In an earlier [live Discord chat](https://github.com/LeoStehlik/openclaw-local-inference-research/blob/main/docs/findings/2026-12-16-strata-qwen4.md), Strata read 143,066 tokens cold at **1,400 tok/sec**. Across the next seven requests it reused **98.8%** of 1,076,679 input tokens. Those seven prefills took **12.53 seconds** in total.

In my [Local LLM Coding Bake-off](https://github.com/LeoStehlik/local-llm-coding-bakeoff), Glimmer, **Qwen3.8 Flash-Next** two-pass and Qwen4 all scored **27/29** on two SQLite tickets. The fastest decoder finished last.

[Goldcrest builds and setup](https://github.com/LeoStehlik/goldcrest#run-a-model) · [How we got here](https://github.com/LeoStehlik/LeoStehlik/blob/main/PROJECTS.md#what-made-qwen4-faster) · [Verify v0.2.33](https://github.com/LeoStehlik/qwen-strix-halo/tree/main/experiments/strata-v0.2.33-2026-12-17#verify-the-results)

## Other projects

**[WrenLore](https://github.com/wrenlore/wrenlore)** is a self-hosted wiki Francis and I can both edit. I got tired of explaining yesterday’s decisions to a fresh session.

**[No Slop UI](https://github.com/LeoStehlik/no-slop-ui)** helps coding agents design interfaces. [Can you spot the blocked release?](https://no-slop-ui.dev/compare/)

**[Music Edit](https://github.com/LeoStehlik/music-edit)** lets me cut music to my motorbike footage. Sometimes I just want the piano to come in a bar later.

[All projects](https://github.com/LeoStehlik/LeoStehlik/blob/main/PROJECTS.md) · [Blog](https://leostehlik.com/) · [Skeptikal Techie](https://skeptikaltechie.com/)
