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
- [BitNet b1.58 2B4T](https://github.com/microsoft/BitNet) — Microsoft native ternary ({-1,0,+1}, 1.58-bit) 2B model trained on 4T tokens, ~0.4 GB class, CPU-friendly. MIT code (~42.9k★, pushed Jul 2026); check model card for weights license. Best for: edge/CPU experiments where memory is the binding constraint. Watch out: needs BitNet kernels to see the speed win; quality trails good 4-bit 2–4B models — research-grade, not a default.
- [DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) — R1 reasoning distilled into Qwen2.5-Math-1.5B. MIT. Best for: tiny reasoning experiments. Watch out: distill ≠ R1; long thought traces need context headroom.

## 7–14B — one consumer GPU, serious local work

- [Qwen3.5-9B](https://huggingface.co/Qwen) — 9B dense multimodal, 262K. Apache-2.0, ~4.5 GiB at 4-bit (estimate). Best for: tool calling/agents on 16–24 GB. Watch out: verify exact checkpoint; Qwen family licensing splits at flagship sizes.
- [Granite 4.2 8B](https://huggingface.co/ibm-granite) — 8.8B dense, reasoning-before-tool-calls, 128K→512K. Apache-2.0. Best for: enterprise tool/agentic workflows. Watch out: text-only. *In our stack: tuned Granite 8B in the llama.cpp router alongside Qwen.*
- [Gemma 4 12B](https://huggingface.co/google) — 12B dense, text+image+audio, 256K. Apache-2.0. Best for: 16 GB laptop multimodal. Watch out: unified build has no separate vision/audio encoders; check card for your runtime.
- [OLMo 3 7B / OLMo 3.1](https://huggingface.co/allenai) — Ai2 fully open (data, code, checkpoints). Apache-2.0. Best for: transparency/research. Watch out: English-focused, shorter context than Qwen/Gemma peers.
- [DeepSeek-R1-Distill-Qwen-7B/14B, R1-Distill-Llama-8B](https://huggingface.co/deepseek-ai) — R1 distills on Qwen2.5/Llama-3.1 bases; 8B fits an 8 GB card at Q4, 14B ~9–12 GB. MIT. Best for: local reasoning style on small hardware. Watch out: previous generation; newer Qwen/Gemma usually win general work.
- [gpt-oss-20b](https://huggingface.co/openai) — OpenAI open MoE, 21B total/3.6B active, MXFP4, card says runs within 16 GB. Apache-2.0. Best for: reasoning on a 16 GB machine. Watch out: total params still set memory; Harmony format/tooling differs from ChatML models.

- [MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) — OpenBMB/ModelBest small MoE (Dec 3–4, 2026): 15B total/2.5B active, ~512K context (one catalog says 524K — check model card), GGUF/MLX day-0. Apache-2.0. Best for: phone/laptop agent work, small-MoE speed at 16 GB. Watch out: English/Chinese focus per Dec 2026 catalogs; brand-new, runtime support still settling. A 2B sibling (`openbmb/MiniCPM5-2B`) covers the tiny tier.
- [CellGemma E4B](https://huggingface.co/google/cellgemma-e4b) — Google DeepMind virtual-cell model on Gemma 4 E4B (Dec 1, 2026): 8B total/4.5B effective, predicts gene-expression response to perturbations, single workstation GPU. Apache-2.0. Best for: local biology research. Watch out: specialist science model, not a chat model; vendor benchmarks vs a mean-shift baseline only (Dec 2026).

## 27–35B — the single-GPU sweet spot (24–32 GB)

- [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) — first open Qwen 4 (Dec 3–4, 2026): 35B MoE/3B active **plus a ~20B Engram n-gram table (56.8B stored total)**, 1M native context, image+video input. Apache-2.0. Footprint conflict resolved (Dec 2026): 4-bit download is ~32–35 GB *including* the ~11.5 GB Engram table; core weights alone are ~20–24 GB, and with llama.cpp lazy/mmap mode the table can stay on SSD, so ~20.5 GB resident (Unsloth UD-IQ4_XS) fits 24 GB — sources quoting ~22 GB mean core/resident, ~33 GB mean full download. Best for: **default local coding/agent pick ≥24 GB**. Watch out: budget disk for the full download and KV-cache headroom (20 KiB/token at BF16 per Dec 2026 header analysis; 1M context ≈ 20 GiB KV). *In our stack: Qwen family is our local primary (Qwen3.8-27B served locally; Qwen3.8-Flash-Next via Strata).*
- [Qwen3.8-27B](https://huggingface.co/Qwen) — 27B dense, image+video input, 262K→1M with YaRN. Apache-2.0. Best for: best all-round dense model on one GPU. Watch out: dense = slower per token than A3B MoE at same memory. *In our stack: run/evaluated locally for agent roles, GGUF + MTP speculative decoding on RTX 4090.*
- [Gemma 4 31B / 26B-A4B](https://huggingface.co/google) — 30.7B dense / ~25B MoE with ~4B active, 256K, multimodal. Apache-2.0. Best for: safest default, laptop-to-workstation family consistency. Watch out: E-model "effective params" marketing — size by total.
- [Muse Glimmer 30B](https://huggingface.co/meta-llama) — Meta's 2026 open line (Llama retired): ~29.6B dense, 131K+. Apache-2.0. Best for: Meta-ecosystem local model without Llama license. Watch out: gated Muse Spark Open flagship is a different, custom-license beast (below).
- [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) — Thinking Machines looped MoE, 26.4B total/3.4B active per pass (5.4B effective), ~20 GB NVFP4/MXFP8 checkpoint, text+image, 1M context; Base checkpoint Dec 11, 2026. Apache-2.0. Best for: 32 GB Mac / DGX Spark / 32 GB GPU. Watch out: looped architecture — runtime support varies; check your engine. *In our stack: evaluated locally for agent roles.*
- [OLMo 3.1 32B](https://huggingface.co/allenai) — 32B dense Think/Instruct, fully open. Apache-2.0. Best for: research-grade transparency at workstation size. Watch out: 64K context class, behind Qwen on agent work.
- [DeepSeek-R1-Distill-Qwen-32B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-32B) — R1 distill on Qwen2.5-32B, ~18–20 GB at Q4. MIT. Best for: max distill quality on a 24 GB card. Watch out: 2025-generation base; Qwen4/Qwen3.8 supersede for most jobs.
- [MedGemma 2 26B-A4B / E4B](https://huggingface.co/google/medgemma-2-26B-A4B-it) — health-AI Gemma 4 derivative (Dec 3, 2026), 26B MoE + E4B offline sizes, medical text/image/audio. **HAI-DEF Terms (gated, custom) — not Apache-2.0**, unlike base Gemma 4. Best for: local clinical-document workflows under supervision. Watch out: explicitly not a medical device; regulatory responsibility is yours.

## 70B+ and MoE — workstation to cluster

- [gpt-oss-120b](https://huggingface.co/openai) — 117B/5.1B active MoE. Apache-2.0, fits one 80 GB GPU. Best for: permissive big-model serving on one datacenter card. Watch out: MXFP4-native; check engine support.
- [Mistral Small 4](https://huggingface.co/mistralai) — 119B/6.5B active MoE, 256K. Apache-2.0. Best for: efficient European MoE. Watch out: "Small" is a lie — 119B total still needs workstation memory.
- [Nemotron 3.5](https://huggingface.co/nvidia) — NVIDIA MoE line incl. Super-VL 120B/12B active multimodal 1M and a 2-bit Bolt build reported under 24 GB (check model card; one Dec index dropped a Bolt variant for a missing license file). OpenMDW/custom license. Best for: NVIDIA-stack serving. Watch out: license file presence varies by checkpoint — verify before recommending.
- [GLM-5.3-Flash](https://huggingface.co/zai-org) — Z.ai 320B/18B active MoE, 1M context, multimodal. MIT. Best for: mid-size server, agents/coding, clean license. Watch out: 2–4 big GPUs or 256 GB+ unified memory; flagship GLM-5.3 (~744–753B) is custom-license.
- [DeepSeek V4.1 Flash (incl. 1214 update, Dec 14, 2026)](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) — parameter conflict resolved (Dec 2026): **552B backbone + ~197B Engram tables + ~14B MTP/DSpark head + vision ≈ 763B stored total** (safetensors count 763.2B; ~510 GB checkpoint), 8B active prefill / 16B decode, 1M context, agent/computer-use update. MIT. Engram tables can offload to SSD in some runtimes, which is why resident-memory figures vary. Best for: cheapest strong open agent model, self-hosted or API. Watch out: multi-GPU/high-unified-memory only; active params ≠ footprint.
- [DeepSeek V4 Pro](https://huggingface.co/deepseek-ai) — ~1.6T/49B active MoE, 1M. MIT. Best for: permissive frontier reasoning on a cluster. Watch out: cluster economics usually lose to its own API.
- [Kimi K3.1 Pro](https://huggingface.co/moonshotai) — Moonshot flagship, 2.8T/~104B active, 1M, top open-weight rankings Dec 2026. Custom Kimi license (MaaS/revenue clauses). Best for: maximum open quality via API/host. Watch out: 8-GPU-class self-host; license is not MIT/Apache despite "open weights" headlines.
- [Mistral Large 4](https://huggingface.co/mistralai) — ~1T/49–52B active MoE, 1M, text+image. Mistral Ecosystem Open-Weight License (custom). Best for: European frontier model. Watch out: Small 4 is the Apache one; Large is not.
- [MiniMax M3.1-Flash / M3](https://huggingface.co/MiniMaxAI) — ~428B/23B active native multimodal MoE, 1M. MiniMax Community License (attribution; approval above revenue threshold). Best for: multimodal agents on SGLang, 4×B300-class reference config. Watch out: M4 (Dec 2026) is API-only, no weights; M2.7 was non-commercial.
- [Muse Spark Open](https://huggingface.co/meta-llama) — Meta flagship open weights, 816B-A42B, 1M. Gated, custom Muse license. Best for: Meta-ecosystem frontier. Watch out: Glimmer 30B is the Apache local one; Spark Open is server-class + gated.
- [Amazon Ergo](https://huggingface.co/Amazon-FMR/Ergo) — 1.1T/55B active MoE open weights (Dec 1, 2026), 1M context, text-only, coding/agent focus. Exact repos (verified Dec 2026): `Amazon-FMR/Ergo` MXFP4 626 GB, `Amazon-FMR/Ergo-mxfp8` 1.17 TB, `Amazon-FMR/Ergo-bf16` 2.22 TB, plus `Amazon-FMR/Ergo-dspark` speculative-decoding draft. Amazon Ergo Open-Weights License (custom; MaaS revenue clause per Dec 2026 license reads — check LICENSE.md). Best for: Bedrock/cluster. Watch out: smallest checkpoint is 626 GB; no single-GPU/Mac build.
- [Llama 4 / Llama 3.3 70B](https://huggingface.co/meta-llama) — legacy Meta line, still widely quantized/served. Llama Community License (custom). Best for: existing pipelines. Watch out: frozen since Apr 2025; new work should start from Qwen/Gemma/Muse Glimmer.

## Vision, audio, embedding, reranker (small specialists)

### Vision-language

- [Qwen-VL family (Qwen3-VL / Qwen2.5-VL)](https://huggingface.co/Qwen) — vision-language Qwens, 2B–235B class, strong OCR/video/GUI grounding; also the text-encoder lineage inside MiniMax H3. Apache-2.0 on most sizes, but flagship checkpoints (72B/235B class) carry the Qwen Research License per Dec 2026 reads — check card per size. Best for: local image understanding/OCR-ish work. Watch out: vision towers add memory beyond the LLM size. *In our stack: Qwen-VL + Qwen-Image in local media pipelines.*
- [InternVL3 / 3.5](https://github.com/OpenGVLab/InternVL) — OpenGVLab native-multimodal VLMs, 1B–241B class. License conflict flagged (Dec 2026): sources split MIT vs Apache-2.0 (permissive either way, up to at least 38B) — check exact card. Best for: permissive-license VLM alternative to Qwen. Watch out: repo last pushed Sep 2025 (Dec 2026 check) — weights live on HF, code cadence is slow.
- [Molmo 3 4B/8B](https://huggingface.co/allenai/Molmo3-8B) — Ai2 fully-open VLM (Dec 3, 2026): 4.9B/8.7B, pointing/segmentation/3D grounding heads. Apache-2.0 weights, but Ai2 notes some training data is academic/non-commercial only — flag before commercial shipping. Best for: visual grounding/pointing, research transparency. Watch out: shipped FP32-only at launch (Dec 2026); quantize or budget ~35 GB for the 8B, and vLLM needs Ai2's plugin.
- [MiniCPM-V 4.7](https://github.com/OpenBMB/MiniCPM-V) — OpenBMB edge VLM line, 1B (official Q4_K_M GGUF ~672 MB) and 35B-A3B MoE variants, GGUF/int4/AWQ/GPTQ/FP8 builds. Apache-2.0 (Dec 2026). Best for: phone/edge vision. Watch out: verify variant — the 35B-A3B is a workstation model wearing an edge brand.
- [Pixtral 12B](https://huggingface.co/mistralai) — Mistral vision model. Apache-2.0. Best for: document/chart understanding under a clean license. Watch out: older generation vs Qwen3-VL/Molmo 3 (Dec 2026).
- [SmolVLM2 256M/500M/2.2B](https://huggingface.co/HuggingFaceTB) — HuggingFace tiny VLMs, Apache-2.0, video-capable, sub-GB at 256M. Best for: smallest usable local vision. Watch out: 16K context class; quality ceiling is low.
- LLaVA / LLaVA-OneVision — legacy VLM line (Apache-2.0 code; fine-tuning data carries upstream terms). Superseded by Qwen3-VL/InternVL/Molmo for new work (Dec 2026); keep only for old pipelines.

### Embedding and reranker

- [EmbeddingGemma 2](https://huggingface.co/google) — 740M multimodal embedding (text/code/image/audio/video), 768 dims, 8K. Apache-2.0. Best for: on-device multimodal RAG. Watch out: truncatable dims trade recall.
- [BGE-M3 + BGE Reranker v2-M3](https://huggingface.co/BAAI) — multilingual embedding (dense+sparse+multi-vector) + cross-encoder reranker pair, ~2.1–2.3 GB each. License conflict flagged (Dec 2026): sources split MIT vs Apache-2.0 by checkpoint — check the exact card; either is permissive. Best for: classic local RAG. Watch out: run embedder/reranker on CPU or between generations if VRAM is tight.
- [Qwen3-Embedding / Qwen3-Reranker](https://huggingface.co/Qwen) — Qwen retrieval pair, 0.6B/4B/8B, 32K context. Apache-2.0 (verified Nov–Dec 2026). Best for: high-quality local search. Watch out: 8B embedder is not "small" — budget it like an LLM.
- [Nomic Embed Text v2](https://huggingface.co/nomic-ai) — ~1.9 GB embedding model. Apache-2.0. Best for: lightweight RAG. Watch out: pair with a reranker for precision.
- [Jina Embeddings v5 + Jina Reranker v3.5](https://huggingface.co/jinaai/jina-embeddings-v5-text-nano) — strong small multilingual embedders (text nano/small, omni multimodal) and listwise reranker. **CC BY-NC 4.0 weights — non-commercial** (Dec 2026); commercial self-hosting needs a separate Elastic/Jina license. Best for: research/personal RAG quality-per-parameter. Watch out: the license is the trap; Qwen3/BGE are the permissive picks.
- [mxbai-embed-large-v1 + mxbai-rerank-large-v2](https://huggingface.co/mixedbread-ai/mxbai-embed-large-v1) — Mixedbread 335M English embedder (1024 dims, 512 context) + 1.54B multilingual reranker. Apache-2.0 (Dec 2026). Best for: proven English RAG baseline. Watch out: 512-token embedder context is short by Dec 2026 standards.
- [Snowflake Arctic Embed L v2.0](https://huggingface.co/Snowflake/snowflake-arctic-embed-l-v2.0) — 568M multilingual embedder, 1024 Matryoshka dims, 8K context. Apache-2.0. Best for: commercial-friendly multilingual retrieval where Jina's NC terms fail. Watch out: trails Qwen3-Embedding on Dec 2026 MTEB reads.

### Speech: STT and TTS

- [Whisper large-v3-turbo](https://huggingface.co/openai) — OpenAI speech-to-text, ~1.5 GB class. MIT. Best for: local transcription via whisper.cpp/faster-whisper (see Engines list). Watch out: distil-Whisper variants trade accuracy for speed. *In our stack: Whisper for recordings/voice notes.*
- [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) — NVIDIA fast STT, 25 European languages, word timestamps. CC BY 4.0 (attribution; commercial OK, Dec 2026). Best for: speed-first local transcription. Watch out: language coverage narrower than Whisper.
- [Qwen3-ASR 0.6B](https://huggingface.co/Qwen/Qwen3-ASR-0.6B) — Qwen small ASR. Apache-2.0. Best for: permissive-license STT beside a Qwen stack. Watch out: check language list on card.
- [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) — tiny TTS, ~0.3 GB. Apache-2.0. Best for: local voice out. Watch out: no voice cloning; cloning needs bigger models (Qwen3-TTS in our ComfyUI stack).
- [Qwen3-TTS 0.6B/1.7B](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-0.6B-Base) — cloning TTS, ~3 s reference, 10 languages. Apache-2.0 (Dec 2026). Best for: commercial-safe voice cloning. Watch out: autoregressive — slower per utterance than Kokoro/Piper. *In our stack: Qwen3-TTS in local ComfyUI.*
- [CosyVoice 2 / Fun-CosyVoice 3](https://github.com/QwenAudio/CosyVoice) — Alibaba streaming multilingual TTS + zero-shot cloning, 0.5B class. Apache-2.0 code+weights, ~24.8k★, pushed Dec 2026. Best for: streaming voice agents. Watch out: heavier runtime than Kokoro.
- [Piper](https://github.com/OHF-Voice/piper1-gpl) — CPU/Raspberry Pi TTS, 21–137 MB per voice, Home Assistant default. **GPL-3.0 engine** (Open Home Foundation successor; original Rhasspy Piper is archived MIT) — voice licenses vary per voice (Dec 2026). Best for: offline assistants on tiny hardware. Watch out: copyleft engine; no cloning.
- [Chatterbox](https://github.com/resemble-ai/chatterbox) — Resemble expressive cloning TTS (incl. Turbo/Multilingual). MIT, ~28.9k★. Best for: XTTS successor with a commercial-safe license. Watch out: one Nov 2026 license read says the repo is retired/unmaintained despite a Nov 2026 push — conflict flagged, verify before building on it. XTTS v2 itself is non-commercial (Coqui Public Model License) — do not ship it commercially.
- [F5-TTS](https://github.com/SWivid/F5-TTS) — flow-matching zero-shot cloning TTS. MIT code but **CC BY-NC 4.0 weights** (training-data terms, Dec 2026). Best for: personal/research cloning quality. Watch out: non-commercial weights despite the permissive repo license.
- [Fish Speech / Fish Audio](https://github.com/fishaudio/fish-speech) — multilingual cloning TTS up to server-class S2 Pro/Drama 3. License conflict flagged (Dec 2026): older weights CC BY-NC-SA/research, newer Community License allows commercial under a ~$500K revenue cap with no hosted-service use — check the exact checkpoint's license file. Best for: expressive multilingual cloning. Watch out: revenue cap + no-hosting clause.

### Code-specialist local models

General models above (Qwen4-35B-A3B, Qwen3.8-27B) are the Dec 2026 default even for code; these are the specialists worth knowing.

- [Qwen3-Coder 30B-A3B / Qwen3-Coder-Next 80B-A3B](https://huggingface.co/Qwen) — agentic coding MoEs, 256K context. Apache-2.0. Best for: dedicated local coder below/above the Qwen4 tier. Watch out: Qwen4-35B-A3B supersedes the 30B for most jobs (Dec 2026).
- [Devstral Small 2 24B / Devstral 2 123B](https://huggingface.co/mistralai) — Mistral agentic-coding models. Apache-2.0 (Dec 2026). Best for: multi-file SWE work on one GPU (Small 2, ~15 GB at 4-bit) or one 96 GB card (123B, tight). Watch out: dense = slower than A3B MoEs at same memory.
- [Codestral 22B](https://huggingface.co/mistralai) — fill-in-the-middle autocomplete specialist. **Mistral Non-Production License — non-commercial.** Best for: personal autocomplete. Watch out: Devstral is the Apache one; Codestral is not.
- [DeepSeek-Coder-V2-Lite 16B-A2.4B](https://huggingface.co/deepseek-ai) — small coding MoE. Custom DeepSeek license (check model card; not MIT like the V4 line). Best for: mid-range-card coding. Watch out: 2024 generation; Qwen/Devstral usually win now.
- [StarCoder2 3B/7B/15B](https://github.com/bigcode-project/starcoder2) — BigCode coder trained on permissively-licensed code, strong FIM. Weights under BigCode OpenRAIL-M (custom) despite Apache-2.0 code repo (Dec 2026). Best for: provenance-sensitive code completion. Watch out: legacy — repo untouched since Mar 2024; 16K context.
- Seed-Coder and other 2025 coder specialists: no verified-alive Dec 2026 successor found in this sweep — treat as superseded by Qwen3-Coder-Next/Devstral 2 unless a current card proves otherwise.

### Reasoning distills and draft models

- R1 distills (1.5B/7B/8B/14B/32B) are listed in their size tiers above; QwQ-32B is the legacy Qwen reasoning specialist — no verified QwQ successor found Dec 2026, its job absorbed by Qwen3.8/Qwen4 thinking modes. Watch out: distill ≠ frontier reasoner; long traces need context headroom.
- [EAGLE draft heads](https://github.com/SafeAILab/EAGLE) — speculative-decoding draft models paired to a specific target model. License varies per head (repo has no clear license file — check model card). Best for: 2–3× decode speedup on a fixed target. Watch out: head must match the exact target checkpoint; native MTP/DSpark heads (Qwen4, DeepSeek V4.1, Ergo-dspark, MiniCPM5-DSpark) increasingly ship in-checkpoint — see [Engines](../awesome-ai-engines-inference-harness/README.md) for runtime support rather than duplicating it here.

## Image and video (local media models)

Run these in [ComfyUI](../awesome-ai-engines-inference-harness/README.md), one big model at a time on consumer cards; unload the LLM first.

- [FLUX family (FLUX.1 Schnell/Dev, FLUX.2 dev/klein)](https://huggingface.co/black-forest-labs) — leading open image generation; Schnell FP8 checkpoint ~16.1 GiB in ComfyUI. FLUX.2 exists (dev Nov 2025, 32B; klein Jan 2026, 4B/9B): **only FLUX.1 Schnell and FLUX.2 klein 4B (~13 GB VRAM) are Apache-2.0**; FLUX.2 dev and klein 9B (~29 GB) are FLUX Non-Commercial (Dec 2026). Best for: text-to-image quality. Watch out: license differs by variant and the name does not tell you which; text encoder + VAE add memory.
- [FLUX 3 Image Klein](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) — Dec 2026 open-weight FLUX 3 sibling, ~5.6B, text-to-image + editing + multi-reference (up to 10 refs per Dec 2026 catalogs). FLUX Kommunity-style custom license (commercial under a revenue cap per Dec 2026 reads — check model card). Best for: current-gen FLUX on consumer cards. Watch out: FLUX 3.1 Image/Video flagships are API-only; do not confuse them with Klein weights.
- [Qwen-Image 2.1](https://huggingface.co/Qwen/Qwen-Image-2.1) — instruction image edit/generation, legible in-image text, native 2K, multi-reference edit. **Qwen Research License — non-commercial** (Dec 2026 license reads; older Qwen-Image/Edit-2511 are Apache-2.0, so do not assume the family license). Best for: editing + text-heavy images. Watch out: int8 builds are the practical local route. *In our stack: Qwen-Image 2.1 int8 on local ComfyUI.*
- [HiDream-I1 / HiDream-O1-Image](https://huggingface.co/HiDream-ai) — 17B sparse-MoE DiT (I1) and 8B O1 line. MIT transformer (Dec 2026), but bundled Llama-3.1 text encoder keeps its own license. Best for: permissive-license image generation. Watch out: four text encoders = heavy memory.
- [Chroma1-HD](https://huggingface.co/lodestones) — 8.9B community model pruned/retrained from FLUX.1 Schnell. Apache-2.0. Best for: FLUX-style quality without the Dev license question. Watch out: community model, no safety filter — output responsibility is yours.
- [Stable Diffusion 3.5 / SDXL](https://huggingface.co/stabilityai) — older diffusion line, huge LoRA ecosystem. Stability custom licenses. Best for: small GPUs, LoRA libraries. Watch out: FLUX/Qwen-Image/Z-Image usually win quality in Dec 2026.
- [Z-Image / Z-Image-Turbo](https://huggingface.co/Tongyi-MAI) — ~6B fast image model, fits ~16 GB. Apache-2.0 (Dec 2026). Best for: iteration speed on smaller GPUs. Watch out: Turbo is distilled (few steps); Base is the fine-tuning checkpoint.
- [Wan 2.1/2.2](https://huggingface.co/Wan-AI) — open video generation; 14B FP8 ~13.3 GiB + umT5 encoder ~10.6 GiB in ComfyUI. Apache-2.0. Best for: local video quality. Watch out: heaviest job in the stack; start short/low-res, latents grow with frames.
- [LTX-2 / LTX-2.3](https://huggingface.co/Lightricks) — fast joint audio-video generation. LTX-2 Community License: commercial only under ~$10M annual revenue (Dec 2026) — not plain Apache despite some listings saying so. Best for: iteration speed over final quality. Watch out: quality ceiling below Wan/H3; revenue cap.
- [MiniMax H3 (H3-Base FL2VA/Ref2VA)](https://platform.minimax.io/docs/guides/local-deploy-h3) — joint 768p video + synchronized stereo audio, native ComfyUI 0.30+ templates with pruned INT8/NVFP4 Comfy-Org weights. **MiniMax H3 Community License: US/EU/UK/South Korea are excluded territories** without a separate license. Best for: audio-video generation with lip-sync/dialogue. Watch out: territory exclusion is the trap; 2K path is hosted-only. *In our stack: MiniMax H3 local installs in ComfyUI (int8 edit + FL2VA/Ref2VA) drive our film pipeline.*
- [MiniMax H3-Image](https://huggingface.co/MiniMaxAI) — H3-line image model (Nov 2026). H3-Image Community License, EU excluded per Dec sources. Best for: H3-consistent stills. Watch out: same territory trap as H3.
- [HunyuanVideo / CogVideoX / Mochi / Cosmos](https://huggingface.co/tencent) — alternative open video families in ComfyUI. Licenses vary (Dec 2026): Hunyuan community license excludes EU/UK/South Korea and caps MAU; CogVideoX-2b is Apache-2.0 but CogVideoX-5b is a custom license with a visits cap; Mochi is Apache-2.0. Best for: specific looks/control nets. Watch out: support quality and territory terms vary wildly by family — check model card.
- [HyperFlow H3 Flash](https://github.com/Video-Rebirth/hyperflow-h3-flash) — 13.7B, 4–8-step compressed MiniMax-H3 derivative for joint video+audio. Apache-2.0 code, ~273★, pushed Nov 2026 (Dec 2026). Best for: H3-style generation on smaller cards. Watch out: derivative of a territory-licensed base — verify the weights license on the card before commercial/territory use; a clean code license does not clear the base model.

### Music and audio generation

- [ACE-Step 1.5](https://huggingface.co/ACE-Step/acestep-v15-base) — local music generation, consumer-GPU class (<4 GB VRAM claim on card; XL builds need more). MIT. Best for: score/underscore generation in ComfyUI. Watch out: exact-duration/headroom control needs workflow care. *In our stack: ACE-Step 1.5 XL SFT on local ComfyUI.*
- [YuE](https://github.com/multimodal-art-projection/YuE) — full-song generation with vocals/lyrics. Apache-2.0, ~14.1k★, pushed Nov 2026. Best for: Suno-style local songs. Watch out: ~24 GB class; slower than ACE-Step.
- [DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) — full-length song in seconds. Apache-2.0 code, ~2.4k★, pushed Nov 2025 (Dec 2026 check). Best for: fast song drafts. Watch out: Dec 2026 license reads flag a revenue cap via its decoder — check weights license before commercial use.
- [Stable Audio Open](https://github.com/Stability-AI/stable-audio-tools) — Stability text-to-audio/SFX. MIT tools; weights under Stability Community License (commercial free only under ~$1M revenue, registration required, Dec 2026). Best for: sound effects/ambience. Watch out: revenue cap; MusicGen/AudioGen weights are non-commercial by contrast.

## License cheat sheet

- **MIT:** DeepSeek V4 line + R1 distills, GLM-5.3-Flash, Phi-4-mini, Whisper, ACE-Step 1.5, HiDream (transformer), Chatterbox.
- **Apache-2.0:** Qwen4-35B-A3B, Qwen3.8-27B, Qwen3.5 small, Gemma 4 (all sizes — changed from old Gemma terms), EmbeddingGemma 2, gpt-oss, Granite 4.2, Ministral 3, Mistral Small 4, SmolLM3, OLMo 3.1, Muse Glimmer 30B, Inkling 2 Mini, MiniCPM5-15B-A2.5B, CellGemma, Molmo 3 (weights; data caveat), Qwen3-Embedding/Reranker, mxbai, Snowflake Arctic, Qwen3-TTS/ASR, CosyVoice, Devstral, Qwen3-Coder, YuE, FLUX.1 Schnell, FLUX.2 klein 4B, Z-Image, Qwen-Image/Edit-2511, Chroma1-HD, Wan.
- **Custom — read before shipping:** Kimi K3.1 Pro, GLM-5.3 flagship, Mistral Large 4, MiniMax M3/M3.1-Flash (community), MiniMax H3/H3-Image (territory-excluded), Muse Spark Open (gated), Amazon Ergo, Nemotron (NVIDIA/OpenMDW), MedGemma 2 (HAI-DEF gated), Llama 3/4 (community), SD3.5/Stable Audio (Stability, revenue cap), FLUX Dev-class + FLUX.2 dev/klein 9B (non-commercial), FLUX 3 Image Klein (revenue cap), Qwen-Image 2.1 + Qwen3-VL flagships (Qwen Research, non-commercial), Codestral (non-production), LTX-2 (revenue cap), HunyuanVideo (territory-excluded), CogVideoX-5b, Fish Audio (revenue cap/no hosting), Piper engine (GPL-3.0), StarCoder2 weights (OpenRAIL-M).
- **Non-commercial weights despite open code:** Jina Embeddings v5/Reranker (CC BY-NC), F5-TTS (CC BY-NC), XTTS v2 (Coqui), MusicGen/AudioGen.
- **API-only, no weights (Dec 2026):** MiniMax M4, GLM-5.4, Qwen4-Max. See [Cloud Providers](../awesome-ai-cloud-providers/README.md).

## Sources / further reading

- [Best Open-Source LLMs in 2026 — AgentsCamp](https://agentscamp.com/guides/comparisons/best-open-source-llms-2026) — Dec 2026 family/license/hardware-tier map, verified against model cards 2026-12-14.
- [Best Open-Weight Models (December 2026) — LeanOps](https://leanopstech.com/blog/best-open-weight-models-december-2026/) — Qwen4-35B-A3B, DeepSeek V4.1 Flash 1214, per-model HF-card sizes/licenses.
- [Open-weight models to self-host — LLM Ops Guide](https://llmopsguide.com/articles/open-weight-models) — license table, Dec 13, 2026 card checks.
- [Best small language models 2026 — VDF](https://vdf.ai/blog/best-small-language-models/) — SLM shortlist checked against HF cards Oct 2026.
- [Quantization formats compared — D-Central](https://d-central.tech/llm-quantization-formats/) — GGUF vs MLX vs EXL3 vs AWQ/GPTQ vs FP8, archived-tooling warnings.
- [VRAM & KV cache calculator — RigBase](https://www.getrigbase.com/can-it-run/) — fit math per format/hardware, updated Dec 16, 2026.
- [Run and self-host MiniMax H3 — MiniMax docs](https://platform.minimax.io/docs/guides/local-deploy-h3) — official ComfyUI/SGLang paths + license territory terms.
- [rafska/awesome-local-llm](https://github.com/rafska/awesome-local-llm) — external awesome list for local LLM tooling (~3,147★, pushed Dec 16, 2026); [vince-lam/awesome-local-llms](https://github.com/vince-lam/awesome-local-llms) (~827★, pushed Dec 14, 2026) is the runner-up.
- Qwen4 footprint: GGUF header/file-listing analyses (Dec 7–15, 2026) splitting core weights from the Engram table; DeepSeek V4.1 Flash parameter split from safetensors metadata via Dec 14–15, 2026 checkpoint cards; Amazon Ergo repos/sizes from the Amazon-FMR model cards (Dec 2026).
- Specialist licenses (embedding/TTS/image/video/music) cross-checked against Dec 2026 license tables and model cards; conflicts are flagged inline rather than resolved silently.
- [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) — general LLM list.
- Model cards on [Hugging Face](https://huggingface.co) are the authority for size/license/context; this list is a dated map, not a substitute.
