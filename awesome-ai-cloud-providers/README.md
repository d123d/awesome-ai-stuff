# Awesome AI Cloud Providers

> Everywhere an agent can rent a model in the cloud: frontier labs, hyperscaler model platforms, open-model inference hosts, aggregators, and media/voice APIs — paid, with free tiers summarized.
> Snapshot: **16 Dec 2026**. Model names and prices rotate monthly; figures are "as of Dec 2026, verify live" — check live pricing/limits before committing spend.
> Siblings: [Awesome AI Free Cloud Providers](../awesome-ai-free-cloud-providers/README.md) (free detail) · [Awesome AI Routers](../awesome-ai-routers/README.md) (one key in front of many of these).

## How to choose

1. **Best possible model, price secondary?** Anthropic Claude or OpenAI GPT flagship first-party; Google Gemini flagship is the third leg. Runner-up matters: pick by your eval, not this list.
2. **Best value frontier-ish?** Chinese labs — DeepSeek, Moonshot Kimi, Zhipu GLM, MiniMax — flagship-class at a fraction of US flagship price (Dec 2026), often open-weight too. Watch data-residency/ToS fit.
3. **Already on a hyperscaler?** Bedrock (AWS), Microsoft Foundry (Azure), Vertex/Gemini Enterprise (GCP) — same models, your cloud's IAM/billing/compliance, sometimes lagging model versions.
4. **Open-weight model, don't want GPUs?** Together / Fireworks / DeepInfra / Novita / Nebius for breadth+price; Groq / Cerebras / SambaNova when tokens/sec is the point; Baseten/Replicate for custom or media models.
5. **Many models, one key/bill, fallbacks?** An aggregator/router — OpenRouter etc. See [routers](../awesome-ai-routers/README.md). You pay a small % fee for not managing 10 accounts.
6. **Embeddings/rerank/RAG?** Cohere, Voyage-class specialists, or your chat provider's embedding endpoint; don't assume chat winner = retrieval winner.
7. **Image/video/voice?** Fal / Replicate (media), ElevenLabs (voice) — different billing units (per image/second/character), budget separately.
8. **Free first?** Start in the [free list](../awesome-ai-free-cloud-providers/README.md); the table below summarizes what each provider gives for $0.

## Frontier labs (first-party APIs)

- [Anthropic](https://www.anthropic.com) — Claude family (Fable/Opus/Sonnet/Haiku tiers, Dec 2026), strong coding/agents/long context. Access: API key, pay-per-token; also via Bedrock/Vertex/Foundry. Free: no standing free API tier (occasional trial credits — check live). Best for: coding agents, careful reasoning, long documents. Watch out: flagship pricing is top-of-market (flagship ~$8/$40 per 1M in/out, Dec 2026, verify live); tokenizer/context-tier price jumps — read pricing page carefully.
- [OpenAI](https://openai.com) — GPT family plus embeddings, speech, image, realtime APIs; widest API surface. Access: API key, pay-per-token, prepaid credits. Free: no standing free API tier. Best for: broadest tooling/ecosystem, multimodal + voice in one API. Watch out: model deprecations are frequent and dated (older GPT/o-series APIs shut down Dec 2026); long-context price tiers.
- [Google Gemini API](https://aistudio.google.com) — Gemini Flash/Pro/flagship tiers, huge context, multimodal, embeddings, search grounding (paid). Access: API key (AI Studio) or GCP/Vertex. Free: yes — Flash-class free tier, limits in AI Studio only; free-tier data trains Google products (detail: [free list](../awesome-ai-free-cloud-providers/README.md)). Best for: multimodal, long context, price/performance at Flash tier. Watch out: free vs paid data terms differ sharply; EEA/UK/Switzerland must use paid.
- [xAI](https://x.ai) — Grok family, large context, X-data adjacency. Access: API key, pay-per-token. Free: no standing free tier found Dec 2026. Best for: Grok-specific strengths, real-time/social data use cases. Watch out: price doubles past a prompt-size threshold (~200K tokens, Dec 2026, verify live).
- [DeepSeek](https://www.deepseek.com) — DeepSeek V4 family, open-weight + first-party API, very cheap. Access: API key + prepaid balance. Free: none for API. Best for: low-cost strong reasoning/coding, open weights you can also self-host. Watch out: peak hours charge ~2× off-peak (Dec 2026); China-based provider — check data policy fit; legacy model aliases auto-route.
- [Moonshot AI (Kimi)](https://www.moonshot.ai) — Kimi K3-family, 1M-class context, strong coding, open-weight checkpoints. Access: API key (Kimi Open Platform), pay-per-token. Free: none found Dec 2026. Best for: long-context coding/agent work at mid price. Watch out: older K2 series retiring end of Dec 2026; cache-write billing is separate — model your cache economics.
- [Z.ai (Zhipu GLM)](https://z.ai) — GLM-5.x flagship + Flash tiers, open-weight releases, coding plans (annual $12.60/$56/$117.60/mo, monthly $18/$80/$168, Dec 2026). Access: API key; international (z.ai) and China (bigmodel.cn) platforms. Free: older GLM-4.x Flash models $0 (see [free list](../awesome-ai-free-cloud-providers/README.md)). Best for: coding value, free flash pool + paid flagship on one account. Watch out: two platforms/endpoints — use the right one for your region; flagship is API-only while older weights are open.
- [MiniMax](https://www.minimax.io) — MiniMax M-series text (M4 flagship Dec 2026) plus Speech and H3 video models. Access: API key, pay-per-token / M Plan $22/$55/$132/$200/mo, annual = pay 10 months (Dec 2026). Free: check live pricing/limits (promos rotate). Best for: cheap strong text + speech/video from one lab. Watch out: context-length price tiering; media models bill per second/character, not tokens.
- [Mistral AI](https://mistral.ai) — Mistral Large/Small, Codestral, Ministral; EU lab, open-weight releases. Access: La Plateforme API key + billing. Free: no reliable free API tier Dec 2026 (Free mode ≠ API usage — see tombstone in [free list](../awesome-ai-free-cloud-providers/README.md)). Best for: EU-hosted models, open weights, code models. Watch out: verify any "free tokens" claim in your own admin panel.
- [Cohere](https://cohere.com) — Command chat + Embed + Rerank retrieval stack, enterprise/private deployment focus. Access: API key; trial key free. Free: trial 1,000 calls/mo, non-commercial. Best for: RAG (embed+rerank+chat), enterprise/VPC deployments. Watch out: chat models rarely top general leaderboards; trial ≠ production license.
- [AI21 Labs](https://www.ai21.com) — Jamba family (hybrid SSM-Transformer, 256K context). Access: API key, pay-per-token. Free: ~$10/7-day trial (Dec 2026, verify live). Best for: Jamba-specific long-context economics. Watch out: small catalog/ecosystem vs frontier labs.
- [Meta (Llama API / open weights)](https://www.llama.com) — Llama family is primarily open-weight: rent it from hosts below or run locally; first-party hosted API availability varies. Access: via inference hosts/aggregators. Free: weights free to download. Best for: open-weight baseline everywhere. Watch out: "Llama" quality/price depends entirely on which host/quant serves it.

- [Alibaba Qwen (Model Studio)](https://www.alibabacloud.com) — Qwen family incl. Qwen4-Max (hosted-only, Nov 2026) and open Qwen weights rented everywhere. Access: Alibaba Cloud Model Studio API key, pay-per-token. Free: no standing free API tier Dec 2026 (earlier Qwen free tier ended Apr 2026); Token Plan Personal $6/$10/$18/$43, new-user promo $3/$5 reported (Dec 2026). Best for: Qwen flagship access, cheap Flash tiers. Watch out: hosted-only flagships vs open smaller models — check which you are actually calling; region/account verification varies.
- [Thinking Machines (Inkling)](https://thinkingmachines.ai) — Inkling 2 family (Mini open weights Dec 2026, larger tiers hosted). Access: API/hosts — check live pricing/limits. Free: check live. Best for: evaluating a new lab's models. Watch out: young platform, catalog/pricing in flux.

## Hyperscaler model platforms

- [Amazon Bedrock](https://aws.amazon.com/bedrock/) — Claude, Amazon Nova, Llama, Mistral, DeepSeek, gpt-oss and more behind AWS IAM/billing. Access: AWS account. Free: new-account AWS credits only. Best for: AWS shops needing compliance, VPC, unified billing. Watch out: model versions/regions lag first-party; per-token prices differ from lab list.
- [Microsoft Foundry (Azure AI Foundry / Azure OpenAI)](https://azure.microsoft.com) — OpenAI models first-class, plus Llama/Mistral/DeepSeek/partner models; GitHub's successor path after GitHub Models retired Jul 2026. Access: Azure account/subscription. Free: $200/30-day new-account credit (not for Marketplace partner models, Dec 2026, verify live). Best for: Azure/Microsoft shops, enterprise OpenAI access. Watch out: renamed Jan 2026 — docs use both names; quota/region approvals can gate flagship models.
- [Google Vertex AI / Gemini Enterprise Agent Platform](https://cloud.google.com/vertex-ai) — Gemini plus Claude/Llama/open models in Model Garden, GCP governance. Access: GCP project + billing. Free: new-account GCP credits; AI Studio free tier is separate. Best for: GCP shops, Gemini with enterprise controls. Watch out: platform renamed in 2026, both names in docs; some services bill while idle.
- [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) — Open models at the edge inside Workers; also AI Gateway in front of other providers. Access: Cloudflare account/token. Free: 10,000 Neurons/day (see [free list](../awesome-ai-free-cloud-providers/README.md)). Best for: apps already on Cloudflare. Watch out: Neuron billing is opaque; biggest models need paid plan/credits.

## Open-model inference hosts (rent open weights per token)

- [Together AI](https://www.together.ai) — 200+-model catalog (DeepSeek/Qwen/Kimi/GLM/Llama/gpt-oss), fine-tuning, dedicated endpoints/GPU clusters. Access: API key + prepaid (minimum first purchase; no free tier Dec 2026). Best for: breadth + fine-tuning in one place. Watch out: not always cheapest per model — compare same-model price across hosts (spreads of 2–7× seen Dec 2026).
- [Fireworks AI](https://fireworks.ai) — Fast open-model serving, fine-tuning (LoRA/full), compliance posture. Access: API key. Free: $1 starter credit (Dec 2026, verify live). Best for: production open-model serving with tuning. Watch out: catalog/prices move; check live pricing/limits.
- [Groq](https://console.groq.com) — LPU inference, very low latency, open models + Whisper. Access: API key; free plan + paid Developer tier. Free: ~30 RPM / 1,000 RPD / 200K tokens/day main models (Dec 2026, verify live). Best for: latency-critical agents and voice. Watch out: narrow catalog; daily caps bind quickly in production.
- [Cerebras](https://www.cerebras.ai) — Wafer-scale inference, extreme tokens/sec on gpt-oss/Qwen-class models. Access: API key + payment method. Free: one-time $5/30-day trial credit, no standing tier (Dec 2026). Best for: speed-critical generation, large-output workloads. Watch out: small catalog; trial is card-gated.
- [SambaNova Cloud](https://cloud.sambanova.ai) — DeepSeek/gpt-oss/Gemma/Llama/MiniMax on RDU chips. Access: API key. Free: small rate-limited tier reported, status conflicting late 2026 — verify live. Best for: another fast open-model pool. Watch out: confirm free tier in-console before planning on it.
- [DeepInfra](https://deepinfra.com) — ~100+ models text/image/embedding/audio, often cheapest per token, Flex (queue-tolerant) tier. Access: API key, pay-per-token, no minimums reported. Free: check live pricing/limits. Best for: batch/offline enrichment where price beats latency. Watch out: cheap tier = slower tier; support/SLA thinner than premium hosts.
- [Novita AI](https://novita.ai) — 200+ open models serverless + GPU cloud; also a Hugging Face Inference Provider. Access: API key, pay-per-token. Free: no stated free credit Dec 2026 ("free to start" marketing ≠ credit). Best for: broad cheap catalog, image/video models too. Watch out: same-model prices vary vs other hosts; cache-write charges on some models.
- [Nebius Token Factory](https://nebius.com) — Open models (ex-AI Studio), EU-region deployment, dedicated endpoints. Access: API key + card onboarding. Free: small trial credit reported ($1/30 days) — verify live. Best for: EU residency + SLA on open models. Watch out: smaller catalog than Together/Novita.
- [Baseten](https://www.baseten.co) — Model APIs + dedicated autoscaling deployments of open/custom models. Access: workspace + API key. Free: new-workspace starting credits, amount unpublished. Best for: deploying a specific/custom model with production infra. Watch out: dedicated = GPU-time billing; idle costs.
- [Replicate](https://replicate.com) — Community + official models, mostly image/video/audio, some LLMs; run your own models too. Access: API token, billing required after free tries. Free: limited free runs of featured models. Best for: media models and long-tail community models. Watch out: per-second hardware billing makes LLM use uncompetitive vs per-token hosts.
- [Hugging Face Inference Providers](https://huggingface.co) — One token routing to partner hosts (Together/Fireworks/Cerebras/Groq/etc.) for Hub models. Access: HF token + purchased credits/PRO. Free: none for free accounts since Oct 2026; PRO ~$2/mo credit. Best for: trying a Hub model without new accounts. Watch out: chat routes via OpenRouter since Nov 2026; you're paying a router over hosts you could call directly.
- [NVIDIA NIM / build.nvidia.com](https://build.nvidia.com) — Free prototyping endpoints for 100+ open models; production = NIM containers on your GPUs/cloud under AI Enterprise. Access: developer account + key. Free: ~40 RPM prototyping (Dec 2026, verify live). Best for: evaluate-then-self-host path. Watch out: free endpoints are not a production license.
- [SiliconFlow](https://siliconflow.cn) — China-based 100+-model catalog, some free models. Access: API key + real-name verification. Free: selected models (see [free list](../awesome-ai-free-cloud-providers/README.md)). Best for: Qwen/DeepSeek-class access if eligible. Watch out: verification gate for international users.
- [OVHcloud AI Endpoints](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/) — EU-hosted open models, anonymous free lane + keyed pay-as-you-go. Access: none (anonymous) or Public Cloud project. Free: 2 RPM/IP/model anonymous (Dec 2026). Best for: EU residency. Watch out: anonymous lane is evaluation-grade only.

## Aggregators (one key, many providers — detail in routers list)

- [OpenRouter](https://openrouter.ai) — Hundreds of models / 80+ providers, one key/balance, `:free` pool, BYOK. Access: API key + credits (5.5% fee on credit purchases, Dec 2026, verify live). Free: `:free` models 50 RPD, 1,000 RPD after buying 10 credits. Best for: fastest path to many models + fallbacks. Watch out: fee on every credit purchase; free pool small/rotating. See [routers](../awesome-ai-routers/README.md).
- [Requesty](https://www.requesty.ai) — Hosted router, 600+ models, EU (Frankfurt) endpoint option. Access: API key, +5% markup on model access (Dec 2026, verify live). Free: small free-model allowance reported. Best for: OpenRouter alternative with EU residency. Watch out: smaller ecosystem; verify BYOK fee terms live.
- [Vercel AI Gateway](https://vercel.com/ai-gateway) — Models through Vercel/AI SDK, zero token markup reported. Access: Vercel account, 0% token markup (Dec 2026). Free: $5/mo credit reported — **conflict:** some sources say monthly, others say only until first payment; verify live. Best for: teams already deploying on Vercel. Watch out: free tier covers subset of models.
- [Kilo Gateway](https://kilo.ai) — Free-model pool keyless + paid gateway, coding-agent oriented. Access: none for free pool; paid Gateway 500+ models at provider rates, Pass $19/$49/$199 (Dec 2026). Free: 200 req/hour/IP (Dec 2026). Best for: keyless coding trials. Watch out: 5% processing fee conflict (FAQ vs billing docs) — check checkout; upstream free providers may log prompts.
- [Pollinations](https://pollinations.ai) — Community text/image platform, keyless classic API + keyed catalog. Access: none/key. Free: tiny per-IP classic tier. Best for: demos. Watch out: legacy endpoints, no SLA, prompts in URLs.
- [LLM7.io](https://llm7.io) — Small rotating-model gateway. Access: free token. Free: small token allowance; keyless undocumented. Best for: fallback pool. Watch out: single-operator, no SLA.

## Media & voice (brief — different billing units)

- [Fal](https://fal.ai) — Image/video/audio generation APIs (FLUX, Kling-class, speech) with fast cold starts. Access: API key + credits. Free: check live pricing/limits. Best for: production media generation. Watch out: per-image/second pricing; model endpoints churn.
- [ElevenLabs](https://elevenlabs.io) — Text-to-speech, voice cloning, dubbing; leading voice quality. Access: subscription + API key. Free: small monthly character allowance (check live). Best for: narration/voice agents. Watch out: character-based billing adds up; voice-cloning consent/ToS.
- [MiniMax Speech / H3](https://www.minimax.io) — Speech + video models from the MiniMax lab (see lab entry). Access: API key. Free: check live. Best for: speech/video alongside MiniMax text. Watch out: per-second/character billing.

## Subscription & token plans (coding-agent era)

Flat monthly plans that bundle model allowance — usually locked to one harness, one lab's models, or one aggregator's credit pool. Cheaper than PAYG if you burn the allowance; worthless if you don't, and allowances reset. All prices (Dec 2026), verify live; annual = per-month price on annual billing unless stated. Harness detail: [engines/inference/harness](../awesome-ai-engines-inference-harness/README.md).

### (a) $5-and-under tier

- [Muse Code (Meta)](https://dev.meta.ai/products/muse-code) — Everyday $5/mo (Dec 2026): Ember/Spark/Wonder, 10–50 prompts/5h; High $15 (5×), Power $50 (20×, adds Wonder Full), Max $200 (80×). Access: subscription, locked to Muse Code CLI. Best for: cheapest frontier-ish coding agent. Watch out: Contributor mode (training on your content for more usage) is default — turn it off for private code; regional model exclusions.
- Google AI Plus — $4.99/mo (Dec 2026), consumer Gemini plan, not an API plan. Best for: cheap Gemini app access. Watch out: no API key/allowance for agents; see Gemini API entry above for API access.
- Command Code — Go $1, GOAT $10, Pro $20, Max 10x $100, Max 20x $200/mo; MOAT $10/mo or $60/yr ($5/mo annual, 40–70% off tokens, no allowance) (Dec 2026). Best for: $1–5 entry coding allowance. Watch out: processing fees on allowance plans — checkout total > sticker.
- dl.new — Lite $3/mo, then $7/$20/$60 tiers (Dec 2026). Best for: near-free trial of a coding plan. Watch out: young/small provider; verify allowance math live.
- Xiaomi MiMo — annual $5.28/$14.08/$44/$88/mo; monthly $6/$16/$50/$100; 12% off first purchase (Dec 2026). Best for: cheap MiMo-model coding allowance. Watch out: annual billing to hit the $5.28 figure.
- [Mistral Vibe](https://mistral.ai) — education $5.99/mo, Pro $14.99/mo (Dec 2026). Best for: Mistral coding assistant, EU lab. Watch out: education price needs eligibility; distinct from La Plateforme API (no free API tier, see above).
- Also at/under ~$5 via promo or annual billing: Alibaba Token Plan new-user promo Lite $3 / Essential $5 (see lab plans below), Poe Basic $4.99 (see chat aggregators), Phoenix Grove Taster $3.99 with coding API key (see aggregators), Trae Lite $3 reported but **unverified/regional** (see IDE subscriptions). Kilo has **no $5 plan** — $5 there is the minimum credit balance for a cloud container (Dec 2026).

### (b) Lab / token plans (first-party model allowance)

- [OpenCode Go](https://opencode.ai) — Go $10/mo ($9/mo annual, $108/yr), Go Plus $40/mo ($36/mo annual), Go Teams $20/member/mo (Dec 2026); curated open coding models. Console PAYG credits carry +4.6% + $0.31 fee. Best for: open-model coding in OpenCode. Watch out: old $5 first-month promo is dropped; **allowance structure conflicts across sources (Dec 2026)** — some describe one shared pool, others per-model dollar limits (estimates from ~$15 Kimi to ~$100–205 DeepSeek/GLM) — check your account's usage page, don't trust either summary.
- [Ollama Cloud](https://ollama.com) — Pro $20/mo ($16.67/mo annual, $200/yr), Max $100, Team $500 (Dec 2026); hosted open models behind Ollama tooling. Best for: local-Ollama users wanting bigger hosted models same UX. Watch out: allowance/rate limits, not unlimited tokens.
- [Z.ai GLM plans](https://z.ai) — annual $12.60/$56/$117.60/mo; monthly $18/$80/$168 (Dec 2026). Best for: GLM flagship coding allowance + free Flash pool on one account. Watch out: annual billing for headline price; region/platform split (z.ai vs bigmodel.cn).
- [Kimi (Moonshot) plans](https://www.moonshot.ai) — annual $15/$31/$79/$159/mo; monthly $19/$39/$99/$199 (Dec 2026). Best for: long-context Kimi coding/agent allowance. Watch out: plan allowance ≠ API balance; check which surfaces each tier covers.
- [MiniMax M Plan](https://www.minimax.io) — monthly $22/$55/$132/$200; annual = pay 10 months ($220/$550/$1,320/$2,000) (Dec 2026). Best for: MiniMax text/speech/video allowance. Watch out: media billing units differ from text tokens.
- Alibaba (Qwen) plans — legacy Coding Plan Pro $50; Token Plan Personal $6/$10/$18/$43 (Lite/Essential/Standard/Pro), new-user promo Lite $3 / Essential $5 reported (Dec 2026). Best for: Qwen coding allowance, cheap entry promo. Watch out: promo is new-user only; legacy vs Token Plan surfaces differ — confirm what your account can buy.
- StepFun Step Plan — Flash Mini $6.99, Plus $9.99, Pro $29, Max $59/mo (Dec 2026). Best for: Step-model allowance. Watch out: smaller ecosystem; verify model roster live.
- Tencent Token Plan — $7/$17/$51/$103/mo (Dec 2026); Tencent Cloud Coding ¥40/¥200. Best for: Hunyuan/Tencent-model coding allowance. Watch out: CN vs international account/payment gates.
- BytePlus ModelArk — Coding Lite $10 / Pro $50; Agent Plan $10/$50/$150/$500 (Dec 2026). BytePlus Lite also sold via Kilo credits, $20/30 days. Best for: ByteDance-model coding/agent allowance. Watch out: two plan families (Coding vs Agent) — don't buy the wrong surface.
- Baidu Qianfan Token Plan — ¥9.9 mini, Lite ¥40, Pro ¥200; Comate from ¥59 (Dec 2026). Volcano Ark Coding ¥40/¥200. iFlytek Astron Coding from ¥199. Best for: CN-lab allowances if eligible. Watch out: CNY pricing, real-name/payment gates for many outside mainland China.
- Sakana Code — $20 Standard / PAYG (Dec 2026). Best for: Sakana-model coding. Watch out: niche roster; verify allowance live.
- OpenDesign — Go $10 (annual $7/mo), Plus $20, Pro $100, Max $200, Ultra $500 (Dec 2026). Best for: design-oriented agent allowance. Watch out: top tiers are steep; confirm model access per tier.
- [Claude (Anthropic)](https://www.anthropic.com) — Pro $17/mo annual (Dec 2026); higher Max tiers exist. Best for: Claude Code + chat on one subscription. Watch out: subscription allowance ≠ API credits; rate windows bind heavy agent use.
- [ChatGPT (OpenAI)](https://openai.com) — Go $8/mo entry tier (Dec 2026); Plus/Pro above it. Best for: cheap ChatGPT/Codex-adjacent access. Watch out: which agent surfaces Go includes changes — verify live.
- [Grok / X (xAI)](https://x.ai) — annual tiers $80/$300/$1,000/$2,000/yr (Dec 2026). Best for: Grok + X bundle. Watch out: bundle pricing mixes social and model value; API is separate (see lab entry).
- Agnes AI — tiers login-gated (Dec 2026). Watch out: no public price table found; verify in-account before listing a figure anywhere.

### (c) Aggregators / flat-rate (many models, one plan)

- [Amp](https://ampcode.com) — Megawatt $20, 50=$50, 100=$100, Gigawatt $200 (Dec 2026), credit-style coding-agent plans. Best for: frontier-model coding agent without per-token anxiety. Watch out: credits burn at model list rates; heavy use empties tiers fast.
- Baudwell — $25/stream/mo or $250/yr; Pro $99 (Dec 2026). Best for: flat-rate parallel agent streams. Watch out: "stream" concurrency is the real limit — read the definition.
- [Kilo Pass / Kilo Gateway](https://kilo.ai) — Kilo Code free for individuals, Teams $15/user/mo; Gateway PAYG 500+ models at provider rates; Pass $19/$49/$199/mo credits with bonus (month 1: 10%, month 2: 50% welcome, up to 40% monthly by month 8, 50% annual) (Dec 2026). Cloud compute $0.33/hr review, $0.60–1.20/hr agents. Best for: provider-rate models + bonus credits in an open harness. Watch out: **5% processing fee conflict** — pricing FAQ says it applies to credit/Pass purchases, billing docs have said not currently charging; unverified, check your checkout total. No $5 plan (that's a minimum container balance).
- [Cerebras Code](https://www.cerebras.ai) — Pro $50 / Max $200 (Dec 2026), GLM-4.7 at 24M/120M tokens/day. Best for: absurd token volume at wafer-scale speed. Watch out: sold out Dec 1 + Dec 9, 2026 — waitlist reality; single-model focus.
- Morph Ultra — $200/mo (Dec 2026): unlimited Kimi K3.1 + DeepSeek V4.1 Flash, per-minute limits, $70/day list-value cap, 1,000 subs. Best for: flat-rate heavy open-model coding. Watch out: sold out Dec 1, 2026; "unlimited" has per-minute + daily-value caps.
- NanoGPT — $12/mo (60M input tokens/week, open models) + PAYG with no markup (Dec 2026). Best for: cheap open-model chat/API allowance. Watch out: input-token framing — check output limits.
- Standard Compute — $19/$39/$89/$249/mo (Dec 2026). Best for: flat-rate inference tiers. Watch out: verify model roster/allowance per tier live.
- [Venice](https://venice.ai) — Pro $18, Pro Plus $68, Max $200/mo (Dec 2026), privacy-positioned multi-model chat/API. Best for: private-leaning aggregator. Watch out: privacy claims are vendor claims; check retention terms.
- Chutes — subscription plans **withdrawn Oct 2026, PAYG only** (Dec 2026). Watch out: stale guides still list Chutes plans.
- [DevPass by LLM Gateway](https://devpass.llmgateway.io) — multi-provider coding subscription, 140+ models incl. Claude/GPT/Gemini + open coders, one key, built into OpenCode `/connect` (Dec 2026): Lite $29/mo = $58 usage, Pro $79 = $158, Max $179 = $358 (2× provider rates). Best for: frontier + open models on one flat plan inside OpenCode. Watch out: daily pacing + weekly premium-model fair-use limits — the 2× is not burst-spendable. PAYG alternative: LLM Gateway +5% fee, BYOK free (see routers list).
- [Phoenix Grove Systems](https://pgsgrove.com/) — multi-core chat builds + Open Grove models + coding-plan API key on one subscription (Dec 2026, vendor pricing page): Taster $3.99, Basic $12.95, Pro $24.95, Elite $50, Ultra $99, Canopy $195/mo. Coding plan: Flash-model allotments from up to 470M tokens/mo (Taster) to 30B (Canopy), advanced-model allotment much smaller (85M+ Basic → 1.3B+ Canopy), parallel agents 3–8 by tier. Best for: huge Flash-model coding volume + privacy-positioned chat. Watch out: headline token counts are Flash-tier; advanced-model allowance is the binding constraint — read the [coding plan page](https://api.pgsgrove.com/plan/) before buying for frontier work.

### (d) IDE / agent subscriptions (harness + allowance bundled)

- [Kiro](https://kiro.dev) — $20/$40/$100/$200/mo (Dec 2026), spec-driven IDE agent. Best for: AWS-adjacent spec workflow. Watch out: credit-based allowance; verify burn rate.
- [JetBrains AI](https://www.jetbrains.com) — AI Pro $100/yr, Ultimate $300/yr (Dec 2026). Best for: JetBrains IDE users. Watch out: annual framing; allowance inside JetBrains surfaces.
- [Zed Pro](https://zed.dev) — $10/mo, only $5 of tokens included, then API +10% (Dec 2026). Best for: Zed editor users. Watch out: included tokens are half the sticker — effectively a markup plan past $5.
- [Augment Code](https://www.augmentcode.com) — Standard $20 flat up to 50 seats, Business $100 (Dec 2026). Best for: team codebase-context agent. Watch out: flat-seat framing — confirm per-seat vs total at your size.
- [Warp](https://www.warp.dev) — Build $20/mo ($18 annual), Max $200 (Dec 2026). Best for: terminal-native agent. Watch out: allowance windows on heavy agent use.
- [Factory (Droid)](https://factory.ai) — $20/$100/$200/mo (Dec 2026). Best for: autonomous SWE droids. Watch out: top tiers price like a junior dev; measure merge rate.
- [Amazon Q Developer](https://aws.amazon.com) — Pro $19/user/mo (Dec 2026). Best for: AWS shops. Watch out: strongest inside AWS surfaces.
- [Trae](https://www.trae.ai) — international $20/$60/$200/mo; CN Lite ¥49; Lite $3 reported **unverified/regional** (Dec 2026). Best for: ByteDance IDE agent. Watch out: regional pricing conflict — trust your region's checkout, not comparison sites.
- Qoder — $10/$20/$60/$200/mo (Dec 2026). Best for: agentic IDE. Watch out: verify model roster per tier.
- CodeBuddy / WorkBuddy — $10/mo ($96/yr), Pro+ $25, Ultra $100 (Dec 2026). Best for: Tencent coding/work agents. Watch out: regional account gates possible.
- [Replit](https://replit.com) — Core $20, Pro $100/mo (Dec 2026). [Bolt](https://bolt.new) $25, [Lovable](https://lovable.dev) $25, v0 $30/mo (Dec 2026). Best for: prompt-to-app builders. Watch out: credits burn per generation; exported code quality varies — budget for cleanup.

### (e) Chat aggregators (consumer multi-model chat, usually no agent API)

- [Perplexity](https://www.perplexity.ai) — Pro $20, Max $200/mo (Dec 2026). Best for: cited-answer research. Watch out: chat product; API is separate.
- [Poe](https://poe.com) — Basic $4.99/mo and up (Dec 2026). Best for: many chatbots, one sub. Watch out: point-based limits per bot.
- Monica — ~$8.30/mo annual (Dec 2026). [ChatLLM / Abacus](https://abacus.ai) $10/mo. T3 Chat $8/mo. Best for: cheap multi-model chat. Watch out: model access/points differ per tier; rarely an agent API.
- [Proton Lumo](https://proton.me) — Basic $12.99 ($9.99 annual), Plus $24.99, Ultra $49.99/mo (Dec 2026). Best for: privacy-positioned chat/coding (Lumo Code). Watch out: smaller model roster; privacy is the product.
- DuckDuckGo Plus $9.99/mo; [Brave Leo Premium](https://brave.com) $14.99/mo (Dec 2026). Best for: browser-bundled private chat. Watch out: browser surface, not an agent endpoint.

### (f) PAYG inference (no plan — cross-reference, detail above)

Per-token, no allowance reset: [DeepSeek](https://www.deepseek.com), [DeepInfra](https://deepinfra.com), [Scaleway](https://www.scaleway.com), [Groq](https://console.groq.com), [SambaNova](https://cloud.sambanova.ai), [NVIDIA NIM](https://build.nvidia.com), [Replicate](https://replicate.com), [RunPod](https://www.runpod.io), [Together](https://www.together.ai), [Fireworks](https://fireworks.ai), [Baseten](https://www.baseten.co), [Featherless](https://featherless.ai), ArliAI — entries in Frontier labs / Open-model inference hosts above (Scaleway, RunPod, Featherless, ArliAI: check live pricing/limits, no plan needed). Rule: PAYG wins for spiky/batch work and exact model choice; a plan wins only if you reliably burn >~70% of its allowance monthly (Dec 2026 heuristic, verify against your usage).

## Free tiers at a glance (summary — detail in the free list)

| Provider | $0 offer (Dec 2026, verify live) |
|---|---|
| Google Gemini | Flash-class free tier; limits in AI Studio; trains on free data |
| Groq | ~30 RPM, 1,000 RPD, 200K tok/day main models |
| Cloudflare Workers AI | 10,000 Neurons/day |
| OpenRouter `:free` | 20 RPM; 50 RPD, 1,000 RPD after buying 10 credits |
| NVIDIA NIM | ~40 RPM prototyping, 100+ models, not production |
| Z.ai GLM Flash | GLM-4.x Flash models $0 |
| Cohere | Trial key 1,000 calls/mo, non-commercial |
| SambaNova | Small tier reported; status conflicting — verify |
| OVHcloud AI Endpoints | Anonymous 2 RPM/IP/model, EU |
| Kilo Gateway | Keyless free pool 200 req/hour/IP |
| LLM7.io | Small free-token allowance; keyless undocumented |
| Pollinations | Keyless classic ~100 replies/day/IP, legacy |
| SiliconFlow / ModelScope | Free models; real-name verification gate |
| Cerebras | $5 trial credit, 30 days, card required |
| Fireworks / Baseten / AI21 | $1 / unpublished / ~$10-7-day starter credits |
| Bedrock / Foundry / Vertex | New-account cloud credits only |
| GitHub Models | **Retired 30 Jul 2026** |
| Hugging Face Inference | **No free credit** for free accounts (PRO ~$2/mo) |
| Mistral API / Together / DeepSeek API | **No standing free API tier** Dec 2026 |

Full limits, data terms, and tombstones: [Awesome AI Free Cloud Providers](../awesome-ai-free-cloud-providers/README.md).

## Risks / rules for agents

- **Same model ≠ same price/quality across hosts.** Quantization, context caps, cache pricing, peak multipliers, and speed tiers differ; compare the exact model+host, and re-check monthly.
- **Data terms are per-provider and per-tier.** Free/trial tiers may train on data or bar commercial use; paid first-party usually doesn't. Read retention/training terms before sending private data; prefer ZDR options where offered.
- **Key custody.** Secret store/env only; never in prompts, repos, logs, or chat. Scope keys per app, set spend caps/alerts, rotate on exposure.
- **ToS.** No multi-accounting to multiply free quotas, no reselling free-tier access, no sharing subscription seats as an API. Aggregators are fine; manufactured quota is not.
- **Deprecation clock.** Model IDs retire on announced dates (several Dec 2026). Pin versions where possible, keep a tested fallback, and treat aliases as moving targets.
- **Verify live.** Every price/limit here is a Dec 2026 snapshot. The provider pricing page the day you build wins over this list. Intro prices expire (e.g. a Gemini Flash intro rate doubling 1 Jan 2027 was already announced in Dec 2026) — date-stamp any figure you pass on.
- **API-only flagships.** MiniMax M4, GLM-5.4, Qwen4-Max had no open weights as of early Dec 2026 — do not assume a local fallback exists for the exact model you rent.

## Sources / further reading

- [mnfst/awesome-free-llm-apis](https://github.com/mnfst/awesome-free-llm-apis) — free-tier detail with provider-doc citations.
- [open-free-llm-api/awesome-freellm-apis](https://github.com/open-free-llm-api/awesome-freellm-apis) — provider directory, base URLs.
- [cuihuan/awesome-ai-gateway](https://github.com/cuihuan/awesome-ai-gateway) — gateway/aggregator landscape, cost-first comparisons.
- [velo4705/awesome-free-byok-models](https://github.com/velo4705/awesome-free-byok-models) — no-card providers incl. small relays (vet before use).

## Related

- [Awesome AI Free Cloud Providers](../awesome-ai-free-cloud-providers/README.md) — free tiers in detail.
- [Awesome AI Routers](../awesome-ai-routers/README.md) — gateways in front of these providers.
