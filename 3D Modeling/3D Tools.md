# 3D Tools (always use for 3D work)

Read this before any 3D modeling, UV, or export task. Installed 2026-12-23 for the Magic And Weapons game. See [[3D Modeling]] for the style rules and [[Weapon Workflow]] for the weapon steps.

Tools folder: `Desktop\Swords And Magic\tools\3d\`. Nothing here was installed into Blender. Blender was not changed or restarted.

## 1. Blender skills (Claude)
- 8 skills from arjun988/blender-skills: animation, creature-artist, lowpoly-style, prop-artist, rigging, stylized-style, texture-workflow, uv-workflow.
- Location: `Desktop\Swords And Magic\.claude\skills\`.
- They load in new Claude sessions only. A restart is needed for an already running session.

## 2. xatlas (UV unwrapping)
- What: automatic UV unwrap and atlas packing. Official C++ library: github.com/jpcy/xatlas. The Python package is unofficial bindings (mworchel/xatlas-python, MIT).
- Installed: `tools\3d\py` (xatlas 0.0.11, numpy).
- Run (never with the Python alias; use the full path; `<user folder>` works in cmd, in PowerShell use the same path):
  `<python 3.12> -I -c "import os, sys; sys.path.insert(0, os.path.expandvars(r'<project folder>\tools\3d\py')); import xatlas, numpy"`
- Call: `vmapping, indices, uvs = xatlas.parametrize(verts, faces)` with numpy arrays (verts float32 Nx3, faces uint32 Mx3).
- Tested 2026-12-23 on a two-triangle quad: works.

## 3. meshoptimizer / gltfpack (lighter models)
- **Installed, not used (rami, 2026-12-25: "we dont need it").** It is not in any workflow.
- What: mesh simplification, compression, and cleanup for glTF/GLB. Official source: github.com/zeux/meshoptimizer.
- Installed: v1.3 official Windows build at `tools\3d\gltfpack\bin\gltfpack.exe`.
- Run: `"<project folder>\tools\3d\gltfpack\bin\gltfpack.exe" -i in.glb -o out.glb -si 0.5 -cc` (`-si` keeps 50% of triangles, `-cc` compresses).
- Check the result with `gltfpack -h` for other options.

## 4. AutoRemesher (automatic quad retopology)
- What: turns a messy mesh into a clean quad mesh with a target count. Official source: github.com/huxingyi/autoremesher (1.2.0, GitHub stars 3,822 at install).
- Installed: `tools\3d\autoremesher\app\autoremesher.exe` (standalone, not a Blender add-on).
- Run: `autoremesher.exe -i in.obj -o out.obj --target-quads 4000 --report report.txt`.
- It works on .obj files. Export from Blender as OBJ first, then import the result back.
- Tested 2026-12-23: a 12-triangle cube with `--target-quads 24` came out as 6 quads and 0 non-quads (8 vertices, 0.025 s). This is the only test so far. It hasn't been run on a real game model.
- Licence: MIT, per the LICENSE file at tag 1.2.0 (Dust3D Project, 2026). The zip has no LICENSE file of its own. One older article says GPLv3, but that is out of date.
- Not installed: the Blender bridge by Adrien Rouquié (unofficial, GPLv3). Wait for an OK before adding it.

## 5. Depth Anything V2 small (depth picture)
- What: Depth Anything V2 small, a model that turns a sheet into a depth picture. It is a guide only, not a mesh.
- Installed: `Models\Scythe\DepthTool` (`model_quantized.onnx`, an onnxruntime 1.32 Windows wheel and its runtime).
- Run from `Models\Scythe`: `blender -b --factory-startup --python depth_sculpt.py` on `Sheet.png`.

## Rules for 3D work
- Use xatlas for UVs before texturing. Keep the vault style notes in [[3D Modeling]].
- Budget: check triangle counts before export. Use AutoRemesher to hit the target.
- Do not restart Blender or change its add-ons while another thread may be using it.
