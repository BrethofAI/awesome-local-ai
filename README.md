# awesome-local-ai

> Curated list of AI tools that run **100% on your machine** — no cloud, no telemetry, no "local-ish" setups that secretly phone home.

Maintained by [Brethof AI](https://brethof.ai). Companion to
[awesome-llms-txt](https://github.com/BrethofAI/awesome-llms-txt) and
[awesome-private-ai](https://github.com/BrethofAI/awesome-private-ai).

## Why this list exists

The phrase "local-first" has been stretched to mean almost anything in
2026. Lots of tools advertise on-device AI but then call out to remote
APIs for "complex" prompts, sync your data to a "private" cloud bucket,
or ship telemetry that re-introduces every privacy problem the local
mode was meant to solve.

This list applies a strict rule: **the tool must perform inference on
hardware you own and not transmit prompts, embeddings, or audio off
that hardware during normal use.** Optional cloud features (like model
download or update checks) are fine; mandatory ones disqualify.

Where a tool is partially-local (e.g. ships a fully-local mode but
defaults to cloud), we say so explicitly. Every link is checked — a
CI-style sweep cuts entries whose URL 404s.

## Inclusion rules

To be listed:

- It runs on the user's own hardware — inference on a CPU, GPU, NPU or
  local accelerator, or a component of a local AI stack (vector store,
  memory, embeddings, training).
- No mandatory account just to use it offline.
- Source code or signed binaries — verifiable provenance.
- A real artefact you can install today, not a "coming soon" page.

And it has to be one of the best of its kind. We would rather leave a good
tool out than fill the list; everything else has a place in
[The Global Almanac](https://theglobalalmanac.com/). 🆕 marks a listing from
the last 60 days, and our weekly check looks for links that died and
projects that stopped.

<!-- github-only -->
## Legend

- 🐧 Linux · 🪟 Windows · 🍎 macOS · 📱 iOS / Android · 🌐 Web (in-browser)
- 🔓 open source · 🔒 closed source
- 🆓 free for personal · 💰 paid · 🆓💰 free + paid tiers
- 🐍 Python · 🦀 Rust · 🐹 Go · ⚙️ C/C++ · 🟦 TypeScript / JS
- 🆕 new — listed in the last 60 days
<!-- /github-only -->

<!-- LIST:START -->
## Contents

- [Inference Runtimes](#inference-runtimes) (11)
- [Desktop Chat Apps](#desktop-chat-apps) (3)
- [Voice — Speech-to-Text](#voice-—-speech-to-text) (11)
- [Voice — Text-to-Speech](#voice-—-text-to-speech) (4)
- [Image Generation](#image-generation) (4)
- [Video Generation](#video-generation) (1)
- [Code Assistants](#code-assistants) (3)
- [Local Agents](#local-agents) (2)
- [Vector Databases](#vector-databases) (6)
- [Embeddings](#embeddings) (3)
- [Training & Fine-tuning](#training--fine-tuning) (4)
- [Local Search & RAG](#local-search--rag) (6)
- [Hardware-Specific Runtimes](#hardware-specific-runtimes) (4)

<!-- The list below is generated from entries/*.yaml by scripts/gen_awesome_readme.py. Edit the YAML, not this section. -->

## Inference Runtimes

Engines that load LLMs, vision models, and other neural networks for inference on your hardware.

- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — 🐧 🪟 🔓 🆓 🐍  
  Fast quantised-LLM inference on consumer NVIDIA GPUs, with preliminary ROCm support for recent AMD GPUs (RDNA 3 and newer); successor to ExLlamaV2 (archived by its author). Serve it with [TabbyAPI](https://github.com/theroyallab/tabbyAPI).  
  <sub>★ 1.9k · v1.7.0 (2026-12-04)</sub>
- **[Jan](https://jan.ai)** — 🐧 🪟 🍎 🔓 🆓 🟦  
  Open-source ChatGPT alternative. Bundles llama.cpp + a clean UI.
- **[KoboldCpp](https://github.com/LostRuins/koboldcpp)** — 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Single-binary llama.cpp wrapper with KoboldAI UI for chat, story-writing, RP.  
  <sub>★ 12.5k · v1.126.1 (2026-12-04)</sub>
- **[llama-swap](https://github.com/mostlygeek/llama-swap)** — 🐧 🪟 🍎 🔓 🆓 🐹  
  One Go binary and one config file that hot-swaps models on demand in front of llama.cpp, vLLM, stable-diffusion.cpp, ComfyUI and other local servers, behind a single OpenAI/Anthropic-compatible endpoint. MIT.  
  <sub>★ 6.4k · v279 (2026-12-04)</sub>
- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Reference C++ implementation for running LLaMA-family and other transformer models with GGUF quantization. Powers most of the others in this section.  
  <sub>★ 138k · v1.1.1 (2026-12-04)</sub>
- **[llamafile](https://github.com/mozilla-ai/llamafile)** — 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Mozilla's one-file LLM: model and llama.cpp runtime in a single executable that runs on Linux, Windows and macOS without an install.  
  <sub>★ 26.8k · 0.10.7 (2026-12-04)</sub>
- **[LM Studio](https://lmstudio.ai/download)** — 🐧 🪟 🍎 🔒 🆓 ⚙️  
  Polished desktop app for discovering, downloading and running local LLMs (llama.cpp and MLX engines), with an OpenAI-compatible server, the lms CLI and the headless llmster daemon. Free for personal and commercial use. Its sibling app Bionic is an agent with optional paid cloud models (account needed only for those).
- **[LocalAI](https://localai.io)** — 🐧 🪟 🍎 🔓 🆓 🐹  
  Self-hosted, OpenAI-compatible inference server. Text, image, audio, embeddings — all on your machine.
- **[Ollama](https://ollama.com)** — 🐧 🪟 🍎 🔓 🆓 🐹  
  Single-binary server with a built-in model library. Pull, run, and swap models with one command.
- **[SGLang](https://github.com/sgl-project/sglang)** — 🐧 🍎 🔓 🆓 🐍  
  Fast serving framework for LLMs, VLMs and diffusion models (built-in SGLang Diffusion), with RadixAttention prefix caching and structured output. NVIDIA, AMD, Intel, TPU and Apple Silicon.  
  <sub>★ 39.5k · v1.0.0 (2026-12-04)</sub>
- **[vLLM](https://docs.vllm.ai)** — 🐧 🔓 🆓 🐍  
  High-throughput inference engine with PagedAttention. Designed for serving, not desktop chat — pair with Open WebUI or LiteLLM.

## Desktop Chat Apps

GUI applications wrapping a local runtime in a chat interface.

- **[Anything LLM](https://anythingllm.com)** — 🐧 🪟 🍎 🔓 🆓 🟦  
  Workspace-style chat with built-in RAG. Works fully offline with a local LLM provider.
- **[LibreChat](https://github.com/LibreChat-AI/LibreChat)** — 🆕 🐧 🪟 🍎 🌐 🔓 🆓 🟦  
  Self-hosted chat platform for several people, with agents, MCP and shared projects. Connects local models next to cloud ones, so pick a local endpoint to stay offline.
- **[Open WebUI](https://openwebui.com)** — 🐧 🪟 🍎 🌐 🔓 🆓 🐍  
  Self-hosted ChatGPT-style web UI. Pair with Ollama or any OpenAI-compatible local server. Source-available under the Open WebUI License (BSD-style plus a branding clause).

## Voice — Speech-to-Text

- **[Brethof Voice Pro](https://brethof.ai/voice/)** — 🐧 🪟 🔒 💰  
  Voice-to-text, translation and subtitles, all on your own computer: transcription in 30 languages plus 22 Chinese dialects (Qwen3-ASR 0.6B / 1.7B), offline translation across 38 languages (Hunyuan MT2), text / SRT / VTT subtitles whose timings survive translation, and a voice keyboard that types into any app — the transcript or its translation. Listens to the microphone, a file, or system audio; runs on CPU or any Vulkan 1.2+ GPU (NVIDIA, AMD, Intel). Voice training from your own corrections and an MCP server for agents come with a paid licence; 14-day trial. Network use is a licence check, an update check and the model downloads you start — no audio, no text. Disclosure: maintained by us.
- **[Buzz](https://github.com/chidiwilliams/buzz)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Desktop app that transcribes and translates audio offline with Whisper (whisper.cpp with Vulkan, CUDA, Apple Silicon). Handles live microphone input, files and folders, speaker identification, and exports TXT/SRT/VTT. MIT.  
  <sub>★ 23.3k · v1.4.5 (2026-08-23)</sub>
- **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Whisper reimplemented on CTranslate2, up to 4x faster than openai/whisper at the same accuracy with less memory, plus 8-bit quantisation on CPU and GPU. The engine under WhisperX and RealtimeSTT. MIT.  
  <sub>★ 27.3k · v1.2.1 (2025-10-31)</sub>
- **[Handy](https://github.com/cjpais/Handy)** — 🐧 🪟 🍎 🔓 🆓 🦀  
  Free, open-source push-to-talk dictation into any app, working completely offline with Whisper or Parakeet models.  
  <sub>★ 41.6k · v0.10.2 (2026-11-24)</sub>
- **[Moonshine](https://github.com/moonshine-ai/moonshine)** — 🐧 🪟 🍎 📱 🔓 🆓 🐍  
  Very low-latency streaming speech-to-text for on-device use; no account or API key. Code and default models MIT (legacy non-English models are non-commercial).  
  <sub>★ 11.7k · v0.1.6 (2026-11-06)</sub>
- **[NVIDIA Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Fast multilingual ASR model (CC-BY-4.0). Run it locally with [onnx-asr](https://github.com/istupakov/onnx-asr), [parakeet-mlx](https://github.com/senstella/parakeet-mlx) or NVIDIA NeMo.
- **[OpenAI Whisper](https://github.com/openai/whisper)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Reference Python implementation. Accurate but slower than the C++ ports; useful when you need the exact research behaviour.  
  <sub>★ 114.4k · v20250625 (2025-06-26)</sub>
- **[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)** — 🐧 🪟 🍎 📱 🔓 🆓 ⚙️  
  Offline speech toolkit from the Next-gen Kaldi team, on onnxruntime with no internet: streaming and file STT, TTS, VAD, diarization, keyword spotting and speech enhancement on Linux, Windows, macOS, Android, iOS and Raspberry Pi. Apache-2.0.  
  <sub>★ 16.5k · v2.0.3 (2026-11-22)</sub>
- **[VibeVoice](https://github.com/microsoft/VibeVoice)** — 🐧 🔓 🆓 🐍  
  Microsoft's MIT-licensed voice models: VibeVoice-ASR (long-form transcription with speaker labels, 50+ languages, streaming variant) and a realtime 0.5B TTS.  
  <sub>★ 57.7k · last push 2026-10-08</sub>
- **[Whisper.cpp](https://github.com/ggml-org/whisper.cpp)** — 🐧 🪟 🍎 📱 🔓 🆓 ⚙️  
  C++ port of OpenAI Whisper with GGUF quantization. Runs on CPU, Metal, CUDA, Vulkan.  
  <sub>★ 56k · v1.9.6 (2026-11-23)</sub>
- **[WhisperX](https://github.com/m-bain/whisperX)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  faster-whisper plus forced alignment, voice-activity detection, and speaker diarization.  
  <sub>★ 26.6k · v3.8.6 (2026-05-25)</sub>

## Voice — Text-to-Speech

- **[Kokoro](https://huggingface.co/hexgrad/Kokoro-82M)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Tiny 82M-param TTS model (Apache-2.0), surprisingly natural for the size and fine on low-end hardware. Run it with [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) (OpenAI-compatible server) or [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx).
- **[Kyutai Pocket TTS](https://github.com/kyutai-labs/pocket-tts)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Lightweight TTS from Kyutai built to run on a CPU, no GPU PyTorch needed. Code MIT, weights CC-BY-4.0.  
  <sub>★ 10.5k · v4.0.1 (2026-10-21)</sub>
- **[Piper](https://github.com/OHF-Voice/piper1-gpl)** — 🐧 🪟 🍎 📱 🔓 🆓 ⚙️  
  Fast neural TTS, dozens of voices and languages, built for Raspberry Pi-class hardware. Development moved from rhasspy/piper (archived) to the Open Home Foundation; now GPL-3.0.  
  <sub>★ 6.6k · v1.9.0 (2026-12-03)</sub>
- **[VoxCPM2](https://github.com/OpenBMB/VoxCPM)** — 🐧 🍎 🔓 🆓 🐍  
  Multilingual TTS with voice design and cloning from OpenBMB; Apache-2.0 code and weights. pip install voxcpm.  
  <sub>★ 43.7k · 2.0.3 (2026-05-11)</sub>

## Image Generation

- **[ComfyUI](https://github.com/Comfy-Org/ComfyUI)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Node-graph workflow editor for diffusion models. Powers most modern local image and video pipelines.  
  <sub>★ 150.3k · v0.47.0 (2026-12-02)</sub>
- **[Forge Classic / Neo](https://github.com/Haoming02/sd-webui-forge-classic)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  The maintained continuation of lllyasviel's Forge (the original has not moved since mid-2025). Low-VRAM A1111-style UI; the default Neo branch adds newer model support. AGPL-3.0.  
  <sub>★ 2k · 2.33.1 (2026-12-05)</sub>
- **[InvokeAI](https://invoke.ai)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Pro-grade image-generation app with a layer-based canvas, inpainting and node workflows (FLUX, SDXL and more). Apache-2.0 and community-maintained since the founding team joined Adobe and the hosted service shut down (Oct 2025).
- **[Stability Matrix](https://github.com/LykosAI/StabilityMatrix)** — 🆕 🐧 🪟 🍎 🔓 🆓  
  Installs and updates ComfyUI and other image UIs, and lets them share one models folder.

## Video Generation

- **[WanGP](https://github.com/deepbeepmeep/WanGP)** — 🐧 🪟 🍎 source-available 🆓 🐍  
  Low-VRAM video, image and audio generator for consumer GPUs ("for the GPU Poor"), covering Wan 2.1/2.2, LTX-2, Hunyuan Video, Qwen Image, Z-Image, Flux and Qwen3 TTS in one web UI. Formerly Wan2GP.  
  <sub>★ 12.7k · manager-v0.1.22 (2026-12-01)</sub>

## Code Assistants

- **[Kilo Code](https://kilo.ai/)** — 🆕 🐧 🪟 🍎 🔓 🆓 💰 🟦  
  Open-source coding agent for VS Code, JetBrains and the terminal. Works with local models through Ollama or LM Studio; its own hosted models are optional.
- **[Llama.vim](https://github.com/ggml-org/llama.vim)** — 🐧 🪟 🍎 🔓 🆓  
  Vim/Neovim plugin for fill-in-the-middle completions and instruction-based editing from a local llama.cpp server. No cloud.  
  <sub>★ 2.2k · v0.1.0 (2026-08-24)</sub>
- **[OpenCode](https://opencode.ai)** — 🆕 🐧 🪟 🍎 🔓 🆓  
  MIT-licensed coding agent for the terminal and desktop. Finds local Ollama, LM Studio and vLLM servers by itself, so it can run fully on your own models; cloud providers are optional.

## Local Agents

- **[goose](https://github.com/aaif-goose/goose)** — 🐧 🪟 🍎 🔓 🆓 🦀  
  General-purpose agent (desktop app, CLI and API) that runs on your machine, with 70+ MCP extensions. Use Ollama for a fully local setup. A Linux Foundation (Agentic AI Foundation) project, formerly block/goose. Apache-2.0.  
  <sub>★ 57.4k · v1.62.0 (2026-12-04)</sub>
- **[Open Interpreter](https://github.com/openinterpreter/openinterpreter)** — 🐧 🪟 🍎 🔓 🆓 🦀  
  Rewritten in 2026 as a Rust coding agent (a fork of OpenAI's Codex) for open models. Fully local with --oss and Ollama or LM Studio as the provider.  
  <sub>★ 69k · rust-v0.0.70 (2026-12-04)</sub>

## Vector Databases

- **[Chroma](https://github.com/chroma-core/chroma)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Open-source (Apache-2.0) embedding database. Use it in-process with on-disk persistence (pip install chromadb) or as a local server (chroma run); Chroma Cloud is optional.  
  <sub>★ 29.8k · 1.5.9 (2026-05-05)</sub>
- **[Faiss](https://github.com/facebookresearch/faiss)** — 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Library for similarity search. The retrieval engine inside many of the others.  
  <sub>★ 42.1k · v1.16.1 (2026-12-04)</sub>
- **[LanceDB](https://github.com/lancedb/lancedb)** — 🐧 🪟 🍎 🔓 🆓 🦀  
  Embedded vector database on the Lance columnar format. Runs in-process (Python, TypeScript, Rust) on local disk or object storage, with no server.  
  <sub>★ 12k · v0.42.1 (2026-11-30)</sub>
- **[pgvector](https://github.com/pgvector/pgvector)** — 🆕 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Vector search inside PostgreSQL: exact and approximate nearest-neighbour search next to the rest of your data.
- **[Qdrant](https://qdrant.tech)** — 🐧 🪟 🍎 🔓 🆓 🦀  
  High-performance vector DB. Self-host the open-source binary.
- **[sqlite-vec](https://github.com/asg017/sqlite-vec)** — 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Vector-search extension for SQLite that runs anywhere SQLite does (desktop, mobile, WASM), giving you a single-file local vector store. Pre-1.0 (alpha releases).  
  <sub>★ 8.3k · v0.1.9 (2026-03-31)</sub>

## Embeddings

- **[BGE](https://github.com/FlagOpen/FlagEmbedding)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  BAAI's BGE family. Strong English + multilingual variants. Run via llama.cpp, sentence-transformers, or fastembed.  
  <sub>★ 12.4k · v1.4.2 (2026-08-24)</sub>
- **[fastembed](https://github.com/qdrant/fastembed)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Lightweight CPU-friendly embedding library by Qdrant.  
  <sub>★ 3.3k · v0.9.1 (2026-10-24)</sub>
- **[Sentence Transformers](https://www.sbert.net)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Reference Python library for sentence + paragraph embeddings.

## Training & Fine-tuning

- **[AI Toolkit (Ostris)](https://github.com/ostris/ai-toolkit)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Training toolkit with a web UI for LoRAs and fine-tunes of diffusion models (FLUX.1/2, Qwen-Image, Z-Image, SDXL, Wan 2.x, LTX-2 and more). Works on consumer GPUs; Apple Silicon is experimental.  
  <sub>★ 12.8k · last push 2026-12-07</sub>
- **[Axolotl](https://github.com/axolotl-ai-cloud/axolotl)** — 🐧 🔓 🆓 🐍  
  Config-driven fine-tuning framework. LoRA, QLoRA, full fine-tunes.  
  <sub>★ 12.8k · v0.21.1 (2026-10-27)</sub>
- **[MLX](https://github.com/ml-explore/mlx)** — 🍎 🐧 🔓 🆓 🐍  
  Apple's array/ML framework, native on Apple Silicon (unified memory, Metal), with CUDA and CPU backends on Linux. Train and infer without CUDA workarounds on M-series Macs.  
  <sub>★ 29.4k · v0.32.5 (2026-11-25)</sub>
- **[Unsloth](https://unsloth.ai)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Open-source desktop app and Python library to run and fine-tune models locally (LLMs, vision, TTS, diffusion, embeddings). Training is about 2x faster with up to 70% less VRAM; NVIDIA, AMD and Intel GPUs or CPU.

## Local Search & RAG

- **[Docling](https://github.com/docling-project/docling)** — 🆕 🐧 🪟 🍎 🔓 🆓 🐍  
  Turns PDF, Office, HTML, images and audio into clean Markdown or JSON for your RAG pipeline, with page layout, reading order and tables kept.
- **[LlamaIndex](https://github.com/run-llama/llama_index)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Toolkit for building RAG pipelines. Works fully offline with local models + vector DBs.  
  <sub>★ 53.2k · v0.14.26 (2026-11-13)</sub>
- **[Open Notebook](https://github.com/lfnovo/open-notebook)** — 🆕 🐧 🪟 🍎 🌐 🔓 🆓 🟦  
  Self-hosted alternative to NotebookLM: collect sources, chat with them and turn them into podcasts. Fully local when paired with a local model provider.
- **[PrivateGPT](https://github.com/zylon-ai/private-gpt)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Open-source API layer for private AI apps on local models: messages API, document ingestion, RAG with citations, tools and MCP. Does not run models itself; point it at Ollama, llama.cpp or vLLM. Built-in workbench UI at /ui.  
  <sub>★ 57.7k · v1.0.1 (2026-06-18)</sub>
- **[SearXNG](https://github.com/searxng/searxng)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Self-hosted meta-search engine. Pair with a local LLM for an offline Perplexity-style assistant.  
  <sub>★ 40.3k · last push 2026-12-06</sub>
- **[Vane (formerly Perplexica)](https://github.com/ItzCrazyKns/Vane)** — 🐧 🪟 🍎 🔓 🆓 🟦  
  Privacy-focused AI answering engine that runs entirely on your own hardware: SearXNG search plus a local LLM via Ollama.  
  <sub>★ 38.4k · v1.12.2 (2026-04-10)</sub>

## Hardware-Specific Runtimes

- **[Lemonade](https://github.com/lemonade-sdk/lemonade)** — 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Local AI server tuned by AMD engineers for Ryzen AI NPUs, Radeon and Strix Halo. Serves chat, coding, speech and image models over OpenAI, Anthropic and Ollama APIs, and also runs on other PCs. Apache-2.0.  
  <sub>★ 6.4k · v2026.50.7 (2026-12-06)</sub>
- **[MLX LM](https://github.com/ml-explore/mlx-lm)** — 🍎 🔓 🆓 🐍  
  Apple's LLM runtime on MLX for Apple Silicon. Generate, quantise, serve and LoRA/full-fine-tune Hugging Face models (pip install mlx-lm); the engine behind LM Studio's MLX backend.  
  <sub>★ 7.9k · v0.32.2 (2026-10-16)</sub>
- **[NVIDIA TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)** — 🐧 🔓 🆓 🐍  
  NVIDIA's open-source (Apache-2.0) LLM inference library for NVIDIA GPUs, Ampere to Blackwell, data-center and RTX. Linux only (x86_64 / aarch64); the fastest CUDA path for many models.  
  <sub>★ 15.2k · v1.3.0 (2026-11-20)</sub>
- **[OpenVINO](https://github.com/openvinotoolkit/openvino)** — 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Intel's inference toolkit. CPU, iGPU, dGPU (Arc), and NPU support for Intel laptops.  
  <sub>★ 13.8k · 2026.5.0 (2026-11-30)</sub>

<!-- LIST:END -->

## Related work

- **[awesome-llms-txt](https://github.com/BrethofAI/awesome-llms-txt)** — Tools that publish `llms.txt` for agent discovery.
- **[awesome-private-ai](https://github.com/BrethofAI/awesome-private-ai)** — Privacy-first AI more broadly (some on this list, plus privacy-respecting cloud).
- **[awesome-mcp-servers](https://github.com/BrethofAI/awesome-mcp-servers)** — MCP servers, many of which sit happily next to a local LLM.
- **[awesome-linux-for-ai](https://github.com/BrethofAI/awesome-linux-for-ai)** — Linux distros tuned for the AI workstations these tools live on.

## Contributing

A tool is here because we would tell a friend to look at it, and for no
other reason. We leave out what is merely fine, and we take out what has been
overtaken. Nobody can pay for a place.

**You use something great that is missing?** Open an issue with its link and
tell us what makes it a must-see. Mistakes and dead links are welcome as issues too.
Entries live as one YAML file each under `entries/`; this README is
generated from them. We do not list tools whose offline mode
is gated behind a paid plan.

**You made the tool?** This list is our own choice, so we don't take
submissions from makers here. Your place is with our two sister projects,
which are open to every working product: add it to
[The Global Almanac](https://theglobalalmanac.com/), the catalog, and
launch it on [Debut Week](https://debutweek.com/submit/), where new software
starts every Monday.

## License

[MIT](LICENSE).

---

Maintained by **[Brethof AI](https://brethof.ai)** — AI tools built for
people who take their data seriously.
