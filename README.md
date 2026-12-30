# Awesome 3D

Open 3D projects worth knowing about before you build the same thing again: environments, lighting, water, physics, plants, people and agent tools.

Most of these appeared in late 2026, when a lot of people were solving the same problems at once. The list leans toward pieces you can reuse, and toward code that comes with a finished film or game.

**How to read it**

- ✅ means we have run it ourselves. Everything else was chosen from its README, demo or pictures, and its claims are its own.
- Licences were read from each repository on 2026-12-30. Check again before you ship something.
- ⚠️ marks a licence that limits what you can do.

## Contents

- [Night cities and driving](#night-cities-and-driving)
- [Lighting and rendering](#lighting-and-rendering)
- [Weather, sky and clouds](#weather-sky-and-clouds)
- [Water](#water)
- [Physics, cloth and destruction](#physics-cloth-and-destruction)
- [Terrain, plants and buildings](#terrain-plants-and-buildings)
- [Materials, shaders and effects](#materials-shaders-and-effects)
- [Modeling tools for agents](#modeling-tools-for-agents)
- [Blender and Unreal agent tools](#blender-and-unreal-agent-tools)
- [Photo or video to 3D](#photo-or-video-to-3d)
- [Faces, bodies and motion](#faces-bodies-and-motion)
- [Assets](#assets)
- [Film and tape looks](#film-and-tape-looks)
- [Other lists](#other-lists)
- [Before you download](#before-you-download)

## Night cities and driving

- [City After Dark](https://github.com/Leonxlnx/city-after-dark) - One-minute path-traced city film with rain, neon and 30,000 buildings. Python and Slang, Windows. MIT.
- [Cab 9 Chase](https://github.com/ezjones/cab-9-chase) - Path-traced flying-taxi chase in the rain, with its prompts and a keyframed choreography file. C++ and Vulkan. MIT.
- [Future City](https://github.com/t9t9/FutureCity) - Rainy cyberpunk city you can fly through in a browser, with furnished rooms behind the windows. [Live](https://t9t9.github.io/FutureCity/). ⚠️ No licence stated.
- [citygen](https://github.com/hxtnv/citygen) - Streets, junctions, kerbs, lane markings and building lots from a seed, for three.js or as plain data. MIT.
- [RallyBench film](https://github.com/matthewthedude/rallybench-film) - Very realistic rally car on a wet road, built by about 100 Blender Python scripts: car, forest, puddles, spray, sound and film grade. Scripts MIT, scenes CC BY 4.0.
- [RallyBench](https://github.com/matthewthedude/rallybench) - The same stage as a browser game in WebGPU. MIT.
- [Riffshift](https://github.com/alexz006/riffshift) - Combat racing game in WebGPU with generated tracks. GPL-3.0.

## Lighting and rendering

- [vork](https://github.com/voyager-so/vork) ✅ - Path tracer that renders a scene from one JSON file, no editor. MIT or Apache-2.0.
- [directed-lighting](https://github.com/directed-games/directed-lighting) - Global illumination, lightmap baking, ray-traced reflections, fog and look presets for three.js on WebGPU. MIT.
- [QuasiRay](https://github.com/jordan-gibbs/QuasiRay) - Approximates ray tracing in three.js by caching light in Gaussian splats. Alpha. MIT.
- [three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer) - Path tracing for three.js scenes. MIT.
- [Lumio Lighting](https://github.com/LumioGames/lumio-lighting) - One street under ten lighting setups, with every setting listed. MIT.
- [iso-native](https://github.com/SamG-Coder/iso-native) - Isometric worlds path traced in real time on Vulkan. MIT.

## Weather, sky and clouds

- [AllWeatherJS](https://github.com/maxliebscher/AllWeatherJS) - Skies, rain, snow and storms with sound for three.js. MIT.
- [Cloud Lab](https://github.com/lovisdotio/cloud-lab) - Volumetric clouds in WebGL 2: eight cloud families, seven lighting rigs. MIT.
- [Cloud Atlas](https://github.com/Michalogene/cloud-atlas) - Seeded skies in the browser, exported as 360° `.hdr` files for any renderer. MIT.
- [Neural Clouds](https://github.com/kylemcdonald/neural-clouds) - A 194-parameter network for light scattering inside clouds, with a path tracer to compare against. MIT.

## Water

- [three-waterworks](https://github.com/voyager-so/three-waterworks) - Oceans, breaking surf, rivers, pools and floods for three.js. Apache-2.0 or MIT.
- [AnyWater](https://github.com/apekshik/anywater) - The same ocean built in Blender, Unreal and three.js. MIT.
- [Swash](https://github.com/Zicore/swash) - Beach simulation where waves wet the sand and leave marks. WebGPU. MIT.
- [Intertidal](https://github.com/jeantimex/Intertidal) - Waves against rock with foam, droplets and bubbles. WebGPU. MIT.
- [WateryJS](https://github.com/maxliebscher/WateryJS) - Rivers, lakes, waves and ice for three.js. MIT.
- [Cozywater](https://github.com/LeanEntropy/cozywater) - Stylized water with foam, wakes and reflections for three.js. MIT.

## Physics, cloth and destruction

- [Physika](https://github.com/voyager-so/physika) - Cloth, soft bodies, particles, fracture, gas and liquids, in Blender 4.5+ or Python. Engine MIT or Apache-2.0, add-on GPL-3.0.
- [NeDO for Blender](https://github.com/Ni-zav/nedo-blender) - Layered cloth and soft bodies that avoid cutting through each other. Blender 4.2+. GPL-3.0.
- [Granularity](https://github.com/msa206/Granularity) - GPU sand, cloth and destruction for Windows, with a Blender add-on. Alpha. GPL-3.0.
- [Open Cloth Sim](https://github.com/ig-shadow-walker/openClothSim) - Real-time skirts, robes and coats for three.js, Unity and Unreal. Apache-2.0.
- [Jolt Physics](https://github.com/jrouwe/JoltPhysics) - Established rigid-body engine used in shipped games. MIT.

## Terrain, plants and buildings

- [ProcThreeTree / TreeGen](https://github.com/SamG-Coder/ProcThreeTree) ✅ - Thousands of plant models grown from recipes. Also as a [C++ library](https://github.com/SamG-Coder/treegen-native). MIT.
- [Infinigen](https://github.com/princeton-vl/infinigen) - Procedural nature and interiors in Blender. BSD-3-Clause.
- [EZ-Tree](https://github.com/dgreenheck/ez-tree) - Procedural trees for three.js. MIT.
- [cliffgen](https://github.com/eridervishi/cliffgen) - Eroded terrain and layered cliffs as heightmaps, plus a Blender rock script. MIT.
- [GeoloJS](https://github.com/maxliebscher/GeoloJS) - Gorges, arches and riverbanks for three.js. MIT.
- [KonstruktJS](https://github.com/maxliebscher/KonstruktJS) - Fences, bridges, timber frames, roofs and castle walls that fit the terrain. MIT.

## Materials, shaders and effects

- [Weathered shaders](https://github.com/TonyFyled/weathered-shaders) - Rust, peeling paint, puddles, grimy glass and ivy for three.js (WebGL only). MIT.
- [GLSL Studies](https://github.com/gokayfem/glsl-studies) - 1,000 animated shader studies, from fur and fabric to terrain. MIT.
- [Caldera](https://github.com/gokayfem/caldera) - 24 bathhouse materials with maps, GLSL source and a Blender library. MIT.
- [PBR Surface Library](https://github.com/corysimmons/pbr) - 667 generated tileable materials up to 4K. MIT.
- [GroundsJS](https://github.com/maxliebscher/GroundsJS) - 58 ground surfaces that get wet, wear down and take footprints. Apache-2.0.
- [FireyJS](https://github.com/maxliebscher/FireyJS) - Fire, molten rock and rocket exhaust for three.js. MIT.
- [TsubuNova](https://github.com/HarukiExplorer/TsubuNova) - Browser effects editor that exports to Unreal, Unity and Godot. MIT.

## Modeling tools for agents

- [Sculta](https://github.com/wrong-nebula/sculta) - Text scripts to checked solid models and CAD files, without Blender. MIT.
- [Bob](https://github.com/Bndrwe/bob) - Models, lights and renders from short scripts in one small program. MIT.
- [img2threejs](https://github.com/img2threejs/img2threejs) - Rebuilds the object in a photo as editable three.js code. Apache-2.0.
- [Crater](https://github.com/UverseLabs/crater) - Mesh booleans, repair and simplification for Rust, Python, C# and JavaScript. MIT.
- [Mesh Repair MCP](https://github.com/alphadl/mesh-repair-mcp) - Checks and repairs AI-generated meshes. MIT.

## Blender and Unreal agent tools

- [Blender Lab MCP](https://projects.blender.org/lab/blender_mcp) ✅ - The official connector between an agent and an open Blender. GPL-3.0.
- [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) - Community connector with asset search. GPL-3.0.
- [rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) - Blender connector with typed tools, undoable steps and built-in renders. Apache-2.0.
- [Blender Agent Skills](https://github.com/EL4CTEO/blender-skills) - Skills and headless tools for rigging, clothing, hair and export. MIT.
- [Sensei Environment Workflow](https://github.com/UnrealSensei/sensei-environment-workflow) - One reference image to a full Blender environment, with optional Unreal export. MIT.
- [Three.js Cinematic Skill](https://github.com/michaelheina/threejs-cinematic-skill-for-agents) - Reference image to a film-like three.js scene. MIT.
- [three.js game skills](https://github.com/marginsystems/threejs-game-rendering) - 14 skills sorted by problem, such as camera jitter and sliding feet. MIT.
- [Unreal Engine skills](https://github.com/multipliedtwice/unreal-engine-skills) - Only the Unreal 5.9 facts that models get wrong. MIT.

## Photo or video to 3D

- [blender-anything](https://github.com/TiElixir/blender-anything) - Phone video of a place to a measured Blender scene. MIT.
- [Unrender](https://github.com/chingswy/unrender) - Photo to Blender code, checked against the photo layer by layer. MIT.
- [Video to 3D walkthrough](https://github.com/echris6/video-to-3d-walkthrough) - A 15-second video rebuilt as a walkable house, with every step kept. MIT.
- [splat-walkthrough](https://github.com/michaelrubloff/splat-walkthrough) - Turns a Gaussian splat scan into handheld-looking video. Apache-2.0.
- [LichtFeld Studio](https://github.com/MrNeRF/LichtFeld-Studio) - Desktop app for training and editing Gaussian splats. GPL-3.0.
- [Kandinsky3D](https://github.com/ai-forever/Kandinsky3D) - Image to textured mesh, runs locally. Apache-2.0 code.
- [Mundus Dev](https://github.com/speridlabs/mundus-dev) - Text or photos to explorable scenes. Needs Linux and 24 GB of GPU memory. ⚠️ Own licence.
- [Grog3D](https://github.com/facebookresearch/grog3d) - A few photos to a complete scene mesh. ⚠️ Non-commercial research only.

## Faces, bodies and motion

- [MetaHuman for Blender](https://github.com/Mesh-Wrights/MetaHumanForBlender) ✅ - Assembles exported MetaHumans in Blender with working rigs. GPL-3.0.
- [Google GNM](https://github.com/google/GNM) ✅ - Parametric head model with expressions. A body preview is also there. Apache-2.0.
- [Nobody](https://github.com/EddizEge/nobody) - One very detailed face in WebGPU that you can pull, wet and age. MIT.
- [SnapHead](https://github.com/SnapHead3D/SnapHead) - Photos to a textured, editable head. Apache-2.0.
- [face-3d](https://github.com/f/face-3d-skill) - Phone videos to a moving head for the web and Blender. MIT.
- [Human Lab](https://github.com/ndr3svt/humanLab) - Adjustable person in the browser with hair and clothes. Apache-2.0.
- [Handcraft](https://github.com/kevintngo/handcraft) - 64 hand animations for Blender, Unreal and glTF. MIT.
- [Kimodo](https://github.com/nv-tlabs/kimodo) - Text to body motion from NVIDIA. Apache-2.0 code. ⚠️ Model licences differ.
- [Mesh2Motion](https://github.com/Mesh2Motion/mesh2motion-app) - Browser app that rigs a model and exports it with clips. ⚠️ App licence unclear; its [assets](https://github.com/Mesh2Motion/mesh2motion-assets) are CC0.
- [OpenPiano](https://github.com/qiao/openpiano) ✅ - MIDI to fingered hands playing a 3D piano. MIT code.

## Assets

- [Poly Haven](https://polyhaven.com) ✅ - Models, materials and skies. CC0.
- [ambientCG](https://ambientcg.com) ✅ - Materials. CC0.
- [NVIDIA SimReady](https://huggingface.co/datasets/nvidia/simready-assets) ✅ - 3,285 everyday props as USD. CC BY 4.0.
- [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) ✅ - Rigged people and hundreds of clips, best at a distance. MIT.
- [game-assets](https://github.com/Rare-Works/game-assets) - Lets an agent find free models and records the licence of each. MIT.
- [OpenGame characters](https://github.com/opengamehq/game-character-database) - 2,375 rigged characters. ⚠️ Free to use in games, no redistribution.

## Film and tape looks

- [VHS Productions](https://github.com/dmitrykurash/vhs-productions) - 69 tape, tube and film filters modelled on the machines. MIT.
- [ntsc-rs](https://github.com/ntsc-rs/ntsc-rs) - Analogue TV and VHS emulation.
- [Camera Shakify](https://github.com/EatTheFuture/camera_shakify) - Real handheld camera shake for Blender. GPL-3.0 code, CC0 data.

## Other lists

- [awesome-blender](https://github.com/agmmnn/awesome-blender) - Blender add-ons, assets and tutorials.
- [awesome-3D-gaussian-splatting](https://github.com/MrNeRF/awesome-3D-gaussian-splatting) - Splatting papers and tools.
- [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) - Game development skills for coding agents.
- [awesome-ai-archviz](https://github.com/QuantGeekDev/awesome-ai-archviz) - AI tools for architecture.

## Before you download

GitHub search is full of look-alike repositories offering free copies of paid renderers and engines, or game cheats, under accounts with no other history. Get commercial software from its maker. For anything small and new, read the code before running it.

## Contributing

Open an issue or pull request with a link, one plain sentence on what it does, and its licence. Working code or a playable demo beats a trailer.

## License

The list is [CC0 1.0](LICENSE). Linked projects keep their own licences.
