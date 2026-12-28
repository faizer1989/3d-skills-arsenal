<div align="center">
  <a href="https://github.com/faizer1989/3d-skills-arsenal">
    <img src="assets/hero-art.png" alt="3D Skills Arsenal — a luminous aperture opening into an agent-directed 3D world" width="100%" />
  </a>
</div>

<p align="center">
  <strong>A production-minded map for making an AI agent carry a 3D shot from idea to world.</strong>
</p>

<p align="center">
  <a href="https://github.com/faizer1989/3d-skills-arsenal/stargazers"><img src="https://img.shields.io/github/stars/faizer1989/3d-skills-arsenal?style=flat-square&color=ffb45e" alt="GitHub stars" /></a>
  <a href="https://github.com/faizer1989/3d-skills-arsenal/blob/main/LICENSE"><img src="https://img.shields.io/github/license/faizer1989/3d-skills-arsenal?style=flat-square&color=8fe5e0" alt="MIT license" /></a>
  <img src="https://img.shields.io/badge/status-curated%20map-ff75c3?style=flat-square" alt="Curated map" />
</p>

> **Blender Skills is the spine.** The **3D Skills Arsenal** supplies worlds, assets, motion and real-time rendering around it.

The visual system is documented in [`DESIGN.md`](DESIGN.md), so the hero, diagrams and motion keep one authored direction as the arsenal grows.

This is a visual, practical index of projects that help an agent build a scene that behaves like a scene. Start with the Blender production spine, then add the layer that your shot actually needs.

## See the idea move

The hero above is the single visual anchor. The motion version is packaged separately so the README keeps one clear first impression without repeating the same frame.

**Motion preview**  [`arsenal-loop.mp4`](assets/arsenal-loop.mp4) · [`arsenal-loop.gif`](assets/arsenal-loop.gif)

For the still art use [`hero-art.png`](assets/hero-art.png). For an editable type and layout fallback use [`hero.svg`](assets/hero.svg).

## One connected workflow

The Arsenal is organized around four jobs that make a 3D result feel authored.

<img src="assets/storyboard.svg" alt="Four-beat storyboard showing camera, world, transformation and character" width="100%" />

1. **Camera** gives the subject somewhere to go.
2. **World** keeps geography coherent while the camera travels.
3. **Change** makes a transformation visible instead of implied.
4. **Character** lets material, motion and performance become memorable.

## Start here

### 1. Install the production spine

[Blender Skills](https://github.com/EL4CTEO/blender-skills) is the core workflow for scene setup, modeling, materials, animation, camera, lighting, rendering, compositing, simulation, export and QA.

```bash
codex plugin marketplace add EL4CTEO/blender-skills
codex plugin add blender-agent-skills@blender-agent-skills
```

### 2. Give the agent live Blender control when the shot needs it

[Blender MCP](https://github.com/ahujasid/mcp-for-blender) connects an agent to a local Blender session for scene edits and visual checks.

### 3. Add a layer by the shot you want

Do not install the whole list by default. Pick the smallest stack that can carry the hero, the action and the final payoff.

## The layer map

<img src="assets/pipeline.svg" alt="Layer map from agent control through Blender spine, world generation and real-time experience" width="100%" />

| Layer | What it contributes | Starting points |
| --- | --- | --- |
| **Agent control** | Reads and drives a local Blender session | [Blender MCP](https://github.com/ahujasid/mcp-for-blender) |
| **Blender production spine** | Editable scenes, modeling, materials, geometry nodes, animation, camera, light, render, compositing, simulation, export and QA | [Blender Skills](https://github.com/EL4CTEO/blender-skills) |
| **Procedural worlds** | Large natural and synthetic environments | [Infinigen](https://github.com/princeton-vl/infinigen), [Blosm](https://github.com/vvoovv/blosm), [Three Geospatial](https://github.com/takram-design-eng/three-geospatial) |
| **World reconstruction** | Explorable 3D worlds from text or pixels | [HunyuanWorld](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0) |
| **Asset reconstruction** | Usable 3D assets from images or scans | [TripoSG](https://github.com/VAST-AI-Research/TripoSG), [TRELLIS.2](https://github.com/microsoft/TRELLIS), [VGGT](https://github.com/facebookresearch/vggt), [Depth Anything 3](https://github.com/ByteDance-Seed/Depth-Anything-3) |
| **Materials and look development** | Surfaces, textures, HDRIs and repair tools | [Dream Textures](https://github.com/carson-katri/dream-textures), [Poly Haven](https://polyhaven.com/), [MeshLab](https://github.com/cnr-isti-vclab/meshlab) |
| **Real-time and interactive 3D** | Browser scenes, render engines and explorable worlds | [Three.js](https://github.com/mrdoob/three.js), [Filament](https://github.com/google/filament), [MoonRay](https://github.com/dreamworksanimation/moonray), [Spark](https://github.com/sparkjsdev/spark), [Babylon.js](https://github.com/BabylonJS/Babylon.js) |
| **Character motion** | Movement and performance for characters | [Kimodo](https://github.com/nv-tlabs/kimodo), [Mesh2Motion](https://github.com/Mesh2Motion/mesh2motion) |
| **Animated 3D websites** | Three.js scenes, scroll films, exploded views and browser recording | [Open 3D Skills](https://github.com/Moh4696/open-3d-skills) |

## Choose the stack by the shot

| If the shot needs… | Begin with… | Add… |
| --- | --- | --- |
| An editable cinematic Blender scene | Blender Skills | Blender MCP for live inspection |
| A large natural environment | Blender Skills | Infinigen or HunyuanWorld |
| A new subject from an image or scan | Blender Skills | TripoSG, TRELLIS.2, VGGT or Depth Anything 3 |
| A hero that has to perform | Blender Skills | Kimodo or Mesh2Motion |
| An interactive browser experience | Three.js or Babylon.js | Open 3D Skills and a real-time renderer |

## What this repository contains

- [`manifest.json`](manifest.json) — machine-readable layer map and source links.
- [`DESIGN.md`](DESIGN.md) — visual direction, tokens and asset roles.
- [`assets/hero-art.png`](assets/hero-art.png) — cinematic hero artwork.
- [`assets/hero.svg`](assets/hero.svg) — editable type and layout fallback.
- [`assets/arsenal-loop.gif`](assets/arsenal-loop.gif) — GitHub-safe animated hero loop.
- [`assets/storyboard.svg`](assets/storyboard.svg) — four-beat creative treatment.
- [`assets/pipeline.svg`](assets/pipeline.svg) — visual stack map.
- [`NOTICE.md`](NOTICE.md) — source and rights notes.

## Rights and provenance

This repository links to independent projects and keeps their names, licenses and ownership intact. Each linked project has its own license, model terms, media rights and attribution requirements. Check the original source before redistribution or commercial use.

The cinematic community films shown in the accompanying UnpackAI Short remain separate works. They are references for the workflow and are not redistributed by this repository.

## License

The documentation and original visual assets written here are released under the [MIT License](LICENSE). Linked projects retain their own licenses.
