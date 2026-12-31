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
the last 60 days. In each category the best one stands first.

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

- [Inference Runtimes](#inference-runtimes) (4)
- [Desktop Chat Apps](#desktop-chat-apps) (3)
- [Voice — Speech-to-Text](#voice-—-speech-to-text) (11)
- [Voice — Text-to-Speech](#voice-—-text-to-speech) (4)
- [Image & Video Generation](#image--video-generation) (5)
- [Code Assistants](#code-assistants) (3)
- [Local Agents](#local-agents) (1)
- [Vector Databases](#vector-databases) (4)
- [Embeddings](#embeddings) (3)
- [Training & Fine-tuning](#training--fine-tuning) (5)
- [Local Search & RAG](#local-search--rag) (6)
- [Hardware-Specific Runtimes](#hardware-specific-runtimes) (3)

<!-- The list below is generated from entries/*.yaml by scripts/gen_awesome_readme.py. Edit the YAML, not this section. -->

## Inference Runtimes

Engines that load LLMs, vision models, and other neural networks for inference on your hardware.

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Reference C++ implementation for running LLaMA-family and other transformer models with GGUF quantization. Powers most of the others in this section.  
  <sub>★ 141k · v1.2.0 (2026-12-16)</sub>
- **[vLLM](https://docs.vllm.ai)** — 🐧 🔓 🆓 🐍  
  High-throughput inference engine with PagedAttention. Designed for serving, not desktop chat — pair with Open WebUI or LiteLLM.
- **[SGLang](https://github.com/sgl-project/sglang)** — 🐧 🍎 🔓 🆓 🐍  
  Fast serving framework for LLMs, VLMs and diffusion models (built-in SGLang Diffusion), with RadixAttention prefix caching and structured output. NVIDIA, AMD, Intel, TPU and Apple Silicon.  
  <sub>★ 40.2k · v1.0.1 (2026-12-22)</sub>
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — 🐧 🪟 🔓 🆓 🐍  
  Fast quantised-LLM inference on consumer NVIDIA GPUs, with preliminary ROCm support for recent AMD GPUs (RDNA 3 and newer); successor to ExLlamaV2 (archived by its author). Serve it with [TabbyAPI](https://github.com/theroyallab/tabbyAPI).  
  <sub>★ 2.1k · v1.7.6 (2026-12-25)</sub>

## Desktop Chat Apps

GUI applications wrapping a local runtime in a chat interface.

- **[LM Studio](https://lmstudio.ai/download)** — 🐧 🪟 🍎 🔒 🆓 ⚙️  
  Polished desktop app for discovering, downloading and running local LLMs (llama.cpp and MLX engines), with an OpenAI-compatible server, the lms CLI and the headless llmster daemon. Free for personal and commercial use. Its sibling app Bionic is an agent with optional paid cloud models (account needed only for those).
- **[Jan](https://jan.ai)** — 🐧 🪟 🍎 🔓 🆓 🟦  
  Open-source ChatGPT alternative. Bundles llama.cpp + a clean UI.
- **[Anything LLM](https://anythingllm.com)** — 🐧 🪟 🍎 🔓 🆓 🟦  
  Workspace-style chat with built-in RAG. Works fully offline with a local LLM provider.

## Voice — Speech-to-Text

- **[Brethof Voice Pro](https://brethof.com/voice/)** — 🐧 🪟 🔒 💰  
  Types what you say, or its translation, live into any app, and transcribes, translates and subtitles your recordings and videos, all on your own computer. Transcribes 30 languages (plus 22 Chinese dialects), translates into 102, keeps subtitle timings. Runs on any Vulkan 1.2+ graphics card or the CPU. Learns from your corrections and serves AI agents over MCP on a paid licence. Pay once; 14-day trial.
- **[Buzz](https://github.com/chidiwilliams/buzz)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Desktop app that transcribes and translates audio offline with Whisper (whisper.cpp with Vulkan, CUDA, Apple Silicon). Handles live microphone input, files and folders, speaker identification, and exports TXT/SRT/VTT. MIT.  
  <sub>★ 23.7k · v1.4.5 (2026-08-23)</sub>
- **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Whisper reimplemented on CTranslate2, up to 4x faster than openai/whisper at the same accuracy with less memory, plus 8-bit quantisation on CPU and GPU. The engine under WhisperX and RealtimeSTT. MIT.  
  <sub>★ 27.9k · v1.2.1 (2025-10-31)</sub>
- **[Handy](https://github.com/cjpais/Handy)** — 🐧 🪟 🍎 🔓 🆓 🦀  
  Free, open-source push-to-talk dictation into any app, working completely offline with Whisper or Parakeet models.  
  <sub>★ 44.1k · v0.10.3 (2026-12-07)</sub>
- **[Moonshine](https://github.com/moonshine-ai/moonshine)** — 🐧 🪟 🍎 📱 🔓 🆓 🐍  
  Very low-latency streaming speech-to-text for on-device use; no account or API key. Code and default models MIT (legacy non-English models are non-commercial).  
  <sub>★ 11.8k · v0.1.6 (2026-11-06)</sub>
- **[NVIDIA Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Fast multilingual ASR model (CC-BY-4.0). Run it locally with [onnx-asr](https://github.com/istupakov/onnx-asr), [parakeet-mlx](https://github.com/senstella/parakeet-mlx) or NVIDIA NeMo.
- **[OpenAI Whisper](https://github.com/openai/whisper)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Reference Python implementation. Accurate but slower than the C++ ports; useful when you need the exact research behaviour.  
  <sub>★ 116.3k · v20250625 (2025-06-26)</sub>
- **[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)** — 🐧 🪟 🍎 📱 🔓 🆓 ⚙️  
  Offline speech toolkit from the Next-gen Kaldi team, on onnxruntime with no internet: streaming and file STT, TTS, VAD, diarization, keyword spotting and speech enhancement on Linux, Windows, macOS, Android, iOS and Raspberry Pi. Apache-2.0.  
  <sub>★ 16.9k · nightly (2026-12-21)</sub>
- **[VibeVoice](https://github.com/microsoft/VibeVoice)** — 🐧 🔓 🆓 🐍  
  Microsoft's MIT-licensed voice models: VibeVoice-ASR (long-form transcription with speaker labels, 50+ languages, streaming variant) and a realtime 0.5B TTS.  
  <sub>★ 57.9k · last push 2026-10-08</sub>
- **[Whisper.cpp](https://github.com/ggml-org/whisper.cpp)** — 🐧 🪟 🍎 📱 🔓 🆓 ⚙️  
  C++ port of OpenAI Whisper with GGUF quantization. Runs on CPU, Metal, CUDA, Vulkan.  
  <sub>★ 56.5k · v1.9.6 (2026-11-23)</sub>
- **[WhisperX](https://github.com/m-bain/whisperX)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  faster-whisper plus forced alignment, voice-activity detection, and speaker diarization.  
  <sub>★ 27.2k · v3.8.6 (2026-05-25)</sub>

## Voice — Text-to-Speech

- **[Fish Audio Drama 3](https://huggingface.co/fishaudio/drama-3)** — 🆕 🐧 source-available  
  The best open model for audiobooks and scenes with several speakers, up to 16 in one text: first among open models in Artificial Analysis' blind voice arena. It needs a large graphics card, and Fish Audio's own licence has terms for commercial use, so read it first.
- **[VoxCPM2](https://github.com/OpenBMB/VoxCPM)** — 🐧 🍎 🔓 🆓 🐍  
  Multilingual TTS with voice design and cloning from OpenBMB; Apache-2.0 code and weights. pip install voxcpm.  
  <sub>★ 44.8k · 2.0.3 (2026-05-11)</sub>
- **[Kokoro](https://huggingface.co/hexgrad/Kokoro-82M)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Tiny 82M-param TTS model (Apache-2.0), surprisingly natural for the size and fine on low-end hardware. Run it with [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) (OpenAI-compatible server) or [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx).
- **[Kyutai Pocket TTS](https://github.com/kyutai-labs/pocket-tts)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Lightweight TTS from Kyutai built to run on a CPU, no GPU PyTorch needed. Code MIT, weights CC-BY-4.0.  
  <sub>★ 10.8k · v4.0.1 (2026-10-21)</sub>

## Image & Video Generation

- **[ComfyUI](https://github.com/Comfy-Org/ComfyUI)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  The engine everybody else builds on: newest open models first, any pipeline you can draw, for images and for video. In an RTX 4090 test it was the fastest of four programs for video. Its node graph takes time to learn.  
  <sub>★ 153.4k · v0.50.0 (2026-12-23)</sub>
- **[WanGP](https://github.com/deepbeepmeep/WanGP)** — 🐧 🪟 🍎 source-available 🆓 🐍  
  The best for video on a small graphics card, about 6 to 16 GB: it streams the model from normal memory. Covers Wan, LTX, Hunyuan Video and MiniMax H3 in one web page. Updates every few days and has no stable version.  
  <sub>★ 13.7k · manager-v0.1.26 (2026-12-26)</sub>
- **[SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI)** — 🆕 🐧 🪟 🍎 🔓 🆓  
  ComfyUI without the nodes: type a prompt, set the settings, get the same picture at the same speed. The best for comparison grids and several graphics cards. MIT.  
  <sub>★ 4.9k · 0.9.8-Beta (2026-02-06)</sub>
- **[Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  The best classic one-screen interface, if you grew up with AUTOMATIC1111: it still runs the current models. Slower than ComfyUI when a model does not fit your graphics memory. AGPL-3.0.  
  <sub>★ 2k · 2.34 (2026-12-11)</sub>
- **[Krita AI Diffusion](https://github.com/Acly/krita-ai-diffusion)** — 🆕 🐧 🪟 🍎 🔓 🆓 🐍  
  The best for painting: generative fill, inpainting and live painting inside Krita, a real image editor. It sets up its own local ComfyUI. GPL-3.0.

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
  <sub>★ 58.3k · v1.64.0 (2026-12-17)</sub>

## Vector Databases

- **[Qdrant](https://qdrant.tech)** — 🐧 🪟 🍎 🔓 🆓 🦀  
  High-performance vector DB. Self-host the open-source binary.
- **[LanceDB](https://github.com/lancedb/lancedb)** — 🐧 🪟 🍎 🔓 🆓 🦀  
  Embedded vector database on the Lance columnar format. Runs in-process (Python, TypeScript, Rust) on local disk or object storage, with no server.  
  <sub>★ 12.2k · v0.42.1 (2026-11-30)</sub>
- **[Faiss](https://github.com/facebookresearch/faiss)** — 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Library for similarity search. The retrieval engine inside many of the others.  
  <sub>★ 42.2k · v1.16.1 (2026-12-04)</sub>
- **[pgvector](https://github.com/pgvector/pgvector)** — 🆕 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Vector search inside PostgreSQL: exact and approximate nearest-neighbour search next to the rest of your data.

## Embeddings

- **[Sentence Transformers](https://www.sbert.net)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Reference Python library for sentence + paragraph embeddings.
- **[Qwen3-Embedding](https://huggingface.co/Qwen/Qwen3-Embedding-8B)** — 🆕 🐧 🪟 🍎 🔓 🆓  
  The best search quality you can run yourself under a free licence (Apache-2.0): the 8B model stands 4th on the multilingual MTEB board, behind larger or restricted ones. The 0.6B runs on almost anything.
- **[Text Embeddings Inference](https://github.com/huggingface/text-embeddings-inference)** — 🆕 🐧 🍎 🔓 🆓 🦀  
  Hugging Face's server for embedding models: the one to take when many programs ask for embeddings and the answer has to be quick. Apache-2.0.

## Training & Fine-tuning

- **[Unsloth](https://unsloth.ai)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Open-source desktop app and Python library to run and fine-tune models locally (LLMs, vision, TTS, diffusion, embeddings). Training is about 2x faster with up to 70% less VRAM; NVIDIA, AMD and Intel GPUs or CPU.
- **[Axolotl](https://github.com/axolotl-ai-cloud/axolotl)** — 🐧 🔓 🆓 🐍  
  Config-driven fine-tuning framework. LoRA, QLoRA, full fine-tunes.  
  <sub>★ 12.8k · v0.22.0 (2026-12-14)</sub>
- **[LLaMA-Factory](https://github.com/hiyouga/LlamaFactory)** — 🆕 🐧 🪟 🔓 🆓 🐍  
  The best start into fine-tuning: a web page instead of code, more than 100 models, and nearly the speed of Unsloth when it uses Unsloth inside. Apache-2.0.
- **[AI Toolkit (Ostris)](https://github.com/ostris/ai-toolkit)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Training toolkit with a web UI for LoRAs and fine-tunes of diffusion models (FLUX.1/2, Qwen-Image, Z-Image, SDXL, Wan 2.x, LTX-2 and more). Works on consumer GPUs; Apple Silicon is experimental.  
  <sub>★ 13k · last push 2026-12-26</sub>
- **[OneTrainer](https://github.com/Nerogar/OneTrainer)** — 🆕 🐧 🪟 🔓 🆓 🐍  
  Trains image models with less memory and more speed than AI Toolkit once it is set up right, and there is more to set up. AGPL-3.0.

## Local Search & RAG

- **[Docling](https://github.com/docling-project/docling)** — 🆕 🐧 🪟 🍎 🔓 🆓 🐍  
  Turns PDF, Office, HTML, images and audio into clean Markdown or JSON for your RAG pipeline, with page layout, reading order and tables kept.
- **[LlamaIndex](https://github.com/run-llama/llama_index)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Toolkit for building RAG pipelines. Works fully offline with local models + vector DBs.  
  <sub>★ 53.4k · v0.14.26 (2026-11-13)</sub>
- **[Open Notebook](https://github.com/lfnovo/open-notebook)** — 🆕 🐧 🪟 🍎 🌐 🔓 🆓 🟦  
  Self-hosted alternative to NotebookLM: collect sources, chat with them and turn them into podcasts. Fully local when paired with a local model provider.
- **[PrivateGPT](https://github.com/zylon-ai/private-gpt)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Open-source API layer for private AI apps on local models: messages API, document ingestion, RAG with citations, tools and MCP. Does not run models itself; point it at Ollama, llama.cpp or vLLM. Built-in workbench UI at /ui.  
  <sub>★ 57.7k · v1.0.1 (2026-06-18)</sub>
- **[SearXNG](https://github.com/searxng/searxng)** — 🐧 🪟 🍎 🔓 🆓 🐍  
  Self-hosted meta-search engine. Pair with a local LLM for an offline Perplexity-style assistant.  
  <sub>★ 40.9k · last push 2026-12-26</sub>
- **[Vane (formerly Perplexica)](https://github.com/ItzCrazyKns/Vane)** — 🐧 🪟 🍎 🔓 🆓 🟦  
  Privacy-focused AI answering engine that runs entirely on your own hardware: SearXNG search plus a local LLM via Ollama.  
  <sub>★ 38.7k · v1.12.2 (2026-04-10)</sub>

## Hardware-Specific Runtimes

- **[MLX LM](https://github.com/ml-explore/mlx-lm)** — 🍎 🔓 🆓 🐍  
  Apple's LLM runtime on MLX for Apple Silicon. Generate, quantise, serve and LoRA/full-fine-tune Hugging Face models (pip install mlx-lm); the engine behind LM Studio's MLX backend.  
  <sub>★ 8.1k · v0.32.2 (2026-10-16)</sub>
- **[NVIDIA TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)** — 🐧 🔓 🆓 🐍  
  NVIDIA's open-source (Apache-2.0) LLM inference library for NVIDIA GPUs, Ampere to Blackwell, data-center and RTX. Linux only (x86_64 / aarch64); the fastest CUDA path for many models.  
  <sub>★ 15.4k · v1.3.0 (2026-11-20)</sub>
- **[OpenVINO](https://github.com/openvinotoolkit/openvino)** — 🐧 🪟 🍎 🔓 🆓 ⚙️  
  Intel's inference toolkit. CPU, iGPU, dGPU (Arc), and NPU support for Intel laptops.  
  <sub>★ 13.9k · 2026.5.1 (2026-12-09)</sub>

<!-- LIST:END -->

## Related work

- **[awesome-llms-txt](https://github.com/BrethofAI/awesome-llms-txt)** — Tools that publish `llms.txt` for agent discovery.
- **[awesome-private-ai](https://github.com/BrethofAI/awesome-private-ai)** — Privacy-first AI more broadly (some on this list, plus privacy-respecting cloud).
- **[awesome-mcp-servers](https://github.com/BrethofAI/awesome-mcp-servers)** — MCP servers, many of which sit happily next to a local LLM.
- **[awesome-linux-for-ai](https://github.com/BrethofAI/awesome-linux-for-ai)** — Linux distros tuned for the AI workstations these tools live on.

## Contributing

A tool is here because it is the best of the best at its job, and for no
other reason. We leave out what is merely fine, and we take out what has been
overtaken. Nobody can pay for a place.

**You use something great that is missing?** Open an issue with its link and
tell us what makes it better than the ones here. Mistakes and dead links are welcome as issues too.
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
