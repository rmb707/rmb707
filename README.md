# Rob Hernandez

Automation engineer. I build local AI models and native software on Rust cores under [NorfBay](https://norfbay.com) and [NorfBay AI](https://norfbay.ai).

## What I'm shipping

**[Dio 3.5](https://github.com/rmb707/dio)** · 30B local model for game development  
Built on Muse Glimmer 1.5 and squeezed to run on one 12 GB graphics card (8.4 GB on the card). Includes six custom RTX 30-series CUDA kernels for llama.cpp (+4–8% alone; 49–57 tok/s with the draft model on an RTX 3080 Ti). Training code, kernels and raw runs are on GitHub, [weights on Hugging Face](https://huggingface.co/rmb707/Dio-3.5-Unleashed) and the full writeup at [norfbay.ai/dio](https://norfbay.ai/dio).

**[Riku](https://github.com/rmb707/riku)** · 63 MB on-device English dictation model  
Runs locally with sherpa-onnx (58 MB download, 63 MB unpacked) at 7.07% WER across 600 clips — 28.5% fewer errors than the base model and 8.45% WER in 10 dB noise. CC-BY-4.0 licensed, with [weights on Hugging Face](https://huggingface.co/rmb707/riku-en-110m) and results at [norfbay.ai/riku](https://norfbay.ai/riku). Powers **PrivateFlow**, our upcoming local dictation app for Mac, Windows and Android.

**[Kachd](https://github.com/rmb707/kachd)** · community chat you can self-host  
One Rust core behind six native apps: SwiftUI on iOS, iPadOS and macOS, Compose on Android, egui on Windows and Linux. Private DMs are end-to-end encrypted with OpenMLS. The [server](https://github.com/rmb707/kachd-server) is a single Rust binary (Axum + PostgreSQL 16) that you can run yourself.

**[TCG.shopping](https://tcg.shopping)** · trading card scanner  
Point a camera at a card and it names the exact printing out of 247,805 across 11 games. The matcher is Rust, compiled into the iOS and Android apps, and takes a median 5.1 ms per camera frame.

## Also here

- [Duos](https://github.com/rmb707/Duos-Public): an iPhone-style home screen for the Galaxy Z Fold 8, in Kotlin
- [RhymeLM](https://github.com/rmb707/RhymeLM): a small language model for 16-bar rap verses
- [Go2FSR4](https://github.com/rmb707/Go2FSR4): FSR 4.1.2 on the Legion Go 2 with Secure Boot on

Built in California. More at [norfbay.com](https://norfbay.com) and [norfbay.ai](https://norfbay.ai).
