# Directed Games

Tools for making games on the web. We build in the open: a map editor, a WebGPU lighting kit, a real-time ocean, and the ComfyUI pipelines we use for 3D assets and AI video.

[directedgames.com](https://directedgames.com) · [Browse the toolkit](https://directedgames.com/build/)

---

## Open source projects

### Directed Workbench
**[Workbench](https://github.com/directed-games/workbench)** · JavaScript · Apache 2.0 + Commons Clause (source-available)

A browser map editor for game maps seen from above. Edit a map's plan, check that it fits, view it in 3D, and review the game's models (GLB and FBX) in a built-in model viewer. The core works for any game; game-specific pieces, checks and build steps live in one project config file. It runs on your machine only, with no runtime dependencies.

### Directed Lighting
**[directed-lighting](https://github.com/directed-games/directed-lighting)** · JavaScript · MIT

A drop-in WebGPU lighting kit for Three.js r187: sky, sun shadows, global illumination, hybrid BVH ray tracing, GPU lightmapping, IES and projector lights, volumetrics, look presets, diagnostics and post-processing. It drops into an existing scene and keeps your own lights, materials and camera.

### Directed Desert
**[directed-desert](https://github.com/directed-games/directed-desert)** · JavaScript · MIT

A WebGPU desert for Three.js r187: dune fields baked from wind physics in about 20 seconds (once, then cached), drawn as a walkable sand sea with kilometre-long dune shadows, ripples, footprints, blowing sand, rocks and plants. The dune bake has no dependencies, and no textures or models are shipped: every dune, stone and plant is made in code from a seed.

### Directed Ocean
**[directed-ocean](https://github.com/directed-games/directed-ocean)** · JavaScript · MIT

A zero-dependency, real-time 3-cascade FFT ocean simulation with GPU buoyancy, ballistic spray, procedural foam and coastal shoal shading. Runs on WebGPU with an automatic WebGL2 fallback, with no build step.

---

## ComfyUI pipelines

### ComfyUI model workflows
**[comfy-ui-model-workflows](https://github.com/directed-games/comfy-ui-model-workflows)** · Python · MIT

Turn reference views of one subject into a game-ready 3D asset: Pixal3D or TRELLIS.2 generates the mesh, UltraShape refines it, and a Blender finish pass bakes a GLB with PBR textures. One command goes from a folder of views to a finished model.

### Agentic storyboard
**[comfy-ui-agentic-storyboard](https://github.com/directed-games/comfy-ui-agentic-storyboard)** · Python · MIT

A visual storyboard for AI video, built to be worked on by a person and an AI agent together. A board of shots, a timeline and animatic, director's notes, frames generated through your local ComfyUI, and approved shots exported as folders for rendering.

### ComfyUI video workflows
**[comfy-ui-video-workflows](https://github.com/directed-games/comfy-ui-video-workflows)** · Python · MIT

Production ComfyUI workflows for AI video on open-weight models: lip-synced dialogue, singing, dance, motion and B-roll, relighting and voice. Tested on an RTX 4090.

---

Made by [Directed Games](https://directedgames.com).
