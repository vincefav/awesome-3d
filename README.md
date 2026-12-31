# Awesome 3D

Open 3D projects worth knowing about before you build the same thing again: lighting, water, clouds, physics, plants, people and film looks.

This is a short list on purpose. To get in, a project has to show pictures or video good enough that you would want its result in your own work, have a track record in finished films or games, or be something we have used ourselves. Popularity does not count, and neither do speed charts.

**How to read it**

- ✅ means we have run it. Everything else was judged by eye from the pictures its author published. It may still be hard to install or slow.
- Licences were checked on 2026-12-30. Check again before you ship something.
- ⚠️ marks a licence that limits what you can do.

## Contents

- [Whole scenes to learn from](#whole-scenes-to-learn-from)
- [Lighting and rendering](#lighting-and-rendering)
- [Weather, sky and clouds](#weather-sky-and-clouds)
- [Water](#water)
- [Physics](#physics)
- [Terrain and plants](#terrain-and-plants)
- [Materials, shaders and effects](#materials-shaders-and-effects)
- [Agent tools](#agent-tools)
- [Photo or video to 3D](#photo-or-video-to-3d)
- [Faces, bodies and motion](#faces-bodies-and-motion)
- [Assets](#assets)
- [Film and tape looks](#film-and-tape-looks)
- [Other lists](#other-lists)
- [Before you download](#before-you-download)

## Whole scenes to learn from

- [RallyBench film](https://github.com/matthewthedude/rallybench-film) - Very realistic rally car on a wet road, built by about 100 Blender Python scripts: car, forest, puddles, spray, sound and film grade. Scripts MIT, scenes CC BY 4.0.
- [London Fox](https://github.com/petergpt/london-fox) - A moving fox rebuilt in C++ from under a minute of video, with 1.27 million strands of fur. All 39 versions are kept, from bare head to final. MIT.
- [RallyBench](https://github.com/matthewthedude/rallybench) - The same stage as a browser game in WebGPU. MIT.
- [Video to 3D walkthrough](https://github.com/echris6/video-to-3d-walkthrough) - A 15-second video rebuilt as a walkable house, with every step kept. MIT.

## Lighting and rendering

- [vork](https://github.com/voyager-so/vork) ✅ - Path tracer that renders a scene from one JSON file, no editor. MIT or Apache-2.0.
- [Tambora](https://github.com/ZDisket/Tambora) - Fast ray-traced render engine for Blender 5.3 that works with Cycles materials and lights. Version 0.1; one open report of it crashing on Windows. GPL-3.0.
- [DEYES](https://github.com/vibe007/DEYES) ✅ - Cleans grain out of path-traced frames using the frames around them, for finished animation. Works with Blender Cycles. Code Apache-2.0. ⚠️ Model under the DINOv3 licence.
- [directed-lighting](https://github.com/directed-games/directed-lighting) - Global illumination, lightmap baking, ray-traced reflections, fog and look presets for three.js on WebGPU. MIT.
- [QuasiRay](https://github.com/jordan-gibbs/QuasiRay) - Approximates ray tracing in three.js by caching light in Gaussian splats. Alpha. MIT.
- [three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer) - Path tracing for three.js scenes. MIT.

## Weather, sky and clouds

- [AllWeatherJS](https://github.com/maxliebscher/AllWeatherJS) - Skies, rain, snow and storms with sound for three.js. MIT.
- [Cloud Lab](https://github.com/lovisdotio/cloud-lab) - Volumetric clouds in WebGL 2: eight cloud families, seven lighting rigs. MIT.
- [Cloud Atlas](https://github.com/Michalogene/cloud-atlas) - Seeded skies in the browser, exported as 360° `.hdr` files for any renderer. MIT.

## Water

- [three-waterworks](https://github.com/voyager-so/three-waterworks) - Oceans, breaking surf, rivers, pools and floods for three.js. Apache-2.0 or MIT.
- [AnyWater](https://github.com/apekshik/anywater) - The same ocean built in Blender, Unreal and three.js. MIT.
- [Intertidal](https://github.com/jeantimex/Intertidal) - Waves against rock with foam, droplets and bubbles. WebGPU. MIT.
- [WateryJS](https://github.com/maxliebscher/WateryJS) - Rivers, lakes, waves and ice for three.js. MIT.
- [Cozywater](https://github.com/LeanEntropy/cozywater) - Stylized water with foam, wakes and reflections for three.js. MIT.

## Physics

- [Physika](https://github.com/voyager-so/physika) - Cloth, soft bodies, particles, fracture, gas and liquids, in Blender 4.5+ or Python. Engine MIT or Apache-2.0, add-on GPL-3.0.
- [Jolt Physics](https://github.com/jrouwe/JoltPhysics) - Established rigid-body engine used in shipped games. MIT.

## Terrain and plants

- [ProcThreeTree / TreeGen](https://github.com/SamG-Coder/ProcThreeTree) ✅ - Thousands of plant models grown from recipes. Also as a [C++ library](https://github.com/SamG-Coder/treegen-native). MIT.
- [Infinigen](https://github.com/princeton-vl/infinigen) - Procedural nature and interiors in Blender. BSD-3-Clause.
- [EZ-Tree](https://github.com/dgreenheck/ez-tree) - Procedural trees for three.js. MIT.
- [cliffgen](https://github.com/eridervishi/cliffgen) - Eroded terrain and layered cliffs as heightmaps, plus a Blender rock script. MIT.
- [GeoloJS](https://github.com/maxliebscher/GeoloJS) - Gorges, arches and riverbanks for three.js. MIT.

## Materials, shaders and effects

- [Weathered shaders](https://github.com/TonyFyled/weathered-shaders) - Rust, peeling paint, puddles, grimy glass and ivy for three.js (WebGL only). MIT.
- [GLSL Studies](https://github.com/gokayfem/glsl-studies) - 1,000 animated shader studies, from fur and fabric to terrain. MIT.
- [Caldera](https://github.com/gokayfem/caldera) - 24 bathhouse materials with maps, GLSL source and a Blender library. MIT.
- [FireyJS](https://github.com/maxliebscher/FireyJS) - Fire, molten rock and rocket exhaust for three.js. MIT.

## Agent tools

- [Blender Lab MCP](https://projects.blender.org/lab/blender_mcp) ✅ - The official connector between an agent and an open Blender. GPL-3.0.
- [Three.js Cinematic Skill](https://github.com/michaelheina/threejs-cinematic-skill-for-agents) - Reference image to a film-like three.js scene. MIT.

## Photo or video to 3D

- [blender-anything](https://github.com/TiElixir/blender-anything) - Phone video of a place to a measured Blender scene. MIT.
- [splat-walkthrough](https://github.com/michaelrubloff/splat-walkthrough) - Turns a Gaussian splat scan into handheld-looking video. Apache-2.0.

## Faces, bodies and motion

- [MetaHuman for Blender](https://github.com/Mesh-Wrights/MetaHumanForBlender) ✅ - Assembles exported MetaHumans in Blender with working rigs. GPL-3.0.
- [Google GNM](https://github.com/google/GNM) ✅ - Parametric head model with expressions. A body preview is also there. Apache-2.0.
- [Nobody](https://github.com/EddizEge/nobody) - One very detailed face in WebGPU that you can pull, wet and age. MIT.
- [SnapHead](https://github.com/SnapHead3D/SnapHead) - Photos to a textured, editable head. Apache-2.0.
- [face-3d](https://github.com/f/face-3d-skill) - Phone videos to a moving head for the web and Blender. MIT.
- [Human Lab](https://github.com/ndr3svt/humanLab) - Adjustable person in the browser with hair and clothes. Apache-2.0.
- [Kimodo](https://github.com/nv-tlabs/kimodo) - Text to body motion from NVIDIA. Apache-2.0 code. ⚠️ Model licences differ.
- [OpenPiano](https://github.com/qiao/openpiano) ✅ - MIDI to fingered hands playing a 3D piano. MIT code.

## Assets

- [Poly Haven](https://polyhaven.com) ✅ - Models, materials and skies. CC0.
- [ambientCG](https://ambientcg.com) ✅ - Materials. CC0.
- [NVIDIA SimReady](https://huggingface.co/datasets/nvidia/simready-assets) ✅ - 3,285 everyday props as USD. CC BY 4.0.
- [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) ✅ - Rigged people and hundreds of clips, best at a distance. MIT.

## Film and tape looks

- [VHS Productions](https://github.com/dmitrykurash/vhs-productions) - 69 tape, tube and film filters modelled on the machines. MIT.
- [ntsc-rs](https://github.com/ntsc-rs/ntsc-rs) - Analogue TV and VHS emulation.

## Other lists

- [awesome-blender](https://github.com/agmmnn/awesome-blender) - Blender add-ons, assets and tutorials.
- [awesome-3D-gaussian-splatting](https://github.com/MrNeRF/awesome-3D-gaussian-splatting) - Splatting papers and tools.

## Before you download

GitHub search is full of look-alike repositories offering free copies of paid renderers and engines, or game cheats, under accounts with no other history. Get commercial software from its maker. For anything small and new, read the code before running it.

## Contributing

Open an issue or pull request with a link, one plain sentence on what it does, its licence, and pictures of real output. Projects that only show a logo, a chart or a grey box will be turned down for now.

## License

The list is [CC0 1.0](LICENSE). Linked projects keep their own licences.
