# Peirui Liu (Erwin Liu) · 刘培锐

I'm a computer science undergraduate at Shanghai Jiao Tong University (SJTU) and an undergraduate research assistant at the Sustainable Architecture and Intelligence Laboratory (SAIL). I came to computer science from clinical medicine. My interests are computer systems, computer architecture, and efficient LLM inference.

[Research homepage](https://okazaki-yumemi.github.io/research/) · [Blog](https://okazaki-yumemi.github.io/) · [Email](mailto:lpr2333@sjtu.edu.cn)

## What I'm working on

- **Speculative decoding and MoE serving.** I study how expert placement, caching, and offloading interact with speculative decoding, with a focus on numerical behavior, correctness, and end-to-end performance.
- **GPU memory and inference runtimes.** I'm exploring how CUDA Graphs and the KV cache compete for memory, and how that trade-off affects concurrency and serving performance under a fixed GPU memory budget.
- **Low-bit MoE for on-device inference.** I'm exploring how far expert weights can be compressed while preserving model behavior, and how the weight representation affects memory traffic and execution on edge hardware.

I have a manuscript on LLM inference systems under review. I write about papers and coursework on my blog, including [notes on MoEQuant](https://okazaki-yumemi.github.io/note-20261113-be9192dc.html).

## Selected public work

| Project | What's in it |
| --- | --- |
| [CS336](https://github.com/Okazaki-Yumemi/CS336) | Self-study implementations and notes for Stanford's *Language Modeling from Scratch*. |
| [PKU-Ai-Infra](https://github.com/Okazaki-Yumemi/PKU-Ai-Infra) | GPU kernel exercises and profiling work with CUDA, Triton, and TileLang. |
| [CUDA Programming Guide in Simplified Chinese](https://github.com/Okazaki-Yumemi/CUDA_PROGRAMMING_GUIDE_simplified-Chinese) | An unofficial translation and visual companion to NVIDIA's guide. |
| [WeKnora #4977](https://github.com/Tencent/WeKnora/pull/4977) | Merged contribution supporting OIDC and frontend navigation for deployments under a URL subpath. |
| [MyRustLearningRoute](https://github.com/Okazaki-Yumemi/MyRustLearningRoute) | Exercises and notes from learning Rust for systems programming. |

## Technical background

- **Programming** · C, C++, Python, and Java. Currently learning Rust.
- **GPU and ML systems** · CUDA, PyTorch, Triton, TileLang, and vLLM.
- **Systems tools** · Linux, Bash, Git, and CMake.

My self-study includes Berkeley CS61A/B/C, CSAPP, Stanford CS336, and hands-on AI infrastructure coursework. I hope to pursue a PhD in computer systems and computer architecture.

*My GitHub handle is a nod to Yumemi Okazaki (岡崎夢美).*
