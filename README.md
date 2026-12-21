<!-- Original static artwork; no external badges, analytics, or build step required. -->
![Hafiz Ahmed — Research Console: ML systems and scientific AI at UCAS / IHEP](./assets/research-console.svg)

# Hafiz Ahmed · A. A. Mustofa

I’m a PhD student at the University of Chinese Academy of Sciences (UCAS), doing research at the Institute of High Energy Physics (IHEP) in Beijing. I build and test efficient ML systems for scientific workloads. I’m especially interested in which results carry over when the model, hardware, or workload changes.

[Interactive portfolio](https://hafizabc77.github.io/) · [Publications](https://hafizabc77.github.io/#publications) · [ORCID](https://orcid.org/0009-0009-4363-9342) · [LinkedIn](https://www.linkedin.com/in/hafizabc77/)

## Start here: AutoDeploy for high-energy physics

> **10.4× faster inference** than eager PyTorch for Particle Transformer on an NVIDIA V100: **0.972 ms** at batch size 1 with FP16 TensorRT and equal measured accuracy. AutoDeploy chose FP32 for ParticleNet instead because FP16 hurt background rejection.

I built AutoDeploy to recommend deployment configurations from past benchmarks, rather than tune every model from scratch. The contrast between those two models is what I find interesting: a fast configuration is only useful if it preserves the physics you care about.

[First-author paper](https://doi.org/10.1007/s41605-026-00734-w) · [Interactive benchmark walkthrough](https://hafizabc77.github.io/#case/autodeploy)

## What I’m working on

**01 / Efficient LLM inference.** I use vLLM to study when speculative decoding pays off. The question I care about is how draft length and request concurrency change the answer, not just how many draft tokens are accepted. [Explore the decoding case study](https://hafizabc77.github.io/#case/decoding).

**02 / AI for experimental physics.** I used Bayesian optimization to improve triggerless gamma-ray-burst detection for LHAASO-WCDA and contributed to lossless synchrotron image compression on a GPU–CPU–FPGA pipeline. [LHAASO paper](https://doi.org/10.1051/epjconf/202533701330) · [Compression paper](https://doi.org/10.1007/s41605-024-00490-9).

**03 / Curiosity and Curiosa.** In my independent research, I’m exploring when an AI assistant should spend its next search on a second source rather than follow up on what it already found. I’m also interested in how models learn and generalize when conditions change. [Research overview](https://hafizabc77.github.io/#case/curiosity).

## On GitHub

The [portfolio source](https://github.com/hafizabc77/hafizabc77.github.io) includes browser-based demos for heterogeneous deployment, speculative decoding, and detector data. The demos explain the projects; the papers are the source for measured results.

I’m happy to talk about efficient inference, reproducible benchmarks, or AI for physics. Reach me through [my portfolio](https://hafizabc77.github.io/#contact) or [LinkedIn](https://www.linkedin.com/in/hafizabc77/).

<sub>Away from the terminal: football. COYS.</sub>
