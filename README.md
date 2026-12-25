# Rob Hernandez

Automation engineer in California. I train local AI models and build native software on Rust cores under [NorfBay](https://norfbay.com) and [NorfBay AI](https://norfbay.ai).

## Local AI Models

### [Dio 3.5 Unleashed](https://github.com/rmb707/dio) · 30B model for one 12 GB GPU
[GitHub](https://github.com/rmb707/dio) · [Hugging Face](https://huggingface.co/rmb707/Dio-3.5-Unleashed) · [Benchmarks & writeup](https://norfbay.ai/dio)

Built on Muse Glimmer 1.5 30B (2.5-bit GSQ-RCO, **8.30 GB** base + **0.15 GB** rank-16 LoRA) and trained for game development, with six custom RTX 30-series CUDA kernels for `llama.cpp`.

| Benchmark | Dio 3.5 | Before our training | Change |
|---|---:|---:|---:|
| MATH-500 (Levels 4–5, 60 problems) | **59 / 60** (78,738 tok) | 59 / 60 (106,524 tok) | **-26.1% tokens** |
| LiveCodeBench 2025 (60 problems) | **52 / 60** (145,236 tok) | 48 / 60 (169,026 tok) | **+4 solved, -14.1% tok** |
| LiveCodeBench 2025 — Hard (20 problems) | **15 / 20** | 10 / 20 | **+5 solved** |
| Long-context needle recall (12 GB card) | **3 / 3 at 378,537 tok** | — | Full recall, 16.1 tok/s |
| RTX 3080 Ti speed (short / 7k ctx, kernels + draft) | **49.5 / 56.6 tok/s** | 42.2 / 39.6 tok/s (stock) | **+17.2% / +42.8%** |

<sub>Single-run scores on one RTX 3080 Ti; LiveCodeBench +4 is p = 0.29 (not proof on its own). Kernels alone add +4.5% to +7.8%. Full raw runs in [`rmb707/dio`](https://github.com/rmb707/dio).</sub>

### [Riku v4](https://github.com/rmb707/riku) · 63 MB on-device English dictation model
[GitHub](https://github.com/rmb707/riku) · [Hugging Face](https://huggingface.co/rmb707/riku-en-110m) · [Try & full results](https://norfbay.ai/riku)

Fine-tuned from NVIDIA `parakeet-tdt_ctc-110m` and quantized for `sherpa-onnx` (**58 MB** download, **63 MB** unpacked, CC-BY-4.0). Runs locally with zero cloud audio and powers **PrivateFlow**, our upcoming local dictation app for Mac, Windows, and Android.

| Benchmark (600 clips, 10,690 words) | Riku v4 | Base (`parakeet-110m`) | Change |
|---|---:|---:|---:|
| Unpacked size on disk | **63 MB** | 136 MB | **-54% smaller** |
| Overall WER (all 600 clips) | **7.07%** | 9.89% | **-28.5% errors** |
| Loud noise (10 dB SNR, 2,710 words) | **8.45%** | 14.35% | **-41.1% errors** |
| Meetings (AMI headset, 2,104 words) | **7.75%** | 12.40% | **-37.5% errors** |
| Short dictation commands (384 clips) | **384 / 384** (367 exact) | — | **19% faster than v3** |

## Native Software

**[Kachd](https://github.com/rmb707/kachd)** · community chat you can self-host  
One Rust core behind six native apps: SwiftUI on iOS, iPadOS and macOS, Compose on Android, egui on Windows and Linux. Private DMs are end-to-end encrypted with OpenMLS. The [server](https://github.com/rmb707/kachd-server) is a single Rust binary (Axum + PostgreSQL 16).

**[TCG.shopping](https://tcg.shopping)** · offline trading card scanner  
Point a camera at a card and it names the exact printing out of **247,805** across **11** games. The Rust matcher compiles into the iOS and Android apps and runs in a median **5.1 ms** per camera frame.

## Also here

- [Duos](https://github.com/rmb707/Duos-Public): an iPhone-style home screen for the Galaxy Z Fold 8, in Kotlin
- [RhymeLM](https://github.com/rmb707/RhymeLM): a small language model for 16-bar rap verses
- [Go2FSR4](https://github.com/rmb707/Go2FSR4): FSR 4.1.2 on the Legion Go 2 with Secure Boot on

Built in California. More at [norfbay.com](https://norfbay.com) and [norfbay.ai](https://norfbay.ai).
