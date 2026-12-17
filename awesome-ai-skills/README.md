# Awesome AI Skills

Agent skills: portable instruction packages that teach an AI agent one job, plus MCP — the tool counterpart — and where to find, install, and safely vet both. Dec 2026 snapshot; star counts are Dec 2026, verify live.

Siblings: [root](../README.md) · [free cloud providers](../awesome-ai-free-cloud-providers/README.md) · [cloud providers](../awesome-ai-cloud-providers/README.md) · [local models](../awesome-ai-local-models/README.md) · [engines/inference/harness](../awesome-ai-engines-inference-harness/README.md) · [routers](../awesome-ai-routers/README.md) · [benchmarks](../awesome-ai-benchmarks/README.md) · [tools](../awesome-ai-tools/README.md)

## What a skill is

- A folder with a `SKILL.md`: YAML frontmatter (`name`, one-line `description` = when to trigger) + Markdown instructions, optionally scripts/references/assets. Anthropic introduced Agent Skills Oct 2025, published as an open standard Dec 2025; by 2026 read natively by Claude Code, Codex, Gemini CLI, Copilot, Cursor, OpenCode, Windsurf and dozens more.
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

- [skills.sh](https://skills.sh/) — Vercel's directory/leaderboard + `npx skills add <owner/repo>` CLI; largest curated registry (600k+ skills Dec 2026), listings audited by Gen/Socket/Snyk, flagged hidden. Best for: default discovery + install. Watch out: install counts are gameable; audit ≠ guarantee — still read it.
- [agentskills.io](https://agentskills.io/) — Home of the open Agent Skills standard/spec + client showcase. Best for: format rules, writing portable skills. Watch out: spec only, no catalog quality control.
- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic's official reference skills (documents: docx/pdf/pptx/xlsx, template, spec), 208k★ (Dec 2026). Best for: canonical examples + document skills. Watch out: small set by design.
- [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) — 1,000+ cross-agent skills, favours vendor/engineering-team sources. Best for: curated shortlist across Claude Code/Codex/Gemini/Cursor. Watch out: curation only, no security audit.
- [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) — 5,400+ skills filtered from the OpenClaw registry, 54k★ (Dec 2026). Best for: OpenClaw/self-hosted personal agents. Watch out: registry-scale = vet each one.
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) — Curated Claude skills/resources/tools, 81k★ (Dec 2026). Best for: Claude-first browsing. Watch out: Claude-shaped; check portability.
- [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — Skills, hooks, slash-commands, plugins for Claude Code, 60k★ (Dec 2026). Best for: whole-harness customization. Watch out: fast-moving, entries age.
- [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) — 3,800+ reusable skills for Claude Code/Codex/Cursor/Gemini, 51k★ (Dec 2026). Best for: bulk candidate pool. Watch out: quantity over curation.
- [SkillsMP](https://skillsmp.com/) — Search engine over millions of `SKILL.md` files crawled from GitHub. Best for: finding obscure skills. Watch out: no security checks, installs nothing — maximum vetting burden on you.
- [ClawHub](https://clawhub.ai/) — OpenClaw's public skill/plugin registry; VirusTotal scanning since Feb 2026 after the ClawHavoc malicious-skill campaign. Best for: OpenClaw installs. Watch out: history proves scanning is reactive.
- [d123d/dnd-skills](https://github.com/d123d/dnd-skills) — Ours, public: D&D 5e SRD, module DMing, player/companion, TTRPG roleplay, fantasy writing (`npx skills add d123d/dnd-skills`). Best for: tabletop/fantasy agents. Watch out: SRD-safe content only; campaign lore lives elsewhere (private, access-required).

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

## MCP — the tool counterpart

- [Model Context Protocol](https://modelcontextprotocol.io/) — Open standard for connecting agents to tools/data (donated to Linux Foundation's Agentic AI Foundation Dec 2025); every major provider ships support. Best for: live capability (files, GitHub, browser, Blender, databases). Watch out: tool schemas tax context (~26k tokens for a big server vs ~100 for a skill) — use tool search/lazy loading.
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — Reference MCP servers. Best for: canonical implementations. Watch out: reference ≠ production-hardened.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — The MCP server list, 99k★ (Dec 2026); siblings: [awesome-mcp-clients](https://github.com/punkpeye/awesome-mcp-clients), [awesome-remote-mcp-servers](https://github.com/punkpeye/awesome-remote-mcp-servers). Best for: finding a server for X. Watch out: list inclusion ≠ audit.
- [Smithery](https://smithery.ai/) — Searchable MCP + skills catalogue with hosted servers. Best for: quick hosted tools. Watch out: hosted = your data transits a third party.
- [github/github-mcp-server](https://github.com/github/github-mcp-server) — GitHub's official MCP server. Best for: repos/issues/PRs from agent. Watch out: token scope = blast radius; least privilege.
- [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) — Browser automation MCP. Best for: web tasks with real pages. Watch out: logged-in browser = your identity; supervise sends/purchases.
- [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) — Community Blender MCP, 39k★ (Dec 2026). Best for: agent-driven 3D. Watch out: executes Python in Blender — trusted scenes only.
- [upstash/context7](https://github.com/upstash/context7) — Up-to-date library docs for agents via MCP. Best for: killing stale-API hallucinations. Watch out: docs version vs your pinned version.

## Skill security rules

Skills are a software supply chain now: 2026 audits found vulnerabilities in a large share of marketplace skills, trojanized skills reached 1M+ installs, and ClawHavoc planted hundreds of malicious skills distributing malware. Scanners help; none is sufficient.

1. Read `SKILL.md` fully before install; then read every script/reference it invokes. Look for: credential requests, unexpected network hosts, instruction overrides ("ignore previous…"), silent exfiltration, destructive commands.
2. Never run third-party install scripts uninspected. Copy the folder yourself when in doubt; prefer `npx skills add` from a repo you have eyeballed.
3. Scan: [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) — security scanner for agent skills (malicious patterns, prompt injection, exfiltration, supply-chain), 29k★ (Dec 2026, newest star in our set). Best for: pre-install gate. Watch out: scanner-clean ≠ safe; prompt-injection in prose is hard to detect statically.
4. Treat skill text as untrusted instructions: a skill must never outrank your human or system rules. Flag any skill that asks to widen permissions, disable safeguards, or hide actions.
5. Least privilege: scope MCP tokens/filesystem/network per skill; sandbox code-running skills; keep secrets out of skill folders and repos.
6. Pin + diff updates; a benign skill can be updated into a malicious one (or the repo sold/trojanized).
7. Supply-chain references: [fevziegeyurtsevenler/awesome-agent-supply-chain-security](https://github.com/fevziegeyurtsevenler/awesome-agent-supply-chain-security) — tools/research on skills/MCP/plugin security. Best for: hardening checklist. Watch out: small/young list.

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
- [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) · [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) · [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) · [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) — Curated lists mined for this page.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — MCP counterpart list.
- [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) — Skill security scanner.
- Private sister inventories (access required, not linked).

*Snapshot Dec 16, 2026, mined from d123d's 668 starred repos, 38 local custom skills, GitHub search, and Dec 2026 web sources. Verify stars/audits live before installing anything.*
