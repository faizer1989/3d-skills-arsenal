# 3D Skills Arsenal

A practical stack for giving an AI agent a connected 3D workflow.

**Blender Skills is the spine. The 3D Skills Arsenal supplies worlds, assets, motion and real-time rendering around it.**

This repository is a curated map. It links to the original projects and keeps their names, licenses and ownership intact. It does not redistribute third-party code, models, media or weights.

## Start here

1. Install [Blender Skills](https://github.com/EL4CTEO/blender-skills) for the core Blender workflow.
2. Add [Blender MCP](https://github.com/ahujasid/mcp-for-blender) when your agent needs to read and drive a local Blender session.
3. Choose the layer that matches the shot you want to build.

### Codex installation

```bash
codex plugin marketplace add EL4CTEO/blender-skills
codex plugin add blender-agent-skills@blender-agent-skills
```

## The stack

| Layer | What it contributes | Starting points |
| --- | --- | --- |
| Agent control | Connects an AI agent to Blender | [Blender MCP](https://github.com/ahujasid/mcp-for-blender) |
| Blender production spine | Scene setup, modeling, materials, geometry nodes, animation, camera, light, render, compositing, simulation, export and QA | [Blender Skills](https://github.com/EL4CTEO/blender-skills) |
| Procedural worlds | Generates large natural and synthetic environments | [Infinigen](https://github.com/princeton-vl/infinigen), [Blosm](https://github.com/vvoovv/blosm), [Three Geospatial](https://github.com/takram-design-eng/three-geospatial) |
| World reconstruction | Builds explorable 3D worlds from text or pixels | [HunyuanWorld](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0) |
| Asset reconstruction | Turns images or scans into usable 3D assets | [TripoSG](https://github.com/VAST-AI-Research/TripoSG), [TRELLIS.2](https://github.com/microsoft/TRELLIS), [VGGT](https://github.com/facebookresearch/vggt), [Depth Anything 3](https://github.com/ByteDance-Seed/Depth-Anything-3) |
| Materials and look development | Surfaces, textures, HDRIs and repair tools | [Dream Textures](https://github.com/carson-katri/dream-textures), [Poly Haven](https://polyhaven.com/), [MeshLab](https://github.com/cnr-isti-vclab/meshlab) |
| Real-time and interactive 3D | Browser scenes, render engines and explorable worlds | [Three.js](https://github.com/mrdoob/three.js), [Filament](https://github.com/google/filament), [MoonRay](https://github.com/dreamworksanimation/moonray), [Spark](https://github.com/sparkjsdev/spark), [Babylon.js](https://github.com/BabylonJS/Babylon.js) |
| Character motion | Animation and movement for characters | [Kimodo](https://github.com/nv-tlabs/kimodo), [Mesh2Motion](https://github.com/Mesh2Motion/mesh2motion) |
| Animated 3D websites | Agent skills for Three.js scenes, scroll films, exploded views and browser recording | [Open 3D Skills](https://github.com/Moh4696/open-3d-skills) |

## How to choose

- Start with Blender Skills for a scene that must be editable, rendered and checked in Blender.
- Add Blender MCP when the agent needs live two-way control and visual verification.
- Add a world or asset layer when the shot needs a larger environment or a new subject.
- Add character motion when the hero must perform.
- Add a real-time layer when the final experience belongs in a browser or interactive product.

## Rights

The links above point to independent projects. Each project keeps its own license, model terms, media rights and attribution requirements. Check the original repository before redistribution or commercial use.

The cinematic demo films in the accompanying UnpackAI video remain separate community works. They are references for the workflow and are not redistributed by this repository.

## License

The documentation written in this repository is released under the MIT License. Linked projects retain their own licenses.
