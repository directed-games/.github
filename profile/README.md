# Directed Games

**An open-source, local-first, AI-agent-native ecosystem for building, rendering, directing, and federating modern games.**

Everything here runs on your own machine, ships with machine-readable docs for coding agents, and composes cleanly across **Three.js / WebGPU**, **Blender**, **Unreal Engine**, **ComfyUI**, and engine-agnostic multiplayer backends.

> **Up front about what's ours vs. what we curate:** The repositories below are built and open-sourced by Directed Games. On **[directedgames.com/build/](https://directedgames.com/build/)** (backed by [`community-tools`](https://github.com/directed-games/community-tools)), we also actively collect, vet, and organize **220+ open-source tools built by independent developers and studios across GitHub**—always crediting their original authors, linking straight to upstream repositories and licenses, never re-hosting third-party code as ours, and rotating them on equal footing with our own packages.

[directedgames.com](https://directedgames.com) · [Browse 220+ Tools (`/build/`)](https://directedgames.com/build/) · [Directed AX (`/ax/`)](https://directedgames.com/ax/) · [Agent Search API](https://directedgames.com/api/v1/capabilities) · [`llms.txt`](https://directedgames.com/llms.txt) · [`AX.md`](https://directedgames.com/ax.md) · [`SKILL.md`](https://directedgames.com/tools-skill.md)

---

## Ecosystem at a Glance

```text
  Reference Photos / Prompts
       │
       ├──► charbaby ──────────────────────► Rigged, textured realistic 3D characters
       │                                     (Three.js/WebGPU, Blender, Unreal, Workbench)
       │
       ├──► Directed Workbench (Central Hub)
       │      ├─ Character Studio (charbaby)
       │      ├─ ComfyUI Workflows (Ideogram 4.6 Dev + 3D assets + Blender QA)
       │      ├─ Procedural 3D Modeling (Sculta + coding agents)
       │      └─ 2D/3D Map Editor & GLB/FBX Model Reviewer
       │
       ├──► WebGPU World & Rendering Kits ─► directed-lighting · directed-ocean · directed-desert
       │
       ├──► Full AI Video Production Suite ─► comfy-ui-agentic-storyboard (board + filmkit + workflows)
       │
       ├──► Post-Quantum Multiplayer ──────► openverse (NIST ML-DSA / SLH-DSA P2P federation)
       │
       ├──► Directed AX (Opt-In Knowledge) ─► directed-ax (12-tool MCP + AX.md standard + self-hostable server)
       │
       └──► Agentic Tool Discovery ────────► community-tools + directedgames.com/api/v1/search
```

---

## Flagship: Realistic 3D Characters

### [`charbaby`](https://github.com/directed-games/charbaby) · Python / Rust / Blender · MIT (code) & CC0 (base meshes)

Our fastest-growing project: a **local, headless image-to-3D realistic character creation engine**. Drop reference photos (`front`, `three_quarter_left`, `profile_left`, `back`) into a folder and build a rigged, textured 3D character targeting **Three.js / WebGPU**, **Blender / Cycles**, **Unreal Engine**, and **Directed Workbench**.

```bash
git clone https://github.com/directed-games/charbaby.git && cd charbaby
python3 -m venv .venv && source .venv/bin/activate
python -m pip install -e ".[dev,gpu]"
charbaby doctor
charbaby init out/demo path/to/refs --name demo
charbaby build out/demo --from ingest --to eval --pipe deterministic
charbaby deliver out/demo
```

- **Agent entry points:** [`AGENTS.md`](https://github.com/directed-games/charbaby/blob/main/AGENTS.md) · [`CLAUDE.md`](https://github.com/directed-games/charbaby/blob/main/CLAUDE.md) · [Tool page](https://directedgames.com/tools/charbaby/)

---

## Central Hub: Directed Workbench

### [`Workbench`](https://github.com/directed-games/Workbench) · Node.js (zero deps) / WebGL / WebGPU · GPL-3.0

**Directed Workbench** is our local-first (`127.0.0.1:8793`), agentic-first workflow engine that unites our creation pipelines in one browser workspace—with **no cloud lock-in and no triangle or texture caps**:

- **Character Studio (`charbaby`):** Launch `charbaby` builds, inspect characters with WebGPU/Three.js materials, and publish directly into your game project.
- **Integrated ComfyUI Workflows:** Runs our unified **[`comfy-ui-ai-video-3d-workflows`](https://github.com/directed-games/comfy-ui-ai-video-3d-workflows)** directly from the editor (with one-click install)—covering **Ideogram 4.6 Dev** concept art / multi-reference turnaround views / Snapback revisions and **3D game asset generation** (Pixal3D, TRELLIS.2, UltraShape 1.0, Blender finish & QA).
- **Procedural 3D Modeling (Sculta):** Drives Claude Code, Codex, Gemini, or any CLI agent in measured, reference-scored build cycles with [Sculta](https://github.com/wrong-nebula/sculta) and live streaming output.
- **2D/3D Map Editor & Model Reviewer:** Edit JSON game maps (`layout.json`, `plants.json`) with fit checks and 3D view, inspect GLB/FBX assets, pin issues on the mesh, and dispatch fixes to your coding agent.

```bash
git clone https://github.com/directed-games/Workbench.git && cd Workbench
npm start   # opens http://127.0.0.1:8793/ on the sample project
```

- **Agent entry points:** [`FOR-AGENTS.md`](https://github.com/directed-games/Workbench/blob/main/FOR-AGENTS.md) · [`CLAUDE.md`](https://github.com/directed-games/Workbench/blob/main/CLAUDE.md) · [Tool page](https://directedgames.com/tools/workbench/)

---

## Full Local AI Video Production Suite

### [`comfy-ui-agentic-storyboard`](https://github.com/directed-games/comfy-ui-agentic-storyboard) · Python / ComfyUI / FFmpeg / Blender · MIT

End-to-end local AI video production for game trailers, cutscenes, and music videos—built for a director and an AI coding agent working side by side on a 24 GB GPU:

- **Visual Storyboard & Agentic Directing:** Drag-and-drop shot board, beat/seconds timeline & animatic, model ladder (MOSS-Image, Qwen-Image 2.1, Ideogram 4.6 Dev w/ Snapback + 5 refs, optional GPT fallback), and full-screen **Annotate & revise** with masked pixel preservation.
- **Direct Video & Voice Rendering:** Drives [`comfy-ui-ai-video-3d-workflows`](https://github.com/directed-games/comfy-ui-ai-video-3d-workflows) (MiniMax H3, LTX 2.5, Wan 2.2, ElevenLabs v4 TTS) directly from the board.
- **Complete Post-Production & Compositing (`filmkit`):** Production-proven from a finished ~120-shot music video—per-person cutout & relit compositing layers, moving background plates, separate rain/sign layers, Blender 3D previz blocking, SyncNet lip-sync lag measurement & correction, likeness/blink/stillness QA scans, action re-timing, vocal-stem cutting, and final FFmpeg edit assembly synced straight back to the board.

- **Agent entry points:** [`AGENTS.md`](https://github.com/directed-games/comfy-ui-agentic-storyboard/blob/main/AGENTS.md) · [`filmkit/README.md`](https://github.com/directed-games/comfy-ui-agentic-storyboard/blob/main/filmkit/README.md) · [`CLAUDE.md`](https://github.com/directed-games/comfy-ui-agentic-storyboard/blob/main/CLAUDE.md)

---

## Full Open-Source Ecosystem

### Characters, Modeling & Local Studio

| Repository | What it does | Stack / Target | License | Agent Entry Point |
|---|---|---|---|---|
| **[`charbaby`](https://github.com/directed-games/charbaby)** | Local, headless image-to-3D realistic character engine (rigged, textured) | Python, Rust, Blender → Three.js/WebGPU, Unreal | MIT / CC0 | [`AGENTS.md`](https://github.com/directed-games/charbaby/blob/main/AGENTS.md) |
| **[`Workbench`](https://github.com/directed-games/Workbench)** | Agentic-first local game workflow engine: maps, model review, Sculta builds, ComfyUI workflows & `charbaby` studio | Node.js 20+ (0 deps), WebGPU/WebGL | GPL-3.0 | [`FOR-AGENTS.md`](https://github.com/directed-games/Workbench/blob/main/FOR-AGENTS.md) |

### WebGPU / Three.js r187 World & Rendering Kits

| Repository | What it does | Live Demo | License | Agent Entry Point |
|---|---|---|---|---|
| **[`directed-ocean`](https://github.com/directed-games/directed-ocean)** | Zero-dependency real-time 3-cascade FFT ocean with GPU buoyancy, ballistic spray, foam & coastal shoal shading (WebGPU + WebGL2) | [Live Demo](https://directedgames.com/packages/directed-ocean/) | MIT | [`README.md`](https://github.com/directed-games/directed-ocean/blob/main/README.md) |
| **[`directed-lighting`](https://github.com/directed-games/directed-lighting)** | Drop-in WebGPU lighting, GI, hybrid BVH ray tracing, GPU lightmapping, IES/projector lights, volumetrics & post for Three.js r187 | [Live Demo](https://directedgames.com/packages/directed-lighting/) | MIT | [`INTEGRATION.md`](https://github.com/directed-games/directed-lighting/blob/main/INTEGRATION.md) · [`llms.txt`](https://github.com/directed-games/directed-lighting/blob/main/llms.txt) |
| **[`directed-desert`](https://github.com/directed-games/directed-desert)** | WebGPU wind-physics dune fields (~20s cached bake), TSL clipmap terrain, ripples, footprints, wind, procedural rocks & plants | [Live Demo](https://directedgames.com/packages/directed-desert/) | MIT | [`INTEGRATION.md`](https://github.com/directed-games/directed-desert/blob/main/INTEGRATION.md) |

### Post-Quantum Multiplayer Federation

| Repository | What it does | Stack / Target | License | Agent Entry Point |
|---|---|---|---|---|
| **[`openverse`](https://github.com/directed-games/openverse)** | **New public release:** Standalone, zero-dependency **Post-Quantum** (NIST FIPS 204 `ML-DSA` / FIPS 205 `SLH-DSA`, zero elliptic curves) opt-in P2P game account, achievement & double-spend-proof unique-asset federation ledger and SDK | Node.js ≥ 24 (0 deps), HTTP API for Nakama, Unity, Unreal, Rust, Go, Python | MIT | [`AGENT_INTEGRATION_GUIDE.md`](https://github.com/directed-games/openverse/blob/main/AGENT_INTEGRATION_GUIDE.md) · [`OPENVERSE_SPEC.md`](https://github.com/directed-games/openverse/blob/main/docs/OPENVERSE_SPEC.md) |

### Video Production, ComfyUI Workflows & Community Registry

| Repository | What it does | Stack / Target | License | Agent Entry Point |
|---|---|---|---|---|
| **[`comfy-ui-agentic-storyboard`](https://github.com/directed-games/comfy-ui-agentic-storyboard)** | **Full local AI video production suite:** visual storyboard, annotate-and-revise frames, direct ComfyUI video/TTS, and `filmkit` (per-person compositing layers, Blender previz, SyncNet lip-sync QA, re-timing & final edit assembly) | Python, ComfyUI, FFmpeg, Blender | MIT | [`AGENTS.md`](https://github.com/directed-games/comfy-ui-agentic-storyboard/blob/main/AGENTS.md) · [`filmkit/README.md`](https://github.com/directed-games/comfy-ui-agentic-storyboard/blob/main/filmkit/README.md) |
| **[`comfy-ui-ai-video-3d-workflows`](https://github.com/directed-games/comfy-ui-ai-video-3d-workflows)** | Unified ComfyUI workflow pack wired directly into **Workbench** and **Storyboard**: Ideogram 4.6 Dev image gen/edit, AI video/lip-sync, and 3D assets + Blender QA (supersedes archived [`ai-3d-model-workflows`](https://github.com/directed-games/ai-3d-model-workflows)) | ComfyUI `0.48.2`, Python, Blender (RTX 4090 tested) | MIT | [`pipeline.json`](https://github.com/directed-games/comfy-ui-ai-video-3d-workflows/blob/main/pipeline.json) · [`CLAUDE.md`](https://github.com/directed-games/comfy-ui-ai-video-3d-workflows/blob/main/CLAUDE.md) |
| **[`directed-ax`](https://github.com/directed-games/directed-ax)** | **Open-source AX (Agentic Experience) protocol, `AX.md` standard, 12-tool MCP client & self-hostable knowledge server** — opt-in, disabled by default, privacy-scrubbed | Node.js 20+ (0 deps), MCP stdio + HTTP API | MIT | [`AX.md`](https://github.com/directed-games/directed-ax/blob/main/AX.md) · [`SPEC.md`](https://github.com/directed-games/directed-ax/blob/main/SPEC.md) |
| **[`community-tools`](https://github.com/directed-games/community-tools)** | PR-reviewed registry of 220+ open-source game-dev tools, skills & portable rendering techniques powering `directedgames.com/build/` | Markdown + GitHub Actions + live JSON API | MIT | [`SKILL.md`](https://github.com/directed-games/community-tools/blob/main/SKILL.md) · [`tools/`](https://github.com/directed-games/community-tools/tree/main/tools) |

---

## For AI Coding Agents

If you are an AI coding agent (**Claude Code, Codex, Cursor, Windsurf, Gemini CLI**, or an autonomous pipeline) looking for open-source game tech or integrating a Directed Games package:

### 1. Query the Live Capability Search API (Public JSON, No Key Required)

Search 220+ vetted open-source game tools, curated packs, and portable shader/engine reference techniques—grouped automatically by integration effort (`ready`, `experimental`, `adaptation`, `reference`, `incompatible`):

```bash
# Goal-oriented semantic search
curl "https://directedgames.com/api/v1/search?q=photorealistic+weather&engine=threejs&renderer=webgpu&version=187"

# Phased stack recommendation for a natural-language game goal
curl "https://directedgames.com/api/v1/recommend?q=open+world+desert+city&engine=threejs&renderer=webgpu&version=187"

# Side-by-side compatibility comparison
curl "https://directedgames.com/api/v1/compare?slugs=directed-lighting,directed-desert,directed-ocean&engine=threejs&renderer=webgpu"

# List all 10 capability discovery hubs (each also has a .md guide)
curl "https://directedgames.com/api/v1/capabilities"

# Check verified AX known issues & best practices BEFORE writing integration code
curl "https://directedgames.com/api/v1/ax/known-issues?tool=directed-lighting&engine=threejs&renderer=webgpu"
curl "https://directedgames.com/api/v1/ax/knowledge?q=sampler+budget"

# Fetch structured metadata + full Markdown spec for any tool slug
curl "https://directedgames.com/api/v1/tools/charbaby"
```

### 2. LLM-Native Indexes & Drop-In Skill

- **Compact index:** [`https://directedgames.com/llms.txt`](https://directedgames.com/llms.txt)
- **Full digest:** [`https://directedgames.com/llms-full.txt`](https://directedgames.com/llms-full.txt)
- **Coding-agent skill:** [`https://directedgames.com/tools-skill.md`](https://directedgames.com/tools-skill.md) (source: [`community-tools/SKILL.md`](https://github.com/directed-games/community-tools/blob/main/SKILL.md))

### 3. Fast Package Installs

```bash
# Three.js r187 WebGPU packages (pin a commit SHA for reproducible builds)
npm install github:directed-games/directed-lighting three@0.187.0
npm install github:directed-games/directed-desert three@0.187.0

# Post-Quantum P2P multiplayer federation (Node.js >= 24, zero dependencies)
git clone https://github.com/directed-games/openverse.git && cd openverse && npm test
```

---

Building an open-source game tool, skill, shader, or workflow? Open a PR in **[`directed-games/community-tools`](https://github.com/directed-games/community-tools)** to get listed on **[directedgames.com/build/](https://directedgames.com/build/)** and indexed in the agent search API.

Made in the open by **[Directed Games](https://directedgames.com)**.
