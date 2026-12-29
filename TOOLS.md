[3D Skills Arsenal](README.md) / Tool library

<img src="assets/library.webp" alt="The tool library, framed by the mountains in Moon Bloom." width="100%">

The mountains above are a single image. In [Moon Bloom](scene/README.md), the camera stays put, so a backdrop works. If the camera needs to fly over that ridge, build the terrain instead. Pick tools for what the camera will see.

[Direct](#direct-the-shot) · [Build](#build-the-world) · [Reconstruct](#start-from-an-image) · [Finish](#finish-the-surface) · [Animate](#animate-a-character) · [Render](#choose-a-renderer)

## Direct the shot

- **[Blender Skills](https://github.com/EL4CTEO/blender-skills)** gives a coding agent guidance for modeling, rigging, lighting and rendering. [Start here with Codex](README.md#start-with-blender-skills).
- **[Blender Procedural Animation](https://github.com/remi-kailli/blender-procedural-animation-skill)** takes a short film from key poses to a rendered performance through Blender Python. Start here for the *Colibri* workflow.
- **[Blender MCP](https://github.com/ahujasid/mcp-for-blender)** connects a compatible agent to a running Blender session. Use it when you want to see and adjust changes in the open file.
- **[Open 3D Skills](https://github.com/Moh4696/open-3d-skills)** helps a coding agent make browser scenes, scroll-driven shots and exploded views with Three.js.

## Build the world

- **[Infinigen](https://github.com/princeton-vl/infinigen)** generates procedural terrain, vegetation and interiors. Use it when the camera will move through the scene.
- **[Blosm](https://github.com/vvoovv/blosm)** brings real streets, buildings and terrain into Blender. Start from a location rather than sketching a city block by block.
- **[Three Geospatial](https://github.com/takram-design-engineering/three-geospatial)** brings geographic scale and atmosphere into Three.js.
- **[HunyuanWorld](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0)** builds explorable worlds from text or an image.

## Start from an image

- **[TripoSG](https://github.com/VAST-AI-Research/TripoSG)** generates the shape of an object from one image.
- **[TRELLIS.2](https://github.com/microsoft/TRELLIS.2)** generates textured 3D assets from images. Try it when surface appearance matters as much as the silhouette.
- **[VGGT](https://github.com/facebookresearch/vggt)** estimates camera poses and scene geometry from views of a place.
- **[Depth Anything 3](https://github.com/ByteDance-Seed/Depth-Anything-3)** estimates depth from a still or a sequence. Use it to separate foreground and background.

## Finish the surface

- **[Poly Haven](https://polyhaven.com/)** supplies HDRIs, textures and models. Try an overcast HDRI if polished metal is losing its shape.
- **[Dream Textures](https://github.com/carson-katri/dream-textures)** brings image generation into Blender for texture studies. Check the add-on’s supported Blender versions first.
- **[MeshLab](https://github.com/cnr-isti-vclab/meshlab)** cleans and simplifies meshes. Start here when a scan is too dense to edit comfortably.

## Animate a character

- **[Kimodo](https://github.com/nv-tlabs/kimodo)** generates human and humanoid motion. Use it to explore body timing.
- **[Mesh2Motion](https://github.com/Mesh2Motion/mesh2motion-app)** lets you fit a skeleton to a model, preview motion clips and export the result.

## Choose a renderer

- **[Three.js](https://github.com/mrdoob/three.js)** lets you control a 3D scene directly in the browser.
- **[Babylon.js](https://github.com/BabylonJS/Babylon.js)** provides a web engine for interactive worlds with input and scene management.
- **[Spark](https://github.com/sparkjsdev/spark)** brings Gaussian splats into Three.js for real-time viewing.
- **[Filament](https://github.com/google/filament)** provides physically based real-time rendering for apps across desktop and mobile.
- **[MoonRay](https://github.com/OpenMoonRay/moonray)** is a production path tracer for offline film rendering. The bundled moon scene renders in Blender Cycles.

Each project has its own setup, hardware requirements and license. For the [first exercise](scene/README.md), Blender alone can open the scene. Add Blender Skills to direct the edit in Codex.

[Choose a shot](SHOTS.md) · [Machine-readable catalog](manifest.json) · [Credits](NOTICE.md)
