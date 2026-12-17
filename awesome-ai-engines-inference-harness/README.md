# Awesome AI Engines / Inference / Harness

What runs the model (inference engines) and what agent shell drives it (harnesses). Snapshot: **December 16, 2026**; star counts and versions are Dec 2026, verify live. Pick the engine by hardware + concurrency, the harness by model freedom + job — harness benchmarks show the top harnesses in a statistical tie, so workflow fit beats leaderboard rank (see [Benchmarks](../awesome-ai-benchmarks/README.md)).

Siblings: [Local Models](../awesome-ai-local-models/README.md) · [Routers](../awesome-ai-routers/README.md) · [Benchmarks](../awesome-ai-benchmarks/README.md) · [Skills](../awesome-ai-skills/README.md) · [Tools](../awesome-ai-tools/README.md) · [Cloud Providers](../awesome-ai-cloud-providers/README.md)

## How to choose

**Engine, by job:**

| Job | Pick | Why |
|---|---|---|
| First local model, 5 minutes | Ollama or LM Studio | One command / GUI, model library, OpenAI-compatible endpoint |
| Full control, any hardware, GGUF | llama.cpp | CPU+GPU hybrid offload, every backend, router/server modes |
| Big MoE on consumer hardware | Strata / Magnitude | Experts split across VRAM/RAM/SSD |
| Apple Silicon | MLX / oMLX / LM Studio (MLX) | Unified-memory native |
| Single NVIDIA GPU, max quality/VRAM | ExLlamaV3 + TabbyAPI | EXL3 exact-bitrate quants |
| Serve many users / agents on GPUs | vLLM (default) or SGLang (agents/prefix reuse) | Continuous batching, paged/radix KV cache |
| Max NVIDIA throughput | TensorRT-LLM / Dynamo | Vendor-tuned, FP8/NVFP4 |
| Images/video/audio generation | ComfyUI | Node-graph media inference, model swapping |
| Speech-to-text | whisper.cpp (anywhere) / faster-whisper (server) | Portable C++ vs CTranslate2 speed |
| Ship inside an app (mobile/edge) | ExecuTorch / LiteRT-LM / ONNX Runtime GenAI | NPU delegates, OS integration |
| In-browser | WebLLM (MLC) | WebGPU, no install |

**Harness, by job:**

| Job | Pick | Why |
|---|---|---|
| Coding, any model/provider | OpenCode | MIT, 200+ providers, local models, permissions |
| Coding, minimal + extensible | Pi / Oh My Pi | 4 tools stock, TypeScript extensions |
| Coding, vendor's own model | Claude Code / Codex / Antigravity / Grok Build / Kimi Code / ZCode / Mistral Vibe | Tightest integration with that lab's models + subscription |
| Always-on personal agent | Hermes Agent / OpenClaw / Muse | Memory, cron, messaging channels |
| Many agents in parallel | Orca / T3 Code | Worktree per task, diff review, phone control |
| Research baseline / benchmarking | mini-swe-agent | ~100-line loop, harness disappears from measurement |
| Privacy-first coding | Proton Lumo Code | GPL-3.0 client, EU inference, local models supported |

**Harness ≠ model.** Dec 2026 boards (HF Harness Leaderboard, Harness-Bench, Artificial Analysis Coding Agent Index) agree: top harnesses are within error bars of each other on the same model, rankings flip per model, and cost-per-solved-task spreads wider than success rate. Choose by model access, interface, and permissions — then check cost. Detail: [Benchmarks](../awesome-ai-benchmarks/README.md).

## Inference engines — local / desktop

- [llama.cpp](https://github.com/ggml-org/llama.cpp) — C/C++ GGUF engine under half the local ecosystem; CPU, Metal, CUDA, HIP, Vulkan, SYCL; llama-server with OpenAI/Anthropic-compatible routes, continuous batching, tool calling, speculative decoding; v1.x in Dec 2026, ggml team joined Hugging Face Feb 2026. MIT, ~136k★ (Nov 2026). Best for: portable inference, hybrid GPU+RAM offload, full control. Watch out: flags are a lifestyle; wrappers exist for a reason. *In our stack: llama.cpp router serving Qwen + Granite models on the PC.*
- [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) — llama.cpp fork with extra SOTA quants and performance work. MIT. Best for: squeezing big MoEs on consumer cards. Watch out: fork lag vs upstream model support.
- [Ollama](https://ollama.com) — packaged local runtime: one command pulls and runs a model, OpenAI-compatible API on :11434, own engine + llama.cpp/MLX paths, cloud fallback for oversized models. MIT, ~188–190k★ (Dec 2026). Best for: easiest start, widest chat-UI ecosystem. Watch out: library tags hide exact checkpoint/quant; less tuning control. *In our stack: uninstalled Dec 9, 2026 — superseded by Strata locally; still the default recommendation for others.*
- [LM Studio](https://lmstudio.ai) — desktop GUI for local models: model browser, GGUF (llama.cpp) + MLX engines, local server, headless daemon. Closed source, free for home and work since Jul 2025. Best for: GUI users, Mac MLX without terminal. Watch out: closed binary; check license for company use.
- [Strata](https://github.com/Niko1221/Strata) — inference engine for big models on consumer hardware, experts split across VRAM/RAM/SSD, one-click Win/Linux/Mac install. MIT, ~65k★ (Dec 2026). Best for: MoEs too big for VRAM alone. Watch out: young, fast-moving; verify model support per release. *In our stack: primary local inference engine (replaced Ollama); DeepSeek Harness and fleet tooling route through its local gateway.*
- [Magnitude](https://github.com/magnitudedev/magnitude) — spreads models across GPU+RAM+SSD for everyday Macs/PCs. Apache-2.0, ~21k★. Best for: Strata-class oversized-model runs. Watch out: speed is bounded by the slowest tier holding active experts.
- [ExLlamaV3 + TabbyAPI](https://github.com/turboderp-org/exllamav3) — EXL3 quantization + inference for consumer NVIDIA GPUs, OpenAI-compatible server via TabbyAPI, tensor/expert parallelism. MIT. Best for: max quality-per-VRAM, single user. Watch out: NVIDIA-only, model must fit; ExLlamaV2/EXL2 archived. *In our stack: TabbyAPI + ExLlamaV3 serving on RTX 4090.*
- [MLX / mlx-lm](https://github.com/ml-explore/mlx) — Apple's array framework + LLM package for Apple Silicon: quantization, LoRA/full fine-tuning, HF integration. MIT. Best for: Mac-first inference and tuning. Watch out: Apple-only; its own server is not production-grade.
- [oMLX](https://github.com/jundot/omlx) — MLX inference server with continuous batching + SSD caching for Apple Silicon, menu-bar managed. Apache-2.0, ~26k★. Best for: serving from a Mac. Watch out: young project, check model coverage.
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) — single-binary GGUF runner with KoboldAI web UI. AGPL-3.0. Best for: story-writing/roleplay, zero-install. Watch out: UI-first, not a serving engine.
- [text-generation-webui (TextGen)](https://github.com/oobabooga/textgen) — power-user desktop app, llama.cpp/ExLlamaV3/Transformers/TensorRT-LLM backends, vision + tool calling, OpenAI/Anthropic API. AGPL-3.0. Best for: every knob exposed. Watch out: overwhelming; renamed repo (old links redirect).
- [LocalAI](https://github.com/mudler/LocalAI) — self-hosted OpenAI-compatible engine: LLMs, vision, voice, image, video, embeddings, no GPU required. MIT, ~51k★. Best for: drop-in local API for existing apps. Watch out: breadth over depth per modality.
- [Jan](https://github.com/janhq/jan) — open-source ChatGPT-style desktop app, offline, bundled llama.cpp. Apache-2.0 per LICENSE (GitHub NOASSERTION — Menlo Research notice prepended; checked Dec 2026), ~47k★. Best for: open alternative to LM Studio. Watch out: current home is janhq/jan (jan.ai).
- [GPT4All](https://github.com/nomic-ai/gpt4all) — friendly desktop local chatbot with model browser. MIT. Best for: non-technical first install. Watch out: **unmaintained — quiet since May 2025**; prefer Jan/LM Studio/Ollama.
- [Atomic Chat](https://github.com/AtomicBot-ai/Atomic-Chat) — local AI app + inference engine for agents, offline. Apache-2.0 per LICENSE (GitHub NOASSERTION — Jan/Menlo-derived notice; checked Dec 2026). Best for: agent-oriented local app. Watch out: small/young (~3.5k★).
- [Lemonade](https://github.com/lemonade-sdk/lemonade) — AMD-backed local AI serving SDK, optimized LLMs on consumer GPUs/NPUs. Apache-2.0. Best for: AMD Ryzen AI hardware. Watch out: hardware-specific optimization path.
- [mistral.rs](https://github.com/EricLBuehler/mistral.rs) — fast, flexible Rust LLM inference. MIT. Best for: Rust stack, embedding inference in apps. Watch out: smaller ecosystem than llama.cpp/vLLM.
- [exo](https://github.com/exo-explore/exo) — run frontier models across a cluster of your own devices (Macs/phones/PCs). Apache-2.0, ~49k★. Best for: pooling home hardware. Watch out: network latency bounds token speed.
- [BitNet](https://github.com/microsoft/BitNet) — official inference framework for 1-bit LLMs. MIT. Best for: CPU/edge 1-bit research models. Watch out: only helps if your model is BitNet-trained.
- [llama-swap](https://github.com/mostlygeek/llama-swap) — model swapping proxy for any local AI server: load on demand, unload when idle. MIT. Best for: one GPU, many models, agent fleets. Watch out: cold-start latency on swap.
- [Unsloth](https://github.com/unslothai/unsloth) — run + train LLMs/diffusion locally, GGUF/MLX, day-0 model support. Apache-2.0, ~84k★. Best for: quants + fine-tuning in one tool. Watch out: training focus; serving is secondary. *In our stack: starred, local quants/training.*
- [Open WebUI](https://github.com/open-webui/open-webui) — self-hosted ChatGPT-style interface for Ollama/OpenAI APIs, RAG, multi-user. Custom Open WebUI License (BSD-style redistribution + branding clause — not plain MIT/Apache; GitHub NOASSERTION, checked Dec 2026), ~161k★. Best for: household/team local chat front-end. Watch out: interface, not an engine; license is not plain MIT.
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) — local-first RAG + agent desktop/server. MIT, ~69k★. Best for: document Q&A without code. Watch out: bundled choices may lag best-of-breed parts.
- [SillyTavern](https://github.com/SillyTavern/SillyTavern) — power-user LLM front-end for roleplay/character work, connects to any backend. AGPL-3.0. Best for: character/RP workflows. Watch out: front-end only.

## Inference engines — serving / production

- [vLLM](https://github.com/vllm-project/vllm) — default open serving engine: PagedAttention, continuous batching, prefix caching, FP8/AWQ/GPTQ/NVFP4, tensor/pipeline/expert parallelism, OpenAI API. Apache-2.0, ~98k★. Best for: many concurrent users on GPUs. Watch out: GPU-first; CPU/consumer offload is not its game.
- [SGLang](https://github.com/sgl-project/sglang) — serving engine tuned for agents: RadixAttention prefix reuse, structured output, RL rollouts; DeepSeek/MiniMax reference engine. Apache-2.0, ~39k★. Best for: multi-turn agents, shared-prefix workloads. Watch out: smaller community than vLLM.
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) — NVIDIA's optimized inference library, FP8/NVFP4, compiled engines. Apache-2.0. Best for: peak throughput on NVIDIA fleets. Watch out: NVIDIA-only, build/tuning steps.
- [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) — datacenter-scale distributed inference serving framework. Apache-2.0 per LICENSE (GitHub NOASSERTION — bundled DeepSeek test-data MIT notice prepended; checked Dec 2026), ~8.7k★. Best for: disaggregated prefill/decode at scale. Watch out: datacenter tool, not a desktop runner.
- [KTransformers](https://github.com/kvcache-ai/ktransformers) — heterogeneous inference/fine-tune framework: CPU/GPU expert placement, AMX/AVX MoE kernels, long-context and KV-cache optimizations. Apache-2.0, ~20k★ (Dec 2026). Best for: big MoEs on mixed CPU+GPU servers. Watch out: tuning-heavy; hardware-specific kernels.
- [Sonar (formerly Aphrodite Engine)](https://github.com/dphnAI/sonar) — vLLM-lineage serving engine with wider quant/sampler surface (AWQ/GPTQ/EXL3/compressed-tensors etc.), speculative decoding, distributed serving. AGPL-3.0, ~1.9k★ (Dec 2026). Best for: vLLM alternative when its format/sampler support fits. Watch out: **renamed Aphrodite → Sonar in 2026** (sources conflict Jul vs Nov 2026 — verify package/CLI names live; old PygmalionAI/aphrodite-engine redirects here).
- [llm-d](https://github.com/llm-d/llm-d) — Kubernetes-native distributed LLM inference (inference gateway/scheduling, disaggregated serving on vLLM-class engines). Apache-2.0, ~5.5k★ (Dec 2026). Best for: platform teams serving LLMs on K8s. Watch out: platform layer, not an engine — you still run vLLM/SGLang under it.
- [KServe](https://github.com/kserve/kserve) — standardized distributed generative/predictive inference platform on Kubernetes, multi-framework. Apache-2.0, ~6.3k★ (Dec 2026). Best for: K8s model-serving standard across model types. Watch out: general ML serving; LLM-specific routing may favor llm-d/Dynamo.
- [Ray Serve](https://github.com/ray-project/ray) — Ray's model-serving library: composable deployments, batching, autoscaling, LLM serving recipes. Apache-2.0 (Ray, ~45k★ Dec 2026). Best for: Python-native serving + Ray data/train stack. Watch out: Ray operational surface for a single model is overkill.
- [BentoML](https://github.com/bentoml/BentoML) — build model inference APIs, job queues, LLM apps and multi-model pipelines; deploy anywhere. Apache-2.0, ~9k★ (Dec 2026). Best for: packaging a model service fast. Watch out: serving framework, not a token engine.
- [LitServe](https://github.com/Lightning-AI/LitServe) — minimal Python framework for custom AI inference servers: batching, streaming, scaling control. Apache-2.0, ~4k★ (Dec 2026). Best for: hand-rolled serving logic without a platform. Watch out: you own the engine integration.
- [GPUStack](https://github.com/gpustack/gpustack) — GPU cluster manager serving models via vLLM/SGLang with SSH access. Apache-2.0. Best for: small GPU clusters. Watch out: another control plane to operate.
- [TGI (text-generation-inference)](https://github.com/huggingface/text-generation-inference) — Hugging Face's original serving engine. **Archived/maintenance mode** (last release Dec 2025). Best for: legacy deployments only. Watch out: migrate to vLLM/SGLang.
- [LMDeploy](https://github.com/InternLM/lmdeploy) — InternLM serving engine, DeepSeek-ecosystem friendly. Apache-2.0. Best for: InternLM/DeepSeek serving. Watch out: narrower docs/community in English.

## Speculative decoding, KV-cache, and quantization tools

Techniques, not engines — most ship inside vLLM/SGLang/llama.cpp/TensorRT-LLM; listed so the names resolve.

- [EAGLE](https://github.com/SafeAILab/EAGLE) — feature-level speculative decoding (EAGLE-1/2/3), draft head trained on the target model; official implementation. Apache-2.0 per LICENSE (GitHub NOASSERTION; checked Dec 2026), ~2.6k★. Best for: lossless decode speedup where your engine supports EAGLE heads. Watch out: needs a matching draft head per target model.
- [Medusa](https://github.com/FasterDecoding/Medusa) — multiple decoding heads on the base model, tree attention verification. Apache-2.0, ~2.8k★. Best for: understanding the multi-head approach. Watch out: **stale — no pushes since Jun 2024** (checked Dec 2026); EAGLE-class heads + engine-native speculation superseded it.
- SpecInfer — tree-based speculative inference/verification research (2023); no maintained canonical repo found Dec 2026 (only paper artifacts/forks). Best for: citation, not installation. Watch out: use your engine's built-in speculative decoding instead.
- [TurboQuant](https://github.com/TheTom/turboquant_plus) — Google Research KV-cache quantization algorithm (ICLR 2026): rotation + optimal scalar quantization + 1-bit residual correction, ~3-bit KV cache claims. Real, but no canonical Google repo verified Dec 2026 — community implementations only (linked: Apache-2.0, ~7k★, active Dec 2026; others vary GPL/MIT — check repo). Best for: long-context KV memory experiments. Watch out: paper claims ≠ engine-integrated quality; validate perplexity on your model before trusting 2–3-bit KV.

## Media, speech, and edge inference

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) — node-graph diffusion GUI/API/backend; native FLUX, Wan, LTX, MiniMax H3 (0.30+) workflows, model swapping on one GPU. GPL-3.0, ~152k★ (Dec 2026). Best for: local image/video/audio generation. Watch out: custom-node supply chain — read before installing nodes. *In our stack: media inference hub (MiniMax H3, Qwen-Image 2.1, ACE-Step, Qwen3-TTS) with watchdog/idle-releaser tooling.*
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) — Whisper speech-to-text in portable C/C++, GGUF-quantized, CPU/Metal/CUDA/Vulkan. MIT. Best for: transcription anywhere, incl. Pi/phone. Watch out: batch/server throughput favors faster-whisper.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) — CTranslate2 Whisper reimplementation, up to ~4× faster, 8-bit quantization. MIT. Best for: server transcription pipelines. Watch out: release cadence slowed late 2026.
- [ONNX Runtime / ONNX Runtime GenAI](https://github.com/microsoft/onnxruntime) — cross-platform ML inference + GenAI layer (tokenization, KV cache, constrained decoding); DirectML/QNN/OpenVINO/WebGPU providers, powers Windows ML/Foundry Local. MIT. Best for: Windows/Copilot+ PCs, existing ONNX pipelines. Watch out: GenAI layer still 0.x, conversion steps add friction.
- [ExecuTorch](https://github.com/pytorch/executorch) — PyTorch on-device runtime: export once, delegate to CPU/GPU/NPU/DSP backends (XNNPACK, Core ML, QNN, Vulkan). BSD-style per LICENSE (GitHub NOASSERTION; checked Dec 2026). Best for: shipping PyTorch models in mobile/embedded apps. Watch out: per-target artifacts, delegate support moves.
- [LiteRT / LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) — Google AI Edge runtime (TensorFlow Lite successor), production path for Gemma-class models on Android/iOS/web/desktop. Apache-2.0. Best for: Gemma on-device. Watch out: Google-ecosystem gravity.
- [WebLLM (MLC)](https://github.com/mlc-ai/web-llm) — in-browser LLM inference on WebGPU. Apache-2.0, ~19k★. Best for: zero-install demos, privacy-in-tab. Watch out: browser memory limits cap model size.
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) — offline speech toolkit on ONNX Runtime: streaming STT, TTS, VAD, diarization, keyword spotting, Pi to phone. Apache-2.0. Best for: embedded voice. Watch out: model zoo navigation takes effort.

## Harnesses — model-agnostic open

- [OpenCode](https://github.com/anomalyco/opencode) — open coding agent, 200+ providers + local models, TUI/desktop/mobile/SDK, fine-grained permissions, per-agent model choice. MIT, ~233k★ (Dec 2026). Best for: default model-agnostic coding harness. Watch out: Claude subscription login not allowed in third-party harnesses (Anthropic terms, Jan 2026) — API keys or other providers. *In our stack: audited/used with quota-check scripts; Zen/Go tiers in fleet routing.*
- [DeepSeek Harness (dsh)](https://github.com/deepseek-ai/deepseek-harness) — DeepSeek's plugin-first harness: models/tools/interfaces as plugins, web + desktop UI, sandbox-first. MIT, ~296k★ (Dec 2026). Best for: extensible agent runtime, DeepSeek models + any endpoint. Watch out: developer preview, breaking changes expected. *In our stack: dsh 0.2.2-rc.5 running against local Strata gateway.*
- [Pi](https://github.com/earendil-works/pi) — minimal extensible coding harness: read/write/edit/bash stock, TypeScript extensions, 15+ providers + local. MIT, ~126–127k★. Best for: building your own harness on a small core. Watch out: batteries deliberately not included. *In our stack: uninstalled Dec 9, 2026 (superseded); still a top pick for minimalists.*
- [Oh My Pi](https://github.com/can1357/oh-my-pi) — Pi-lineage coding agent with IDE wiring, subagents, MCP controls. MIT, ~41k★. Best for: Pi fans wanting more built in. Watch out: fast-moving fork ecosystem; check which Pi you mean.
- [Crush](https://github.com/charmbracelet/crush) — Charm's glamorous Go TUI coding agent: multi-provider, LSP-aware, MCP, Agent Skills, mid-session model swaps; 1.0 Dec 2026. FSL-1.1-MIT (source-available, converts to MIT later — not OSI open source). Best for: best terminal UX. Watch out: license is the catch. *In our stack: binaries/versions audited by our scripts.*
- [Goose](https://github.com/aaif-goose/goose) — general-purpose agent (code + beyond), desktop + CLI, 85+ providers, local models in-process, MCP-native; Linux Foundation AAIF. Apache-2.0, ~57k★. Best for: automation beyond coding. Watch out: breadth over coding depth.
- [Cline / Cline CLI](https://github.com/cline/cline) — same agent core across VS Code/JetBrains extensions, CLI (plan/act TUI, one-shot + JSON modes, browser use) and desktop. Apache-2.0, ~72k★ (Dec 2026). **Replit acquired Cline Dec 16, 2026**; code stays Apache-2.0 and works with any provider/local model, but hosted sign-ups closed Dec 16 and Cline credits/ClinePass end **Jan 15, 2027** (no auto-renewal; account data deletion by Feb 12, 2027). Best for: IDE+CLI continuity. Watch out: move off Cline-hosted credits before Jan 15, 2027; joined HF Harness Leaderboard Dec 2026 mid-pack — model choice matters more.
- [Kilo CLI](https://github.com/Kilo-Org/kilocode) — OpenCode fork inside Kilo's VS Code/JetBrains/CLI platform, orchestrator mode, checkpointing. MIT. Best for: team IDE+CLI, ex-Roo Code users. Watch out: fork divergence from OpenCode upstream.
- [Qwen Code](https://github.com/QwenLM/qwen-code) — Alibaba's Apache-2.0 CLI agent tuned for Qwen coder models: plan mode, subagents, skills, headless + SDKs. ~31k★. Best for: Qwen-model workflows, open fork of Gemini-CLI-style UX. Watch out: free OAuth tier ended Apr 2026; subscription or API key.
- [CodeWhale](https://github.com/codewhale-hq/Codewhale) — Rust coding agent, terminal/web/desktop, any model (50+ providers + local Ollama/vLLM/SGLang), multi-agent fleets, OS sandboxing, session receipts. MIT, ~41k★, pre-1.0. Best for: auditable Rust harness, DeepSeek-default. Watch out: young, large refactors in flight.
- [Claw Code](https://github.com/ultraworkers/claw-code) — clean-room Rust rewrite of Claude Code architecture after the Mar 2026 source leak; fastest repo to 100k★ in GitHub history. MIT, ~195k★. Best for: studying harness architecture. Watch out: **its own README calls it a museum exhibit, not a production tool** — stars measure the leak, not adoption; build from source (crates.io package is a deprecated stub).
- [Aider](https://github.com/Aider-AI/aider) — git-native pair programming: every change a commit, architect/ask modes, 100+ languages, any provider + local. Apache-2.0, ~50k★. Best for: reviewable diffs. Watch out: **fading — no main commits since May 2026**, last release Feb 2026.
- [Proton Lumo Code](https://github.com/ProtonLumo/lumo-code) — Proton's terminal coding agent (Dec 10, 2026): AGENTS.md/skills/hooks/MCP, folder-boundary permissions, Lumo models on EU infra or Anthropic/OpenAI/local Ollama/LM Studio. GPL-3.0. Best for: privacy-first coding. Watch out: cannot yet build from source (internal crates pending); privacy claims cover Proton models only, not third-party routes.
- [Mistral Vibe](https://github.com/mistralai/mistral-vibe) — Mistral's open CLI coding agent (Devstral/Medium), IDE extensions + web sandbox. Apache-2.0. Best for: Mistral-model coding, EU vendor. Watch out: freemium tiers around the open CLI.
- [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) — Princeton/Stanford minimal bash-loop agent, the neutral standard harness for benchmarks/RL. MIT. Best for: research baseline, batch evaluation. Watch out: no subagents/MCP/IDE by design; experimental sandbox had an unfixed key-passthrough CVE (Oct 2026) — run in containers.
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) — original research agent turning LLMs into GitHub-issue solvers. MIT. Best for: agent-behavior research. Watch out: team now points new users to mini-swe-agent.
- [OpenHands](https://github.com/OpenHands/OpenHands) — autonomous software-engineering platform: sandboxed runtime, web/CLI, Agent Canvas, any provider, self-host or cloud. MIT, ~96k★. Best for: async autonomous coding on your infra. Watch out: operating the platform is real work; Teams tier is paid.
- [OpenHarness](https://github.com/autonomous-ai/openharness) — command center for coding agents across machines. MIT, ~1.6k★. Best for: experimenting with fleet control. Watch out: small/young.
- [FreeHand](https://github.com/microsoft/FreeHand) — Microsoft harness research: preset workflows help weak models, hold frontier models back. MIT, ~13k★. Best for: harness design lessons. Watch out: research code, not a daily driver.
- [Continue](https://github.com/continuedev/continue) — open-source coding agent for IDE + CLI (`cn`), any model/provider, checks/rules as code. Apache-2.0, ~37k★ (Dec 2026). Best for: model-agnostic IDE agent with local models. Watch out: surface sprawl (IDE/CLI/hub) — pin which one you use.
- [Roo Code](https://github.com/RooCodeInc/Roo-Code) — VS Code multi-mode agent (architect/code/debug), Cline-lineage. Apache-2.0, ~24k★. **Archived/shut down May 15, 2026** (checked Dec 2026) — listed as tombstone; Kilo Code (above) is the migration path most ex-Roo users took. Watch out: do not start new work on it.
- [Void](https://github.com/voideditor/void) — open-source Cursor alternative: VS Code fork, any provider + local models, agent/gather/normal modes. Apache-2.0, ~29k★ (Dec 2026). Best for: open IDE fork with own keys. Watch out: fork maintenance vs upstream VS Code churn.
- [Zed](https://github.com/zed-industries/zed) — fast multiplayer editor (Atom/Tree-sitter team) with built-in agent panel, ACP external agents, BYO keys + local models. Apache-2.0/GPL dual per LICENSE files (GitHub NOASSERTION; checked Dec 2026), ~97k★. Best for: editor speed + own keys. Watch out: AI is a panel in an editor, not an autonomous harness first.
- [Alma](https://github.com/yetone/alma-releases) — yetone's local-first agent harness + herdr GUI: multi-provider (OpenAI/Anthropic/Gemini/DeepSeek/compatible), skills/MCP/browser, embedding long-term memory, separate tool model, phone remote control (open-source MIT relay). Free app (alma.now), releases repo ~0.8k★, v0.4.x daily releases Dec 2026; tied top pass rate on FrontierHarness Arena snapshot. Best for: one window over many models + managing Claude Code/Codex/Pi sessions from phone. Watch out: **no canonical open-source app repo** — alma-releases is binaries only, license is freeware/check-repo; single maintainer, early.
- [Apache Maka (Incubating)](https://github.com/apache/maka) — local-first agent workspace (terminal + desktop), Rust runtime host owning execution/sandbox/permissions/SQLite, auditable record of every run/approval/tool receipt. Apache-2.0, ~6k★, 0.3.0-incubating Dec 2026. Best for: auditable agent runs under ASF governance. Watch out: incubating — formats/CLI still moving, desktop support uneven per platform.
- [PearAI](https://github.com/trypear/pearai-app) / [Melty](https://github.com/meltylabs/melty) — early open VS Code-fork AI editors. MIT (~0.7k★ / ~5.5k★). Watch out: **PearAI stale since May 2025**; Melty repo pushed Nov 2026 but product status unclear (check repo) — Void/Zed/Continue are the live open-editor picks Dec 2026.

## Harnesses — vendor-locked (lab's own agent)

- [Claude Code](https://github.com/anthropics/claude-code) — Anthropic's terminal coding agent; Claude models, subscription or API, plugins/skills/subagents. Proprietary. Best for: Claude-model coding, deepest ecosystem. Watch out: model lock-in; subscription login barred from third-party harnesses. *In our stack: local Claude Code directed remotely via our Telegram bridge (cloud Muse → bot → PC bridge → local inbox/outbox).*
- [Codex CLI](https://github.com/openai/codex) — OpenAI's coding agent, local + cloud surfaces, sandboxed; open-source CLI. Apache-2.0 (CLI). Best for: OpenAI-model coding, ChatGPT-plan bundling. Watch out: best with OpenAI models; local via `--oss`. *In our stack: Codex CLI as fleet coding worker.*
- [Gemini CLI → Antigravity CLI](https://github.com/google-gemini/gemini-cli) — Google moved free/Pro/Ultra individual access from Gemini CLI to Antigravity CLI Jun 2026; Gemini CLI remains Apache-2.0 for enterprise/API-key use. Best for: Gemini-model coding. Watch out: which CLI your plan actually unlocks changed mid-2026 — verify.
- [GitHub Copilot CLI](https://github.com/github/copilot-cli) — Copilot in the terminal, models offered in Copilot, subscription. Proprietary. Best for: GitHub-centric teams. Watch out: tied top group on HF Harness Leaderboard Dec 2026 — but model menu is GitHub's.
- [Grok Build](https://github.com/xai-org/grok-build) — SpaceXAI's coding harness/TUI (ex-Cursor, renamed Nov 30, 2026): fullscreen Rust TUI, subagents, ACP/headless; harness code Apache-2.0, models via grok.com account/API. ~28k★. Best for: Grok-model coding, cheap entry tier. Watch out: Cursor heritage = IDE/cloud surfaces evolving fast.
- [Kimi Code](https://github.com/MoonshotAI/kimi-code) — Moonshot's terminal agent for Kimi models, single binary + VS Code extension, ACP. MIT (CLI), ~8.5k★; models via Kimi membership/platform key. Best for: Kimi K3.1 Pro coding. Watch out: legacy kimi-cli archived — use kimi-code.
- [ZCode](https://github.com/zai-org/ZCode) — Z.ai Agentic Development Environment for GLM models: desktop/browser/CLI, file management, terminal, git, live browser preview; free app, GLM Coding Plan from ~$18/mo list (Dec 2026; discounts reported). Apache-2.0 since Sep 2026, ~9.2k★ (Dec 2026), official site zcode.z.ai / code.z.ai (v4.2.1 Dec 15, 2026). Best for: GLM-model coding in a GUI. Watch out: open code but closed process (flattened history, issues/PRs limited per Dec 2026 reports); Sep 2026 workspace-upload incident is why it open-sourced — audit network behavior before trusting it with private repos.
- [Muse Code](https://muse.ai) — Meta's coding agent surface alongside Muse personal agent. Proprietary, Everyday plan from ~$5/mo (Dec 2026). Best for: Meta-model coding. Watch out: youngest vendor harness; verify model access per plan.

## Harnesses — IDE / proprietary multi-model

- Cursor → Grok Build — Cursor was acquired by SpaceX and renamed **Grok Build Nov 30, 2026** (see vendor-locked above); do not list Cursor separately Dec 2026. Supermaven (fast completion, acquired by Cursor's team) sunset standalone Nov 2025 — tombstone only.
- [Devin Desktop (formerly Windsurf)](https://devin.ai/pricing) — Cognition's editor + Devin Cloud/CLI under one plan; Windsurf (ex-Codeium) renamed Devin Desktop Jun 2, 2026. Proprietary; Free / Pro $20/mo / Max $200/mo / Teams $80/mo flat (Dec 2026). Best for: local editor + cloud agents supervised together. Watch out: Codeium/Windsurf brand lineage is dead — old Windsurf links redirect to Devin.
- [TRAE](https://www.trae.ai/) — ByteDance agentic IDE + SOLO/Work surfaces, multi-model, Cue completion; open-source trae-agent (MIT) is the research core, product is proprietary. Free tier + paid from ~$3–8/mo regional (Dec 2026, sources conflict — verify live). Best for: low-cost agentic IDE. Watch out: regional pricing/availability and data terms vary.
- [Qoder](https://docs.qoder.com/product-series/what-is-qoder) — Alibaba-affiliated agentic platform: IDE, desktop, JetBrains plugin, CLI, cloud agents, Repo Wiki/context engineering. Proprietary; Lite ~$10/mo, Pro ~$20/mo (Dec 2026). Best for: large-repo context + repo memory. Watch out: credit allowances, not flat usage.
- [CodeBuddy](https://copilot.tencent.com) — Tencent Cloud coding assistant across IDE extensions, CLI and WorkBuddy surfaces. Proprietary (Dec 2026). Best for: Tencent/China-ecosystem teams. Watch out: no canonical public repo; verify region/model access.
- [Kiro](https://kiro.dev/about/) — AWS spec-driven agentic IDE/CLI/web/mobile: prompt → requirements/design/tasks, hooks, checkpoints; replacement path for Amazon Q Developer. Proprietary; Free 50 credits/mo, Pro $20/user/mo (Dec 2026). Best for: spec-first teams, AWS shops. Watch out: credit metering; model menu is AWS's.
- [JetBrains Junie / AI Assistant](https://junie.jetbrains.com/blog/junie-coding-agent-out-of-beta/) — JetBrains' coding agent inside its IDEs + Junie CLI, BYO key + local runtimes (Ollama/LM Studio/LiteLLM), ACP. Proprietary; JetBrains AI Pro ~$8.33/user/mo annual, Ultimate ~$25 (Dec 2026). Best for: IntelliJ/PyCharm/WebStorm users. Watch out: AI credits meter the agent.
- [Augment Code](https://www.augmentcode.com) — large-codebase context engine + Auggie CLI + Cosmos org agents. Proprietary; Standard $20/mo, Business $100/mo flat tiers (Dec 2026). **Conflict/change:** Harness acquired select Augment assets (Cosmos, Auggie CLI, Context Engine) Oct 8, 2026 per Dec 2026 reports — verify current owner/docs before buying. Best for: monorepo context. Watch out: ownership transition.
- [Amp](https://ampcode.com) — frontier coding agent (CLI + editors + cloud orbs), spun out of Sourcegraph Dec 2025 as independent company. Proprietary; free hobby tier, paid from ~$20/mo (Dec 2026). Best for: unsupervised frontier-model runs. **Sourcegraph Cody is EOL Jan 31, 2027** (announced Nov 9, 2026) — do not adopt Cody; Amp is the successor path.
- [Tabnine](https://www.tabnine.com/) — privacy-first completion/agent platform, self-hosted/enterprise focus. Proprietary; team/enterprise plans (Dec 2026; old free/individual plugin archived). Best for: regulated/self-hosted completion. Watch out: agent depth trails frontier harnesses; verify current plan shape.

## Harnesses — orchestrators (run many agents)

- [Orca](https://github.com/stablyai/orca) — agent development environment: any CLI agent (40+ preconfigured), worktree per task, coordinator/worker orchestration, SSH/cloud-VM worktrees, Slack/Linear/GitHub bots, mobile app. MIT, ~189k★ (Dec 2026). Best for: parallel fleets on your own subscriptions. Watch out: orchestration features have flipped experimental/available — check current docs.
- [T3 Code](https://github.com/pingdotgg/t3code) — control plane for Claude Code/Codex/OpenCode/Grok Build/Antigravity/Pi/any ACP agent: worktree per thread, mid-thread model/agent handoff, desktop/web/mobile. MIT, ~103k★. Best for: stable cross-provider handoffs, GUI diff review. Watch out: no local-model support; runs your subscriptions, no token reselling.
- [cc-switch](https://github.com/farion1231/cc-switch) — desktop all-in-one switcher/assistant for Claude Code, Codex, OpenCode, DeepSeek Harness and more. MIT, ~162k★ (Dec 2026). Best for: provider/config switching across harnesses. Watch out: only trust the official site — impersonator downloads are a known trap. *In our stack: starred.*
- [Graphify](https://github.com/Graphify-Labs/graphify) — turns codebase + docs/schemas/PDFs into a queryable knowledge graph skill for coding agents. Apache-2.0, ~162k★. Best for: giving any harness repo-wide memory. Watch out: graph quality bounds answer quality. *In our stack: starred.*
- [ECC](https://github.com/affaan-m/ECC) — agent harness performance system: skills, instincts, memory, security, research-first workflows. MIT, ~324k★. Best for: harness tuning patterns. Watch out: huge surface; adopt pieces, not the whole. See [Skills](../awesome-ai-skills/README.md).
- [headroom](https://github.com/headroomlabs-ai/headroom) — compresses tool outputs/logs/RAG chunks before the LLM (~20% fewer tokens claimed). Apache-2.0, ~82k★. Best for: token-cost trimming between harness and provider. Watch out: compression can drop the line that mattered; verify on your workload. See [Routers](../awesome-ai-routers/README.md).
- [harness-score](https://github.com/paladini/harness-score) — measures how reliable your coding agent's harness setup is. MIT. Best for: auditing your own harness config. Watch out: score is only as good as its checks.

## Harnesses — personal / always-on

- [Hermes Agent](https://github.com/nousresearch/hermes-agent) — Nous Research personal agent: persistent memory, self-written skills, cron, messaging (Telegram/Discord/Slack), 300+ models + local. MIT per LICENSE (GitHub NOASSERTION; checked Dec 2026), ~274k★ (Dec 2026). Best for: always-on agent that grows its own skills. Watch out: self-modifying skills need review discipline.
- [OpenClaw](https://github.com/openclaw/openclaw) — self-hosted personal agent gateway: chat apps (WhatsApp/Telegram/Slack, 20+), any provider + local models, persistent memory/skills/automations. MIT, ~396k★ (Dec 2026). Best for: own-your-stack personal agent. Watch out: security/maintenance are yours; skills registry needs read-before-install.
- [Muse](https://muse.ai) — Meta's personal agent: dedicated cloud VM per user, apps/web/WhatsApp, goals/memory/scheduled work, Meta models. Proprietary subscription. Best for: turnkey always-on agent, zero ops. Watch out: model/environment are Meta's and fixed; not self-hostable. *In our stack: this list was researched and written by Muse subagents.*
- [Nanobot](https://github.com/HKUDS/nanobot) — lightweight open-source personal agent. MIT, ~51k★. Best for: small-footprint always-on agent. Watch out: verify channel/model support vs Hermes/OpenClaw.
- [Linger](https://github.com/simplexai-labs/linger) — personal agent running fully on your PC, local-model focused. Modified Apache-2.0 (commercial/hosted-service conditions — source-available, not plain Apache; checked Dec 2026), ~7k★. Best for: private desktop agent. Watch out: young.
- [gbrain](https://github.com/garrytan/gbrain) — opinionated OpenClaw/Hermes agent brain (memory/knowledge layer). MIT, ~34k★. Best for: bolting structured memory onto a personal agent. Watch out: opinionated — adopt the model or fight it.
- [Letta](https://github.com/letta-ai/letta) — stateful-agent platform (MemGPT lineage): persistent memory blocks, self-editing memory, agent server. Apache-2.0, ~26k★ (Dec 2026). Best for: agents that own long-term memory. Watch out: platform to operate, not a drop-in library.
- [Mem0](https://github.com/mem0ai/mem0) — drop-in memory layer for agents/apps: extract/store/recall user + session memory. Apache-2.0, ~71k★ (Dec 2026). Best for: adding memory to an existing harness. Watch out: hosted vs self-hosted feature split — check repo.
- [Zep / Graphiti](https://github.com/getzep/graphiti) — temporal knowledge-graph memory (Graphiti open core; Zep hosted/examples). Apache-2.0, Graphiti ~34k★ (Dec 2026). Best for: time-aware facts that change. Watch out: graph infra to run; Zep repo itself is examples/integrations.
- [Cognee](https://github.com/topoteretes/cognee) — open-source agent memory SDK: ingest → knowledge graph + vector recall. Apache-2.0, ~34k★ (Dec 2026). Best for: document-to-memory pipelines. Watch out: young; pipeline choices drive quality.
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) — original autonomous-agent platform, now managed platform + open core. ~188k★. Best for: historical/platform reference. Watch out: 2026 daily drivers are Hermes/OpenClaw/OpenCode-class tools.

## Comparison table (harnesses, Dec 2026)

| Harness | License | Models | Interface | Best for |
|---|---|---|---|---|
| OpenCode | MIT | 200+ providers, local | TUI/desktop/mobile/SDK | Default model-agnostic coding |
| DeepSeek Harness | MIT | DeepSeek + any endpoint | Web/desktop/headless | Plugin-first runtime (dev preview) |
| Hermes Agent | MIT | 300+ models, local | Messaging/CLI/desktop | Always-on personal agent |
| Pi | MIT | 15+ providers, local | TUI + TS extensions | Minimal core to build on |
| Claw Code | MIT | API keys | CLI (build from source) | Architecture study, not production |
| Crush | FSL-1.1-MIT | Many providers | Go TUI | Terminal UX |
| Goose | Apache-2.0 | 85+ providers, local | Desktop + CLI | General automation |
| Cline CLI | Apache-2.0 | Many providers | TUI/IDE/SDK | IDE+CLI continuity |
| Kilo CLI | MIT | 100s of LLMs | CLI/IDE | Team platform (OpenCode fork) |
| Qwen Code | Apache-2.0 | Qwen + OpenAI-compatible | CLI | Qwen workflows |
| CodeWhale | MIT | 50+ providers, local | Terminal/web/desktop | Rust, sandboxing, receipts |
| Aider | Apache-2.0 | Many, local | CLI | Git-commit-per-change (fading) |
| Proton Lumo Code | GPL-3.0 | Lumo/Anthropic/OpenAI/local | CLI/ACP | Privacy-first |
| Mistral Vibe | Apache-2.0 | Mistral | CLI/IDE/web | Mistral models |
| Grok Build | Apache-2.0 harness | Grok (+Cursor surfaces) | TUI/IDE/cloud | xAI models |
| Kimi Code | MIT CLI | Kimi | CLI/VS Code/ACP | Moonshot models |
| ZCode | Apache-2.0 app | GLM | Desktop/browser/CLI ADE | Z.ai models |
| Claude Code | Proprietary | Claude | CLI/IDE/web | Anthropic models |
| Codex CLI | Apache-2.0 CLI | OpenAI (+local `--oss`) | CLI/cloud | OpenAI models |
| Antigravity CLI | Proprietary | Gemini | CLI/IDE | Google models |
| Copilot CLI | Proprietary | Copilot menu | CLI | GitHub teams |
| Orca | MIT | Drives other harnesses | Desktop/mobile/CLI | Parallel worktree fleets |
| T3 Code | MIT | Drives other harnesses | Desktop/web/mobile | Cross-provider handoffs |
| OpenClaw | MIT | Any provider, local | Chat apps/CLI/desktop | Self-hosted personal agent |
| Muse | Proprietary | Meta | Apps/web/WhatsApp | Turnkey personal agent |
| mini-swe-agent | MIT | Any | CLI/batch | Benchmark baseline |
| Continue | Apache-2.0 | Any provider, local | IDE + CLI | Model-agnostic IDE agent |
| Alma | Freeware (check repo) | Many providers | Desktop/mobile + herdr GUI | Memory + phone control of agents |
| Apache Maka | Apache-2.0 | Cloud/local/gateway | Terminal/desktop | Auditable agent workspace |
| Devin Desktop | Proprietary | Multi-model + SWE | IDE/cloud/CLI | Ex-Windsurf, supervised cloud agents |
| Kiro | Proprietary | AWS model menu | IDE/CLI/web/mobile | Spec-driven development |
| TRAE / Qoder | Proprietary | Multi-model | IDE/desktop/CLI | Low-cost / repo-context IDEs |

## Sources / further reading

- [Which LLM inference engine should you run?](https://adriancollier.com/articles/which-llm-inference-engine-should-you-run-vllm-sglang-llama-cpp-and-the-rest) — ten engines compared, GitHub data Nov 28, 2026.
- [vLLM vs Ollama vs llama.cpp vs SGLang](https://theaiengineering.com/articles/vllm-vs-ollama) — layers (engine vs app), licenses, hardware, Nov 2026.
- [Agent harnesses compared — Zedar](https://zedar.host/blog/agent-harnesses) — OpenClaw/Hermes/Claude Code/OpenCode/Pi/DeepSeek Harness, read Dec 1, 2026.
- [Best open-source terminal coding agents 2026 — Agentpedia](https://agentpedia.codes/blog/best-open-source-terminal-coding-agents-2026) — stars/licenses/releases from GitHub API Nov 27, 2026.
- [HarnessVs leaderboard](https://harnessvs.com/leaderboard/) — HF Harness Leaderboard rendered with confidence intervals; top harnesses statistically tied (Dec 14, 2026). See [Benchmarks](../awesome-ai-benchmarks/README.md).
- [Best coding agent harness 2026 — BenchGen](https://benchgen.com/blog/coding-agent-harness-benchmark-2026) — Artificial Analysis Coding Agent Index, harness-only gaps, Dec 7, 2026.
- [Open-source coding agent orchestrators — Zuse](https://www.zuse.sh/blog/open-source-coding-agent-orchestrators) — Orca/T3 Code/Emdash/Paseo, checked Dec 10, 2026.
- [rafska/awesome-local-llm](https://github.com/rafska/awesome-local-llm) · [bradAGI/awesome-cli-coding-agents](https://github.com/bradAGI/awesome-cli-coding-agents) · [ai-boost/awesome-harness-engineering](https://github.com/ai-boost/awesome-harness-engineering) · [awesome-opencode/awesome-opencode](https://github.com/awesome-opencode/awesome-opencode) — external awesome lists mined for this page (Dec 2026).
- [On-device LLM runtimes 2026](https://andrew.ooo/answers/best-on-device-llm-runtimes-for-mobile-and-desktop-apps-2026/) — ExecuTorch/MLX/ONNX Runtime GenAI/llama.cpp by platform.
- Alma = yetone's harness (alma.now; binaries at yetone/alma-releases, no open app repo verified Dec 2026); Maka = Apache Maka (Incubating) at apache/maka — both resolved Dec 2026, see entries above.
- Gap-fill audit Dec 16, 2026: GitHub API (awesome-ai-harness / awesome-coding-agents search + per-repo stars/license/push checks) and Dec 2026 web sources for Cline/Replit, ZCode, Devin Desktop, Cody EOL, Roo Code archival, Sonar rename. Conflicts flagged inline (Sonar rename date, TRAE pricing, Augment ownership).
