# Awesome AI Local Models

Open-weight models you run on your own hardware — what fits, what license it carries, and what to pick first. Snapshot: **December 16, 2026**; model names, sizes, and licenses rot fast, so verify on the model card before downloading or shipping.

Siblings: [Engines / Inference / Harness](../awesome-ai-engines-inference-harness/README.md) · [Routers](../awesome-ai-routers/README.md) · [Benchmarks](../awesome-ai-benchmarks/README.md) · [Cloud Providers](../awesome-ai-cloud-providers/README.md) · [Free Cloud Providers](../awesome-ai-free-cloud-providers/README.md) · [Skills](../awesome-ai-skills/README.md) · [Tools](../awesome-ai-tools/README.md)

## How to choose

Filter in this order: **license → memory fit → job**. Benchmarks last.

1. **License.** Clean permissive (MIT / Apache-2.0) covers every tier in Dec 2026. Custom licenses (Kimi, MiniMax, Mistral Large, GLM flagship, Llama legacy, MedGemma HAI-DEF) add revenue caps, territory exclusions, attribution, or non-commercial terms. No license file on the card = do not recommend it.
2. **Memory fit.** Weights ≈ params (B) × bits-per-weight ÷ 8. Q4_K_M ≈ 0.6 GB/B, Q6_K ≈ 0.8, Q8_0 ≈ 1.1, FP16 ≈ 2.0. Add 10–30% overhead plus KV cache, which grows with context — long context eats RAM fast. **MoE trap:** active params set speed, *total* params set memory. A 35B-A3B MoE generates like a 3B but still needs its full 35B resident.
3. **Job.** Coding/agent work wants tool-calling + long context; chat wants instruction tuning; vision/audio/embedding are separate small models, not a bigger LLM.

| Your memory | Sweet spot (Dec 2026) | Start with |
|---|---|---|
| Phone / 8 GB laptop | <4B dense, Q4 | Gemma 4 E2B/E4B, Qwen3.5-4B, Phi-4-mini, SmolLM3-3B |
| 16 GB RAM / 16 GB GPU | ~9–21B total at Q4 | gpt-oss-20b (card: fits 16 GB), Qwen3.5-9B, Gemma 4 12B, Granite 4.2 8B |
| 24–32 GB GPU / 36–48 GB Mac | 27–35B total at Q4 | **Qwen4-35B-A3B** (new local default ≥24 GB), Qwen3.8-27B, Gemma 4 31B/26B-A4B, Muse Glimmer 30B, Inkling 2 Mini |
| 48–80 GB GPU / 64–128 GB Mac | 70–120B MoE at Q4–FP8 | gpt-oss-120b, Mistral Small 4, Nemotron 3.5, OLMo 3.1 32B at high quant |
| Multi-GPU node / 256 GB+ unified | 300B+ MoE | GLM-5.3-Flash, DeepSeek V4.1 Flash, MiniMax M3.1-Flash |
| Cluster only | 700B–2.8T | Kimi K3.1 Pro, GLM-5.3, Mistral Large 4, DeepSeek V4 Pro — usually cheaper via API, see [Cloud Providers](../awesome-ai-cloud-providers/README.md) |

**Not local (Dec 2026):** MiniMax M4, GLM-5.4, Qwen4-Max are API-only with no published weights. Do not list them as downloadable.

### Quantization formats

- [GGUF](https://github.com/ggml-org/llama.cpp) — universal CPU+GPU hybrid offload format for llama.cpp/Ollama/LM Studio/KoboldCpp. Q4_K_M is the everyday knee; Q5_K_M/Q6_K if room; Q8_0 near-lossless; IQ-quants below ~4 bpw. Best for: anything that must split across GPU+RAM. Watch out: below ~3 bpw quality drops fast.
- [AWQ / GPTQ](https://d-central.tech/llm-quantization-formats/) — 4-bit weight-only safetensors for GPU serving. Best for: vLLM/SGLang throughput. Watch out: AutoAWQ/AutoGPTQ tooling archived/read-only; format lives on in the serving engines, GPTQModel is the maintained quantizer.
- [MLX](https://github.com/ml-explore/mlx) — Apple Silicon native, 4-bit ≈ 4.5 bpw. Best for: Mac-first. Watch out: narrower model coverage than GGUF.
- [EXL3 (ExLlamaV3)](https://github.com/turboderp-org/exllamav3) — mixed/trellis bitrate, dial exact bpw to fill a card; EXL2/ExLlamaV2 archived. Best for: single NVIDIA GPU, max quality-per-VRAM. Watch out: NVIDIA-only, model must fully fit.
- FP8 / NVFP4 / MXFP4 — datacenter/Blackwell native formats; gpt-oss ships MXFP4, Inkling 2 Mini ships NVFP4/MXFP8. Best for: H100/B200-class serving. Watch out: older GPUs fall back or fail.

### Where to get them

- [Hugging Face](https://huggingface.co) — canonical weights + model cards + license files; check the card, not a blog, for size/license/context. Best for: everything. Watch out: community quants vary; prefer publisher or known quantizers (Unsloth, bartowski-style GGUFs), and scan downloads (gguf-radar below).
- [Ollama library](https://ollama.com/library) — one-command pulls (`ollama run <model>`), curated tags. Best for: fastest start. Watch out: tag names hide exact checkpoint/quant; `deepseek-r1:32b` is a distill, not DeepSeek-R1.
- [Unsloth](https://github.com/unslothai/unsloth) — run + train locally, dynamic GGUF/MLX quants, day-0 support for Qwen4/DeepSeek-V4.1/Gemma 4/FLUX (Dec 2026). Apache-2.0. Best for: quants that fit + fine-tuning. Watch out: dynamic low-bit quants trade quality; check per-model notes. *In our stack: starred, used for local quants/training.*
- [gguf-radar](https://github.com/Root0ne/gguf-radar) — scans GGUF files for hidden malware and poisoned chat templates without running them, builds clean copies. MIT, ~887★ (Dec 2026). Best for: vetting community downloads. Watch out: a clean scan is not a quality guarantee. *In our stack: starred Dec 2026.*
- [llmfit](https://github.com/AlexsJones/llmfit) — one command to find what runs on your hardware across models/providers. MIT. Best for: sizing before downloading. Watch out: estimates, not measurements.

## Tiny (<4B) — phone, laptop, CPU, edge

- [Gemma 4 E2B / E4B](https://huggingface.co/google) — Google edge models, 2.3B/4.5B effective (5.1B/8B with embeddings), text+image+audio, 128K context. Apache-2.0 (Gemma 4 switched from custom Gemma terms — verified Dec 2026). Best for: on-device multimodal. Watch out: effective ≠ total params; memory is set by total.
- [Qwen3.5 small (0.8B–9B)](https://huggingface.co/Qwen) — dense multimodal, 262K context, tool calling. Apache-2.0. Best for: strongest small scores, agent/tool work at 9B. Watch out: check which size card you pulled; licenses can differ per checkpoint in a family.
- [Phi-4-mini](https://huggingface.co/microsoft) — 3.8B dense reasoning, 128K. MIT. Best for: cleanest license at this size. Watch out: early-2025 model, text-only; newer Phi-4-reasoning-vision-15B adds images (check model card).
- [SmolLM3-3B](https://huggingface.co/HuggingFaceTB) — 3.1B, fully open (weights+data+recipe), 64K→128K YaRN. Apache-2.0. Best for: research/transparency, fine-tuning base. Watch out: six native languages.
- [Granite 4.2 3B](https://huggingface.co/ibm-granite) — IBM enterprise small model, tool calling, 128K→512K. Apache-2.0. Best for: tool use under a plain license. Watch out: text-only. *In our stack: Granite 8B runs in our llama.cpp router mix (see 7–14B).*
- [Ministral 3 3B/8B/14B](https://huggingface.co/mistralai) — Mistral edge line with vision. Apache-2.0. Best for: European vendor, single-GPU/edge. Watch out: trails Qwen on some chat tests per Dec 2026 roundups.
- [Nemotron 3 Nano 4B](https://huggingface.co/nvidia) — NVIDIA edge-agent model, up to 262K. NVIDIA Nemotron Open Model License (custom). Best for: NVIDIA hardware. Watch out: English/code focus, custom license.
- [Llama 3.2 1B/3B](https://huggingface.co/meta-llama) — Meta legacy small models, everywhere in Ollama. Llama Community License (custom, gated). Best for: compatibility with old tooling. Watch out: Llama line is frozen at Llama 4 (Apr 2025); Meta's 2026 open line is Muse (below). Prefer Apache alternatives for new work.
- [DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) — R1 reasoning distilled into Qwen2.5-Math-1.5B. MIT. Best for: tiny reasoning experiments. Watch out: distill ≠ R1; long thought traces need context headroom.

## 7–14B — one consumer GPU, serious local work

- [Qwen3.5-9B](https://huggingface.co/Qwen) — 9B dense multimodal, 262K. Apache-2.0, ~4.5 GiB at 4-bit (estimate). Best for: tool calling/agents on 16–24 GB. Watch out: verify exact checkpoint; Qwen family licensing splits at flagship sizes.
- [Granite 4.2 8B](https://huggingface.co/ibm-granite) — 8.8B dense, reasoning-before-tool-calls, 128K→512K. Apache-2.0. Best for: enterprise tool/agentic workflows. Watch out: text-only. *In our stack: tuned Granite 8B in the llama.cpp router alongside Qwen.*
- [Gemma 4 12B](https://huggingface.co/google) — 12B dense, text+image+audio, 256K. Apache-2.0. Best for: 16 GB laptop multimodal. Watch out: unified build has no separate vision/audio encoders; check card for your runtime.
- [OLMo 3 7B / OLMo 3.1](https://huggingface.co/allenai) — Ai2 fully open (data, code, checkpoints). Apache-2.0. Best for: transparency/research. Watch out: English-focused, shorter context than Qwen/Gemma peers.
- [DeepSeek-R1-Distill-Qwen-7B/14B, R1-Distill-Llama-8B](https://huggingface.co/deepseek-ai) — R1 distills on Qwen2.5/Llama-3.1 bases; 8B fits an 8 GB card at Q4, 14B ~9–12 GB. MIT. Best for: local reasoning style on small hardware. Watch out: previous generation; newer Qwen/Gemma usually win general work.
- [gpt-oss-20b](https://huggingface.co/openai) — OpenAI open MoE, 21B total/3.6B active, MXFP4, card says runs within 16 GB. Apache-2.0. Best for: reasoning on a 16 GB machine. Watch out: total params still set memory; Harmony format/tooling differs from ChatML models.

## 27–35B — the single-GPU sweet spot (24–32 GB)

- [Qwen4-35B-A3B](https://huggingface.co/Qwen) — first open Qwen 4 (Dec 3–4, 2026): 35B MoE/3B active (+ Engram table per some sources), 1M native context, image input. Apache-2.0. 4-bit GGUF reported ~22–33 GB depending on build — check model card. Best for: **default local coding/agent pick ≥24 GB**. Watch out: sources disagree on exact footprint; leave KV-cache headroom. *In our stack: Qwen family is our local primary (Qwen3.8-27B served locally; Qwen3.8-Flash-Next via Strata).*
- [Qwen3.8-27B](https://huggingface.co/Qwen) — 27B dense, image+video input, 262K→1M with YaRN. Apache-2.0. Best for: best all-round dense model on one GPU. Watch out: dense = slower per token than A3B MoE at same memory. *In our stack: run/evaluated locally for agent roles, GGUF + MTP speculative decoding on RTX 4090.*
- [Gemma 4 31B / 26B-A4B](https://huggingface.co/google) — 30.7B dense / ~25B MoE with ~4B active, 256K, multimodal. Apache-2.0. Best for: safest default, laptop-to-workstation family consistency. Watch out: E-model "effective params" marketing — size by total.
- [Muse Glimmer 30B](https://huggingface.co/meta-llama) — Meta's 2026 open line (Llama retired): ~29.6B dense, 131K+. Apache-2.0. Best for: Meta-ecosystem local model without Llama license. Watch out: gated Muse Spark Open flagship is a different, custom-license beast (below).
- [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) — Thinking Machines looped MoE, 26.4B total/3.4B active per pass (5.4B effective), ~20 GB NVFP4/MXFP8 checkpoint, text+image, 1M context; Base checkpoint Dec 11, 2026. Apache-2.0. Best for: 32 GB Mac / DGX Spark / 32 GB GPU. Watch out: looped architecture — runtime support varies; check your engine. *In our stack: evaluated locally for agent roles.*
- [OLMo 3.1 32B](https://huggingface.co/allenai) — 32B dense Think/Instruct, fully open. Apache-2.0. Best for: research-grade transparency at workstation size. Watch out: 64K context class, behind Qwen on agent work.
- [DeepSeek-R1-Distill-Qwen-32B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-32B) — R1 distill on Qwen2.5-32B, ~18–20 GB at Q4. MIT. Best for: max distill quality on a 24 GB card. Watch out: 2025-generation base; Qwen4/Qwen3.8 supersede for most jobs.
- [MedGemma 2 26B-A4B / E4B](https://huggingface.co/google) — health-AI Gemma 4 derivative (Dec 3, 2026), 26B MoE + E4B offline sizes, medical text/image/audio. **HAI-DEF Terms (gated, custom) — not Apache-2.0**, unlike base Gemma 4. Best for: local clinical-document workflows under supervision. Watch out: explicitly not a medical device; regulatory responsibility is yours.

## 70B+ and MoE — workstation to cluster

- [gpt-oss-120b](https://huggingface.co/openai) — 117B/5.1B active MoE. Apache-2.0, fits one 80 GB GPU. Best for: permissive big-model serving on one datacenter card. Watch out: MXFP4-native; check engine support.
- [Mistral Small 4](https://huggingface.co/mistralai) — 119B/6.5B active MoE, 256K. Apache-2.0. Best for: efficient European MoE. Watch out: "Small" is a lie — 119B total still needs workstation memory.
- [Nemotron 3.5](https://huggingface.co/nvidia) — NVIDIA MoE line incl. Super-VL 120B/12B active multimodal 1M and a 2-bit Bolt build reported under 24 GB (check model card; one Dec index dropped a Bolt variant for a missing license file). OpenMDW/custom license. Best for: NVIDIA-stack serving. Watch out: license file presence varies by checkpoint — verify before recommending.
- [GLM-5.3-Flash](https://huggingface.co/zai-org) — Z.ai 320B/18B active MoE, 1M context, multimodal. MIT. Best for: mid-size server, agents/coding, clean license. Watch out: 2–4 big GPUs or 256 GB+ unified memory; flagship GLM-5.3 (~744–753B) is custom-license.
- [DeepSeek V4.1 Flash (incl. 1214 update, Dec 14, 2026)](https://huggingface.co/deepseek-ai) — 552B backbone (+Engram; totals reported 552–763B — check model card), 8–16B active, 1M context, agent/computer-use update. MIT. Best for: cheapest strong open agent model, self-hosted or API. Watch out: multi-GPU/high-unified-memory only; active params ≠ footprint.
- [DeepSeek V4 Pro](https://huggingface.co/deepseek-ai) — ~1.6T/49B active MoE, 1M. MIT. Best for: permissive frontier reasoning on a cluster. Watch out: cluster economics usually lose to its own API.
- [Kimi K3.1 Pro](https://huggingface.co/moonshotai) — Moonshot flagship, 2.8T/~104B active, 1M, top open-weight rankings Dec 2026. Custom Kimi license (MaaS/revenue clauses). Best for: maximum open quality via API/host. Watch out: 8-GPU-class self-host; license is not MIT/Apache despite "open weights" headlines.
- [Mistral Large 4](https://huggingface.co/mistralai) — ~1T/49–52B active MoE, 1M, text+image. Mistral Ecosystem Open-Weight License (custom). Best for: European frontier model. Watch out: Small 4 is the Apache one; Large is not.
- [MiniMax M3.1-Flash / M3](https://huggingface.co/MiniMaxAI) — ~428B/23B active native multimodal MoE, 1M. MiniMax Community License (attribution; approval above revenue threshold). Best for: multimodal agents on SGLang, 4×B300-class reference config. Watch out: M4 (Dec 2026) is API-only, no weights; M2.7 was non-commercial.
- [Muse Spark Open](https://huggingface.co/meta-llama) — Meta flagship open weights, 816B-A42B, 1M. Gated, custom Muse license. Best for: Meta-ecosystem frontier. Watch out: Glimmer 30B is the Apache local one; Spark Open is server-class + gated.
- [Amazon Ergo](https://huggingface.co/amazon) — 1.1T/55B active MoE open weights (Dec 1, 2026), coding/agent focus. Amazon Ergo Open-Weights License (custom). Best for: Bedrock/cluster. Watch out: check model card for exact repo/license before citing.
- [Llama 4 / Llama 3.3 70B](https://huggingface.co/meta-llama) — legacy Meta line, still widely quantized/served. Llama Community License (custom). Best for: existing pipelines. Watch out: frozen since Apr 2025; new work should start from Qwen/Gemma/Muse Glimmer.

## Vision, audio, embedding, reranker (small specialists)

- [Qwen-VL family](https://huggingface.co/Qwen) — vision-language Qwens; also the text-encoder lineage inside MiniMax H3. Apache-2.0 on most sizes (check card). Best for: local image understanding/OCR-ish work. Watch out: vision towers add memory beyond the LLM size. *In our stack: Qwen-VL + Qwen-Image in local media pipelines.*
- [EmbeddingGemma 2](https://huggingface.co/google) — 740M multimodal embedding (text/code/image/audio/video), 768 dims, 8K. Apache-2.0. Best for: on-device multimodal RAG. Watch out: truncatable dims trade recall.
- [BGE-M3 + BGE Reranker v2-M3](https://huggingface.co/BAAI) — multilingual embedding + cross-encoder reranker pair, ~2.1–2.3 GB each. Apache-2.0. Best for: classic local RAG. Watch out: run embedder/reranker on CPU or between generations if VRAM is tight.
- [Qwen3-Embedding / Qwen3-Reranker](https://huggingface.co/Qwen) — Qwen retrieval pair up to 8B embedder. Check model card for license per size. Best for: high-quality local search. Watch out: 8B embedder is not "small" — budget it like an LLM.
- [Nomic Embed Text v2](https://huggingface.co/nomic-ai) — ~1.9 GB embedding model. Apache-2.0. Best for: lightweight RAG. Watch out: pair with a reranker for precision.
- [Whisper large-v3-turbo](https://huggingface.co/openai) — OpenAI speech-to-text, ~1.5 GB class. MIT. Best for: local transcription via whisper.cpp/faster-whisper (see Engines list). Watch out: distil-Whisper variants trade accuracy for speed. *In our stack: Whisper for recordings/voice notes.*
- [Kokoro-82M](https://huggingface.co/hexgrad) — tiny TTS, ~0.3 GB. Apache-2.0. Best for: local voice out. Watch out: voice cloning needs bigger models (Qwen3-TTS in our ComfyUI stack).
- [ACE-Step](https://github.com/ace-step/ACE-Step) — local music generation. MIT. Best for: score/underscore generation in ComfyUI. Watch out: exact-duration/headroom control needs workflow care. *In our stack: ACE-Step 1.5 XL SFT on local ComfyUI.*

## Image and video (local media models)

Run these in [ComfyUI](../awesome-ai-engines-inference-harness/README.md), one big model at a time on consumer cards; unload the LLM first.

- [FLUX family (FLUX.1 Schnell/Dev, FLUX.2 Klein)](https://huggingface.co/black-forest-labs) — leading open image generation; Schnell FP8 checkpoint ~16.1 GiB in ComfyUI. Schnell Apache-2.0; Dev/Kontext-class licenses restrict commercial output — check per model. Best for: text-to-image quality. Watch out: license differs by variant; text encoder + VAE add memory.
- [Qwen-Image 2.1](https://huggingface.co/Qwen) — instruction image edit/generation, legible in-image text, native 2K, multi-reference edit. Check model card license. Best for: editing + text-heavy images. Watch out: int8 builds are the practical local route. *In our stack: Qwen-Image 2.1 int8 on local ComfyUI.*
- [Stable Diffusion 3.5 / SDXL](https://huggingface.co/stabilityai) — older diffusion line, huge LoRA ecosystem. Stability custom licenses. Best for: small GPUs, LoRA libraries. Watch out: FLUX/Qwen-Image/Z-Image usually win quality in Dec 2026.
- [Z-Image](https://huggingface.co/Tongyi-MAI) — fast image model for smaller GPUs. Check model card. Best for: iteration speed. Watch out: verify exact variant/license.
- [Wan 2.1/2.2](https://huggingface.co/Wan-AI) — open video generation; 14B FP8 ~13.3 GiB + umT5 encoder ~10.6 GiB in ComfyUI. Apache-2.0. Best for: local video quality. Watch out: heaviest job in the stack; start short/low-res, latents grow with frames.
- [LTX-2 / LTX-2.3](https://huggingface.co/Lightricks) — fast video generation. Check model card license. Best for: iteration speed over final quality. Watch out: quality ceiling below Wan/H3.
- [MiniMax H3 (H3-Base FL2VA/Ref2VA)](https://platform.minimax.io/docs/guides/local-deploy-h3) — joint 768p video + synchronized stereo audio, native ComfyUI 0.30+ templates with pruned INT8/NVFP4 Comfy-Org weights. **MiniMax H3 Community License: US/EU/UK/South Korea are excluded territories** without a separate license. Best for: audio-video generation with lip-sync/dialogue. Watch out: territory exclusion is the trap; 2K path is hosted-only. *In our stack: MiniMax H3 local installs in ComfyUI (int8 edit + FL2VA/Ref2VA) drive our film pipeline.*
- [MiniMax H3-Image](https://huggingface.co/MiniMaxAI) — H3-line image model (Nov 2026). H3-Image Community License, EU excluded per Dec sources. Best for: H3-consistent stills. Watch out: same territory trap as H3.
- [HunyuanVideo / CogVideoX / Mochi / Cosmos](https://huggingface.co/tencent) — alternative open video families in ComfyUI. Licenses vary — check model card. Best for: specific looks/control nets. Watch out: support quality varies wildly by family.

## License cheat sheet

- **MIT:** DeepSeek V4 line + R1 distills, GLM-5.3-Flash, Phi-4-mini, Whisper.
- **Apache-2.0:** Qwen4-35B-A3B, Qwen3.8-27B, Qwen3.5 small, Gemma 4 (all sizes — changed from old Gemma terms), EmbeddingGemma 2, gpt-oss, Granite 4.2, Ministral 3, Mistral Small 4, SmolLM3, OLMo 3.1, Muse Glimmer 30B, Inkling 2 Mini, FLUX.1 Schnell, Wan.
- **Custom — read before shipping:** Kimi K3.1 Pro, GLM-5.3 flagship, Mistral Large 4, MiniMax M3/M3.1-Flash (community), MiniMax H3/H3-Image (territory-excluded), Muse Spark Open (gated), Amazon Ergo, Nemotron (NVIDIA/OpenMDW), MedGemma 2 (HAI-DEF gated), Llama 3/4 (community), SD3.5 (Stability), FLUX Dev-class.
- **API-only, no weights (Dec 2026):** MiniMax M4, GLM-5.4, Qwen4-Max. See [Cloud Providers](../awesome-ai-cloud-providers/README.md).

## Sources / further reading

- [Best Open-Source LLMs in 2026 — AgentsCamp](https://agentscamp.com/guides/comparisons/best-open-source-llms-2026) — Dec 2026 family/license/hardware-tier map, verified against model cards 2026-12-14.
- [Best Open-Weight Models (December 2026) — LeanOps](https://leanopstech.com/blog/best-open-weight-models-december-2026/) — Qwen4-35B-A3B, DeepSeek V4.1 Flash 1214, per-model HF-card sizes/licenses.
- [Open-weight models to self-host — LLM Ops Guide](https://llmopsguide.com/articles/open-weight-models) — license table, Dec 13, 2026 card checks.
- [Best small language models 2026 — VDF](https://vdf.ai/blog/best-small-language-models/) — SLM shortlist checked against HF cards Oct 2026.
- [Quantization formats compared — D-Central](https://d-central.tech/llm-quantization-formats/) — GGUF vs MLX vs EXL3 vs AWQ/GPTQ vs FP8, archived-tooling warnings.
- [VRAM & KV cache calculator — RigBase](https://www.getrigbase.com/can-it-run/) — fit math per format/hardware, updated Dec 16, 2026.
- [Run and self-host MiniMax H3 — MiniMax docs](https://platform.minimax.io/docs/guides/local-deploy-h3) — official ComfyUI/SGLang paths + license territory terms.
- [rafska/awesome-local-llm](https://github.com/rafska/awesome-local-llm) — external awesome list for local LLM tooling (GitHub search, Dec 2026).
- [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) — general LLM list.
- Model cards on [Hugging Face](https://huggingface.co) are the authority for size/license/context; this list is a dated map, not a substitute.
