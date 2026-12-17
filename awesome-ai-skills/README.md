# Awesome AI Skills

Agent skills: portable instruction packages that teach an AI agent one job, plus MCP — the tool counterpart — and where to find, install, and safely vet both. Dec 2026 snapshot; star counts are Dec 2026, verify live.

Siblings: [root](../README.md) · [free cloud providers](../awesome-ai-free-cloud-providers/README.md) · [cloud providers](../awesome-ai-cloud-providers/README.md) · [local models](../awesome-ai-local-models/README.md) · [engines/inference/harness](../awesome-ai-engines-inference-harness/README.md) · [routers](../awesome-ai-routers/README.md) · [benchmarks](../awesome-ai-benchmarks/README.md) · [tools](../awesome-ai-tools/README.md)

## What a skill is

- A folder with a `SKILL.md`: YAML frontmatter (`name`, one-line `description` = when to trigger) + Markdown instructions, optionally scripts/references/assets. Anthropic introduced Agent Skills Oct 2025, published as an open standard Dec 2025, donated to the Linux Foundation's Agentic AI Foundation Oct 22, 2026 (~1M skills published, 70+ platforms by then); read natively by Claude Code, Codex, Gemini CLI, Copilot, Cursor, OpenCode, Windsurf and dozens more. Spec repo: [agentskills/agentskills](https://github.com/agentskills/agentskills), 28k★ (Dec 2026).
- Progressive disclosure is the trick: only name+description (~100 tokens) sit in context; the body loads when the task matches. Skills are cheap until used — MCP tool schemas are not (see below).
- Skill = know-how (instructions, workflow, taste, guardrails). MCP server = capability (live tools/data). Complements, not rivals: best setups pair a skill that teaches the workflow with MCP tools that execute it.
- Ancestors: prompt libraries ([f/prompts.chat](https://github.com/f/prompts.chat), 180k★ Dec 2026) and rules files (AGENTS.md/CLAUDE.md/DESIGN.md). Skills won because they trigger on demand instead of taxing every prompt.
- The standard defines the file format only — no registry, versioning, or install mechanism. That vacuum is why marketplaces below exist, and why supply-chain security (bottom) matters.

## How to choose / use

1. Search before building: check skills.sh + one curated list for your job; a maintained skill beats a fresh prompt.
2. Read the whole `SKILL.md` (and every script it calls) before installing. Non-negotiable — a skill is instructions your agent will obey plus code it may run.
3. Prefer vendor/first-party or high-install, recently-updated skills; check repo activity, license, and audit badges.
4. Install one at a time, test on a real task, keep only skills that change outcomes. Skill bloat = trigger collisions + context tax.
5. Write your own when the job is yours alone (house style, pipeline, domain rules): copy a template, keep description trigger-sharp, body procedural, examples real.
6. Version-pin what you depend on; re-read diffs on update like code dependencies.

## Where to find & install

- [skills.sh](https://skills.sh/) — Vercel's directory/leaderboard + `npx skills add <owner/repo>` CLI; largest install-ranked registry (1.7M+ skills installed at least once, Dec 2026 leaderboard; 600k was Jun 2026), open/auto-indexed from CLI telemetry — not curated; audits by Gen/Socket/Snyk (+Runlayer/ZeroLeaks), flagged hidden, CLI consent defaults to No. Best for: default discovery + install. Watch out: install counts are gameable — top-20 (Dec 16, 2026) now holds vendor funnels (65★ repos with 2.1M installs) and clone fleets; installs ≠ adoption; audit ≠ guarantee — still read it.
- [agentskills.io](https://agentskills.io/) — Home of the open Agent Skills standard/spec + client showcase. Best for: format rules, writing portable skills. Watch out: spec only, no catalog quality control.
- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic's official reference skills (documents: docx/pdf/pptx/xlsx, template, spec), 208k★ (Dec 2026). Best for: canonical examples + document skills. Watch out: small set by design.
- [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills) — 1,000+ agent skills from official dev teams + community, 38k★ (Dec 2026; renamed from awesome-agent-skills). Best for: curated shortlist across Claude Code/Codex/Gemini/Cursor. Watch out: curation only, no security audit.
- [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) — 5,400+ skills filtered from the OpenClaw registry, 54k★ (Dec 2026). Best for: OpenClaw/self-hosted personal agents. Watch out: registry-scale = vet each one.
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) — Curated Claude skills/resources/tools, 81k★ (Dec 2026). Best for: Claude-first browsing. Watch out: Claude-shaped; not pushed since Sep 18, 2026 — check freshness per entry.
- [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — Skills, hooks, slash-commands, plugins for Claude Code, 60k★ (Dec 2026). Best for: whole-harness customization. Watch out: fast-moving, entries age.
- [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) — 3,800+ reusable skills for Claude Code/Codex/Cursor/Gemini, 51k★ (Dec 2026). Best for: bulk candidate pool. Watch out: quantity over curation.
- [SkillsMP](https://skillsmp.com/) — Search engine over ~4.5M collected `SKILL.md` files crawled from GitHub (Dec 2026, forks/copies included — files, not unique skills). Best for: finding obscure skills. Watch out: no security checks, installs nothing — maximum vetting burden on you.
- [ClawHub](https://clawhub.ai/) — OpenClaw's public skill/plugin registry, ~89k skills listed (89,030 via API, Dec 9, 2026, excl. plugins; other reports run higher — counts disagree); ClawHavoc (Jan–Feb 2026) planted 341–1,184 malicious skills (11.9% of registry at first audit); now VirusTotal + ClawScan (static/VirusTotal/SkillSpector) gate every release. Best for: OpenClaw installs. Watch out: history proves scanning is reactive.
- [d123d/dnd-skills](https://github.com/d123d/dnd-skills) — Ours, public: D&D 5e SRD, module DMing, player/companion, TTRPG roleplay, fantasy writing (`npx skills add d123d/dnd-skills`). Best for: tabletop/fantasy agents. Watch out: SRD-safe content only; campaign lore lives elsewhere (private, access-required).
- [Tencent SkillHub](https://skillhub.cn) — Chinese-interface skill marketplace: ClawHub sync + verified enterprise/community submissions, three parallel pre-publish security checks (compliance, Keen Lab, CloudDing Lab); API total 259,397, homepage claims 98,000 security-audited (Dec 9, 2026, metrics differ). Best for: OpenClaw users wanting pre-screened skills / CN ecosystem. Watch out: installer is OpenClaw-first (`skillhub install <slug>`), publishing needs phone/WeChat + real-name verification. Source: linkly.ai comparison, data Dec 9, 2026.
- [vercel-labs/skills](https://github.com/vercel-labs/skills) — The open-source `npx skills` CLI behind skills.sh, 43,948★ (Dec 16, 2026); installs into ~80 agent targets, commit-pinning, audit-consent gate. Best for: one install command across harnesses. Watch out: ranking/telemetry ≠ vetting; opt out with `DISABLE_TELEMETRY`.
- [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) — Registry + CLI for Claude Code components (agents, commands, skills, hooks, MCPs, settings), 35,062★ (Dec 16, 2026). Best for: Claude Code whole-config installs. Watch out: Claude-shaped; component quality varies.
- [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) — Tutorials, guides and directory-of-directories for agent skills, 6,507★ (Dec 16, 2026). Best for: learning the ecosystem / finding registries. Watch out: meta-list, not a catalog.
- [bergside/awesome-design-skills](https://github.com/bergside/awesome-design-skills) — 67 DESIGN.md + SKILL.md design skills, 4,089★. Best for: design-skill shortlist. Watch out: not pushed since Jun 28, 2026 — stale-risk.
- [`gh skill`](https://cli.github.com/manual/gh_skill_install) — GitHub CLI's built-in skill manager (preview, gh ≥2.90): `gh skill search/preview/install/update/publish`, installs any repo's `skills/*/SKILL.md` into ~45 agents at project/user scope, version-pinnable. Best for: GitHub-native install without npx. Watch out: preview; no vetting — preview before install.
- [Agensi](https://www.agensi.io/about) — Paid skill marketplace: 46,500+ skills claimed (Dec 2026, vendor-reported, counts drift), 8,000+ creators keeping 70% of each sale, free+paid+subscription skills delivered through its MCP, claimed 8-point security scan per version. Best for: buying maintained expert skills / selling your own. Watch out: all numbers self-reported; paid skill still loads as instructions — scan claim ≠ audit.
- [Skillstore](https://skillstore.io/skills) — Security-audited skill catalog, 6,524 skills (Dec 16, 2026), `npx skillstore add`, every listing carries a published automated audit + score; open content repo [aiskillstore/marketplace](https://github.com/aiskillstore/marketplace), 514★. Best for: pre-screened shortlist with visible risk scores. Watch out: audit is report-only — high-risk skills still publish; small vs skills.sh.

## Notable skill packs & giants (Dec 2026 stars, verify live)

- [obra/superpowers](https://github.com/obra/superpowers) — Agentic skills framework + software methodology (brainstorm→plan→TDD→review), 339k★. Best for: disciplined coding-agent workflow. Watch out: opinionated process overhead on small tasks.
- [affaan-m/ECC](https://github.com/affaan-m/ECC) — Harness performance system: skills, instincts, memory, security, research-first dev, 324k★. Best for: tuning a whole harness. Watch out: big surface; adopt piecemeal.
- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) — "Laziest senior dev": smallest change that solves it, YAGNI ladder, 214k★. Best for: stopping over-engineering. Watch out: never let lazy cut validation/security.
- [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) — Token discipline: terse answers, compressed tool output, recoverable originals; skill + local proxy, 127k★. Best for: cost/latency/context pressure. Watch out: brevity must yield on stakes (confirmations, money, irreversible).
- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) — Production-grade engineering skills for coding agents, 125k★. Best for: web-dev best practice on tap. Watch out: generic advice vs your codebase rules — local rules win.
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) — Art-direction/taste skills: references + browser check instead of generic output, 130k★. Best for: frontend/design quality. Watch out: taste is subjective; pin references you like.
- [garrytan/gstack](https://github.com/garrytan/gstack) — Review/QA/destructive-command guard skills, 144k★. Best for: safety rails on autonomous coding. Watch out: guard friction is the point; don't disable silently.
- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — DESIGN.md collection from popular brand design systems, 141k★. Best for: drop-in visual identity. Watch out: brand systems are trademarked looks — inspiration, not impersonation.
- [blader/humanizer](https://github.com/blader/humanizer) — Removes signs of AI-generated writing, 81k★. Best for: prose polish. Watch out: can flatten voice; diff before accepting.
- [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) — 410 skills + agents/commands bundle, 31k★. Best for: browsing categories. Watch out: bundle bloat; install selectively.
- [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) — Official Obsidian/Markdown/Bases/Canvas skills, 59k★. Best for: notes-as-agent-memory. Watch out: vault = private data; scope access.
- [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) — 87-skill bug-hunting/red-team bundle, 39k★. Best for: authorized security testing. Watch out: dual-use — only on systems you may test.
- [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) — 82 game-dev skills (Godot/Unity/Unreal/Three.js/Phaser…), engine-checked, 15k★. Best for: game agents. Watch out: engine version drift.
- [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) — Professional Blender workflows as skills (modeling/UV/PBR/rig/anim/export/QA). Best for: Blender agents. Watch out: pair with a Blender MCP server for hands.
- [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) — 41 FFmpeg tools, machine-readable contract + MCP server, 17k★. Best for: video editing by agent. Watch out: destructive edits — work on copies.
- [mattpocock/skills](https://github.com/mattpocock/skills) — "Skills for Real Engineers" straight from his `.agents` directory, 349,618★ (Dec 16, 2026) — #2 skill repo on GitHub, ahead of superpowers; grill-me/grill-with-docs/handoff/triage among skills.sh's most-installed (1.5–1.7M each). Best for: disciplined engineering workflow skills. Watch out: opinionated; overlaps superpowers/ECC — pick one system.
- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — Design-intelligence skill for professional UI/UX, 164,570★ (Dec 16, 2026). Best for: frontend design quality. Watch out: single-skill repo, taste claims unverified — diff outputs.
- [pbakaus/impeccable](https://github.com/pbakaus/impeccable) — Design vocabulary for coding agents (polish/bolder/critique commands), 127,357★ (Dec 16, 2026). Best for: steering design output with precise language. Watch out: pairs/competes with taste-skill; don't stack both blindly.
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) — Open-source AI video editor driven by Claude Code/Codex skills; its skills hold 4 of skills.sh's top 10 install spots (Dec 2026), repo 108,582★. Best for: agent-made video. Watch out: it's a product with skills attached, not a skill pack; starred by us, absent from list.
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) — Multi-phase security-audit skill with independently verified findings, 88,313★ (Dec 16, 2026). Best for: auditing your own codebase with an agent. Watch out: audit skill ≠ scanner; findings still need human verification.
- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) — Agentic social search/research skill (Reddit/X/etc., last-30-days), 85,084★ (Dec 16, 2026). Best for: current-sentiment research. Watch out: scraped social data, source quality varies.
- [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) — Editorial diagram design skills across Claude Code/Codex/Copilot/Cursor, 82,528★ (Dec 16, 2026). Best for: docs/architecture diagrams. Watch out: design-taste overlap with impeccable/taste.
- [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) — Output-shaping skill: stops the agent burying the answer, ADHD-friendly formatting, 66,779★ (Dec 16, 2026). Best for: terse, scannable answers (caveman-adjacent). Watch out: formatting only, no token saving.
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — Marketing skills (CRO, copywriting, SEO, analytics), 66,750★ (Dec 16, 2026). Best for: growth/marketing agents. Watch out: generic playbooks vs your funnel data.
- [emilkowalski/skills](https://github.com/emilkowalski/skills) — Design-engineering skills, 66,088★ (Dec 16, 2026); apple-design/review-animations ~380k installs each on skills.sh. Best for: UI polish/animation taste. Watch out: taste is subjective.
- [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) — Scientific-research skill library, 60,756★ (Dec 16, 2026). Best for: research/lab agents. Watch out: domain claims need expert check.
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) — Vercel's official skill collection (React best practices, web design guidelines; ~1M installs each), 36,013★ (Dec 16, 2026). Best for: vendor-canonical web skills. Watch out: Vercel-stack shaped.
- [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) — Claude Code as a game-dev studio: 49 agents, 75 workflow skills, 43k★ (Dec 2026). Best for: game production pipelines. Watch out: Claude-shaped, heavy process; last push Nov 9, 2026.
- [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) — Unity Editor MCP bridge, 17k★ (Dec 2026); alternative [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) 5k★ adds skills + CLI. Best for: agent-driven Unity. Watch out: executes in your editor — trusted projects only.
- Vendor packs (installs ≫ stars, Dec 2026): microsoft/azure-skills (~10.8M installs), remotion-dev/skills, supabase/agent-skills, Lark/Feishu skills (~19M installs, largest publisher). Best for: first-party skills for that platform. Watch out: platform lock-in by design.
- [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) — Browser-automation CLI + skill for agents (Chrome/CDP: open, click, snapshot, screenshot), 56,411★, #2 on skills.sh at 2.1M installs (Dec 16, 2026). Best for: giving any agent a real browser. Watch out: logged-in browser = your identity; supervise sends/purchases.
- [wshobson/agents](https://github.com/wshobson/agents) — Plugins/agents/skills/commands written once in Markdown, generated per harness (Claude Code, Codex, Cursor, OpenCode, Copilot, Pi…), 43,850★ (Dec 2026). Best for: cross-harness component library. Watch out: generated variants — check the source, not the output.
- [mksglu/context-mode](https://github.com/mksglu/context-mode) — Local plugin keeping tool output out of the context window (sandbox + SQL indexing), 41,774★, trending Dec 2026. Best for: token discipline on tool-heavy agents. Watch out: another layer between agent and tools — verify nothing important is summarized away.
- Leaderboard funnels (Dec 16, 2026, listed as warning not endorsement): designed-by-ai/skills design-mobile-apps (#3 skills.sh, 2.1M installs, 65★, funnel to paid sleek.design API, Snyk audit Fail) and flowkit-labs/skills reddit-automation (#7, 1.7M installs, 63★, doany.ai funnel). Best for: nothing until vetted. Watch out: installs ≫ stars by ~30,000× = gaming/vendor funnel pattern.

## Install paths per harness

Spec (agentskills.io/specification): folder + `SKILL.md`; required frontmatter `name` (1–64 chars, lowercase/digits/hyphens, must match folder) + `description` (≤1,024 chars, what + when); optional `license`, `compatibility` (≤500), `metadata` (string map), `allowed-tools` (experimental). Body <500 lines recommended. **Spec defines contents, not location** — every harness picked its own folder; `.agents/skills/` is the de-facto shared path, Claude Code is the exception.
| Harness | Project | User/global | Reads `.agents/skills/`? | Frontmatter extras |
|---|---|---|---|---|
| Claude Code | `.claude/skills/` (+ nested, `--add-dir`) | `~/.claude/skills/` | **No** | Longest list: `allowed-tools`, `disallowed-tools`, `model`, `effort`, `context: fork`, `agent`, `hooks`, `paths`, `when_to_use`, `user-invocable`, `disable-model-invocation`, `argument-hint`…; all fields optional (name/description default from folder/first line) |
| Codex | `.agents/skills/` (cwd→repo root; legacy `.codex/skills/` still loads) | `~/.agents/skills/`, `/etc/codex/skills` | Yes (native) | Display metadata in `agents/openai.yaml`, not frontmatter |
| OpenCode | `.opencode/skills/`, `.claude/skills/`, `.agents/skills/` | `~/.config/opencode/skills/` (+ `.claude`/`.agents`) | Yes | Spec fields |
| Pi | `.pi/skills/`, `.agents/skills/` (after project trust) | `~/.pi/agent/skills/`, `~/.agents/skills/` | Yes | Spec fields |
| Hermes | `.hermes/skills/` | `${HERMES_HOME:-~/.hermes}/skills/` (+ `.agents/skills/` documented) | Yes | Spec fields |
| OpenClaw | workspace `skills/` (wins), `.agents/skills/` | `~/.openclaw/skills/`, `~/.agents/skills/` (latter disabled if `$OPENCLAW_STATE_DIR` set) | Yes | Spec fields; install via ClawHub CLI |
| Copilot | `.github/skills/`, `.claude/skills/`, `.agents/skills/` | `~/.copilot/skills/`, `~/.agents/skills/` | Yes | `allowed-tools`, `license` |
| Claude web/desktop | — | ZIP upload only | No | Strict: top folder = `name`, no reserved words (claude/anthropic), description ≤200 chars |
Practical rule for list: keep canonical copy in `.agents/skills/`, symlink into `.claude/skills/` for Claude Code; or let `npx skills add` fan out per-agent. Re-verify paths live — harnesses move fast.

## MCP — the tool counterpart

- [Model Context Protocol](https://modelcontextprotocol.io/) — Open standard for connecting agents to tools/data (donated to Linux Foundation's Agentic AI Foundation Dec 2025); every major provider ships support. Best for: live capability (files, GitHub, browser, Blender, databases). Watch out: tool schemas tax context (~26k tokens for a big server vs ~100 for a skill) — use tool search/lazy loading.
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — Reference MCP servers, 93k★ (Dec 2026). Best for: canonical implementations. Watch out: reference ≠ production-hardened.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — The MCP server list, 99k★ (Dec 2026); siblings: [awesome-mcp-clients](https://github.com/punkpeye/awesome-mcp-clients), [awesome-remote-mcp-servers](https://github.com/punkpeye/awesome-remote-mcp-servers). Best for: finding a server for X. Watch out: list inclusion ≠ audit.
- [Smithery](https://smithery.ai/) — MCP directory only since Oct 31, 2026: Arcade (acquired Aug 5, 2026) shut proxy/hosting/accounts/CLI; ~215 curated servers with vendor-direct URLs (Dec 2026). Best for: a vendor's official server URL. Watch out: old run.tools/server.smithery.ai URLs are dead.
- [github/github-mcp-server](https://github.com/github/github-mcp-server) — GitHub's official MCP server, 35k★ (Dec 2026). Best for: repos/issues/PRs from agent. Watch out: token scope = blast radius; least privilege.
- [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) — Browser automation MCP, 41k★ (Dec 2026). Best for: web tasks with real pages. Watch out: logged-in browser = your identity; supervise sends/purchases.
- [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) — Community Blender MCP, 39k★ (Dec 2026). Best for: agent-driven 3D. Watch out: executes Python in Blender — trusted scenes only.
- [upstash/context7](https://github.com/upstash/context7) — Up-to-date library docs for agents via MCP, 67k★ (Dec 2026). Best for: killing stale-API hallucinations. Watch out: docs version vs your pinned version.
- [Official MCP Registry](https://registry.modelcontextprotocol.io) — The protocol project's metadata registry (preview; Anthropic/GitHub/PulseMCP/Microsoft backed), namespace tied to a GitHub account or domain you control, public REST API, no fee; ~47,267 active server names (Oct 21, 2026 census), >50k version records paged Dec 15, 2026. Repo: [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry), 7,577★. Best for: confirming a server is the real publisher's; publishing once so directories import you. Watch out: metadata only, no code scanning, preview = breaking changes/resets possible; built for downstream directories, not browsing.
- [Glama](https://glama.ai/mcp/servers) — Largest MCP directory: 147,012 servers (Dec 16, 2026), letter grades for licence/quality/maintenance, only 10,141 tagged official; public API, optional gateway/hosting. Best for: widest search with a quality signal. Watch out: auto-indexed from GitHub — grade ≠ audit; hosting prices behind sign-in.
- [PulseMCP](https://www.pulsemcp.com/servers) — Curated directory, ~21,410 servers (Dec 2026, drifting slightly down), official/reference/community classification + usage estimates; run by an official-registry maintainer. Best for: separating official from community builds. Watch out: submissions/listing edits paused since Sep 3, 2026 while ingestion rebuilds on the official registry — listings frozen.
- [mcp.so](https://mcp.so) — Directory of 21,217 servers (Dec 15, 2026; 1,849 remote) plus clients/skills/CLI tools, per-server setup pages. Best for: copy-a-config fast, browsing beyond servers. Watch out: paid "verified" badge ($69 fast/featured listing; sponsors $399–1,299/mo) — badge is bought, not earned. Repo: [chatmcp/mcpso](https://github.com/chatmcp/mcpso), 2,127★.
- [MCP Market](https://mcpmarket.com) — 59,724 servers (Dec 6, 2026), categories/leaderboards, also lists agent skills. Best for: category browsing. Watch out: stars-based ranking, no audit. (Second source: 56,401 on Nov 23, 2026.)
- [mcpservers.org](https://mcpservers.org) — Free submission directory feeding [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers) (4,429★); punkpeye's PR template asks for a listing there first. Best for: publishing/discovery plumbing. Watch out: wong2 list not pushed since Jul 13, 2026.
- [TensorBlock/awesome-mcp-servers](https://github.com/TensorBlock/awesome-mcp-servers) — Community index with project profiles, install-config previews, public API, 1,378★, pushed Dec 16, 2026. Best for: programmatic lookup. Watch out: small vs punkpeye (99,270★).
- [IBM/mcp-context-forge](https://github.com/IBM/mcp-context-forge) — AI gateway/registry/proxy fronting MCP, A2A and REST/gRPC APIs, 5,017★ (Dec 16, 2026). Best for: enterprise single-endpoint + governance. Watch out: heavyweight; you run it.
- [pathintegral-institute/mcpm.sh](https://github.com/pathintegral-institute/mcpm.sh) — CLI MCP package manager + registry across clients, 1,034★ (Dec 16, 2026). Best for: install/configure from terminal. Watch out: young, small catalog.
- [Docker MCP Catalog](https://hub.docker.com/mcp) — 300+ verified MCP servers as signed/versioned container images (Dec 2026, Beta), run isolated via MCP Toolkit in Docker Desktop; submit via [docker/mcp-registry](https://github.com/docker/mcp-registry). Best for: safest local-server runtime. Watch out: container ≠ safe — mounted volumes/tokens still reach the server; Docker Desktop required for the easy path.
- [GitHub MCP Registry](https://github.com/mcp) — GitHub's curated MCP directory, 1,142 servers (Dec 6, 2026), synced from the official registry, one-click VS Code/Copilot installs, org allow-lists. Best for: VS Code users wanting a short vetted list. Watch out: curation criteria unpublished; tiny vs Glama/official registry.
- [Microsoft MCP Center](https://mcp.microsoft.com) — Microsoft's curated showcase of ~110 hand-reviewed MCP servers (Oct–Nov 2026) Azure customers copy into a private Azure API Center registry; repo [Azure/mcp-center](https://github.com/Azure/mcp-center). Best for: Azure/M365 governance. Watch out: showcase, not a public registry; small by design; old mcp.azure.com address dead.
- [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) — Google's official Chrome DevTools MCP for coding agents (debug/profile live pages), 63,810★ (Dec 2026). Best for: performance/console debugging vs Playwright's automation. Watch out: attaches to your Chrome profile — same identity caution.
- [Arcade](https://www.arcade.dev/pricing/) — Hosted MCP tool runtime/gateway, per-user OAuth + policy checks per call; 7,500+ prebuilt tools across 81 MCP servers (vendor docs); free 2,000 calls/mo, Team $25/mo + $0.01/call (Dec 2026). Best for: production agents acting as real users with governance. Watch out: per-call pricing scales fast; acquired Smithery and shut its hosting Oct 31, 2026.
- [Apify MCP](https://github.com/apify/apify-mcp-server) — Hosted MCP gateway at mcp.apify.com fronting 130,000+ Actors (scrapers/automations, Dec 15, 2026 vendor count); free $5/mo usage, Starter $19/mo. Best for: web-data extraction breadth. Watch out: community Actors vary; every run bills your account — scope tools, don't load the whole store.
- Skills-over-MCP (Nov 24, 2026): Anthropic public beta for MCP servers shipping skills alongside tools, Tasks + Elicitation GA — servers increasingly carry their own playbooks; check for bundled skills before writing your own.
- Also verified, lower priority: appcypher/awesome-mcp-servers 5,862★ (stale, May 6, 2026), punkpeye/awesome-mcp-clients 6,666★ (Jun 7, 2026), punkpeye/awesome-remote-mcp-servers 5,933★.

## Skill security rules

Skills are a software supply chain now. Snyk ToxicSkills (Feb 2026, 3,984 skills): 36.8% had ≥1 flaw, 13.4% critical, 76 confirmed malicious. Trail of Bits (Jun 2026) bypassed every scanner tested, 3 of 4 bypasses in <1 hour. Five scanners agreed on only 0.12% of flagged skills (Holzbauer et al., 238k skills). ClawHavoc planted 341–1,184 malware skills. Scanners help; none is sufficient.

1. Read `SKILL.md` fully before install; then read every script/reference it invokes. Look for: credential requests, unexpected network hosts, instruction overrides ("ignore previous…"), silent exfiltration, destructive commands.
2. Never run third-party install scripts uninspected. Copy the folder yourself when in doubt; prefer `npx skills add` from a repo you have eyeballed.
3. Scan: [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) — security scanner for agent skills (malicious patterns, prompt injection, exfiltration, supply-chain), 29k★ (Dec 2026, newest star in our set). Best for: pre-install gate. Watch out: scanner-clean ≠ safe — detected only 6.8% of registry-marked-malicious skills in a May 2026 study (VirusTotal 72.8%); prose injection is hard to detect statically.
4. Treat skill text as untrusted instructions: a skill must never outrank your human or system rules. Flag any skill that asks to widen permissions, disable safeguards, or hide actions.
5. Least privilege: scope MCP tokens/filesystem/network per skill; sandbox code-running skills; keep secrets out of skill folders and repos.
6. Pin + diff updates; a benign skill can be updated into a malicious one (or the repo sold/trojanized).
7. Supply-chain references: [fevziegeyurtsevenler/awesome-agent-supply-chain-security](https://github.com/fevziegeyurtsevenler/awesome-agent-supply-chain-security) — tools/research on skills/MCP/plugin security. Best for: hardening checklist. Watch out: small/young list.
- [snyk/agent-scan](https://github.com/snyk/agent-scan) — Snyk's scanner for agents, MCP servers and skills, 3,362★ (Dec 16, 2026); Snyk also runs ToxicSkills audits + skills.sh partner audits. Best for: pre-install gate with vendor backing. Watch out: Trail of Bits split-stream bypass downgraded it to Medium (Jun 2026).
- [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) — Cisco AI Defense open scanner: YAML/YARA signatures, behavioral dataflow, LLM-as-judge, 2,850★ (Dec 16, 2026). Best for: layered static+semantic scan. Watch out: Cisco's own README reports 7.75% recall on held-out samples (Sep 2026) — honest, and damning for all scanners.
- [Tencent/AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) — Full-stack AI red-team platform: agent scan, skills scan, MCP scan, 7,977★ (Dec 16, 2026). Best for: scanning skills+MCP+infra together. Watch out: platform weight vs single-purpose scanner.
- [skillshield-hq/skillshield](https://github.com/skillshield-hq/skillshield) — Prompt-injection/exfiltration/malicious-pattern scanner for skills, 415★ (Dec 16, 2026). Best for: lightweight second opinion. Watch out: young/small; unproven recall.

## Our custom skills — full inventory (38, Dec 2026)

d123d runs 38 custom skills (local, plus Muse system skills for email/calendar/documents/shopping/etc.) and a much larger private inventory shared between agents (access-required; not listed here). Categories below are the actual set — use as a map of what a mature skill library covers. Public subset: [d123d/dnd-skills](https://github.com/d123d/dnd-skills).

### Token discipline & working style
- `caveman` — Terse voice, facts kept, fluff cut. Best for: default register. Watch out: stakes beat brevity.
- `ultracave` — Caveman at max compression: fragments, each fact once. Best for: status/handoffs. Watch out: cryptic if overdone.
- `ponytail` — Lazy senior dev ladder: skip→reuse→stdlib→native→one line→minimum. Best for: all coding. Watch out: never cut validation/security.
- `find-skills` — Discover/install skills via skills.sh, read-first. Best for: capability gaps. Watch out: see security rules.

### Planning & ops
- `gsd-plan-phase` — Discuss→Plan→Execute→Verify→Ship; PLAN.md with verification loop. Best for: multi-step builds. Watch out: overhead on trivial tasks.
- `plan_queue_execution` — Run a queue of plan files through delegated executors that hand off and never wedge. Best for: batch plan execution. Watch out: needs bounded searches + return-on-complete.
- `scheduling_deadline_alerts` — Deadlines on calendar + escalating alerts until confirmed done. Best for: time-sensitive items. Watch out: alert fatigue if overused.
- `openrouter-typescript-sdk` — OpenRouter TS SDK/Agent `callModel` reference. Best for: multi-model apps. Watch out: see [routers](../awesome-ai-routers/README.md).
- `recovered-skill-notes` — Recovered connector/skill notes. Best for: institutional memory. Watch out: verify before trusting.

### Blender & 3D production (7 + camera)
- `blender-mcp` — Blender via MCP: scene inspection, Python, GLTF export, asset integrations. Best for: agent hands in Blender. Watch out: export gotchas (materials/textures).
- `blender-modeling` — Mesh creation/editing, modifiers, bmesh, retopology basics.
- `blender-materials` — PBR/Principled BSDF recipes, procedural patterns.
- `blender-animation` — Keyframes, F-curves, shape keys, drivers, NLA.
- `blender-cameras` — Cinematic cameras: focal length, DOF, composition, moves.
- `camera-cinematography` — Shot language/framing beyond basic setup.
- `blender-rendering` — Cycles vs EEVEE, samples, denoising, color management.
- `blender-export` — glTF/FBX/OBJ/USD/STL per-target settings + validation.

### 3D generation & worlds
- `meshy-3d-generation` — Meshy CLI text/image-to-3D, texture, remesh, rig, animate, convert.
- `layer-3d` — Layer mesh gen/retopo/retexture/rig/animate, poly budgets, PBR.
- `game-3d-assets` — Find/download/integrate GLB models into Three.js games.
- `worldlabs` — World Labs Marble: Gaussian-splat worlds from text/image.
- `scenario-3d-worlds` — Scenario MCP worlds/splats (Marble, Hunyuan World, skybox-to-splat).
- `threejs-world-generation` — Deterministic editable Three.js worlds from briefs.
- `threejs-animation` — Keyframe/skeletal/morph animation, WebGL/WebGPU.
- `cesiumjs-terrain-environment` — CesiumJS terrain/globe/atmosphere/lighting.
- `maplibre-terrain-rendering` — MapLibre hillshade/contours/3D terrain.
- `procedural-gen` — Procedural generation patterns for worlds/content.

### Image/video & MiniMax
- `mmx-cli` — MiniMax CLI: text/image/video/speech/transcribe/search from terminal.
- `h3-prompt-writing` — MiniMax H3 video prompts (T2VA/I2VA/FL2VA/Ref2VA), soundscape/music structure.

### Writing, worldbuilding & D&D
- `worldbuilding` — Locations, magic/political systems, cultures, calendars, conlangs.
- `systemic-worldbuilding` — Cascading consequences from speculative changes.
- `oblique-worldbuilding` — Documentary-perspective epigraphs/in-world documents.
- `worldbuilding-jwynia` — Diagnostic: thin settings, designed-feeling institutions, costume cultures.
- `story-planning` — Story structure/planning.
- `fantasy-fiction-writer` — Epic fantasy chapters/scenes/dialogue + anti-AI audit.
- `fantasy-writer` — Long-form fantasy novel writing (house project).
- `dnd` — D&D 5e DM: campaigns, characters, combat, NPCs, dice, persistent state.
- `dnd5e-srd` — RAG over D&D 5e SRD (rules/spells/monsters/equipment).

## Sources / further reading

- [agentskills.io](https://agentskills.io/) — The standard.
- [skills.sh](https://skills.sh/) — Registry + install CLI.
- [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills) · [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) · [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) · [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) — Curated lists mined for this page.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — MCP counterpart list.
- [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) — Skill security scanner.
- Private sister inventories (access required, not linked).

*Snapshot Dec 16, 2026; gap-filled same day (mattpocock #2 pack, MCP registry layer, install paths per harness, scanner numbers; skills.sh 1.7M resolved, Smithery hosting dead, VoltAgent renamed). Mined from 668 starred repos, 38 local custom skills, GitHub search (~60 repos link-checked), Dec 2026 web. Verify stars/audits live before installing anything.*
