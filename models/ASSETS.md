# Model manifest (create-game-assets skill)

All runtime models are glTF 2.0 stored as `.gltf.json` (JSON + one base64 buffer; see `loadModelJSON` in `src/04_engine.js`).

| Field | Value |
| --- | --- |
| Source | Meshy image-to-3D (meshy-t2.5 / meshy-n1) from Tony's standee art and GPT Image boss concepts, rigged in Meshy |
| Raw GLBs | Tony's PC: `G:\ALL PROJECTS\Game test flder\ninthshard\` (models, art\concept) |
| Pipeline | gltf-transform resize (768/1024 px), WebP textures, KHR_mesh_quantization, then v1.49.0 `tools/meshopt.mjs` (EXT_meshopt_compression, FILTER) |
| Runtime decoder | `public/vendor/meshopt_decoder.js` (meshoptimizer 1.3, MIT, see `meshopt_decoder.LICENSE.md`) |
| Materials | converted to MeshToonMaterial at load (cel look) + toon rim light (`src/04d_rim.js`) |
| Budgets | hero rig <= 1 MB, boss rig <= 1 MB, textures 1024 px max (a hero is ~80-150 px tall on screen) |
| Load order | heroes first (title screen), then bosses two at a time; the region you enter loads its boss next |

Adding a model: export GLB -> `node tools/glb2json.js x.glb` -> `node tools/meshopt.mjs x.gltf.json x.gltf.json` -> run `qa/tests/tassets.js`.
Keep transforms and node names (no flatten/join: the rigs and named parts depend on them).
