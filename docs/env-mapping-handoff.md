# Environment mapping handshake — agent handoff

Owner: Tyler. Date: 2026-12-07.

Status: **Spec locked. Implementation follows the batches below.** Wait for Tyler’s approval of each Tarmac64 / decomp batch, then present the full diff for review. TarmacWeb is pre-approved inside that folder. No commit unless asked.

Canonical copy: `Tarmac64/docs/env-mapping-handoff.md`. Keep OverKartDecomp and TarmacWeb copies identical.

This is **F3DEX 0.95 spherical texgen** (`G_LIGHTING | G_TEXTURE_GEN`) for custom course meshes and map objects. It is **not** F3DEX2, **not** `G_TEXTURE_GEN_LINEAR`, and **not** specular `guLookAtHilite`.

Stock reference: Rainbow Road chain-chomp (`courses/rainbow_road/course_data.c`) — `G_TEXTURE_GEN`, packed normals in the vertex color bytes, `gsSPTexture(0x07C0, 0x07C0)`, `G_CC_DECALRGB`, wrap, 32×32.

---

## 0. How to start

1. Read this file.
2. Read the live writer and reader before editing:
   - `Tarmac64 Library/TM64_Texture.cs` (`ColorCombine`, `RGBA` / `CI` / `IA` `gsSPTexture`)
   - `Tarmac64 Library/TM64_Geometry.cs` (`Vertex`, `WriteVertexBinary14` / `16`, `CompileCourseObjects`, `CompileF3DObject`, FBX import)
   - `OverKartDecomp/src/main.h` (`GfxPool`)
   - `OverKartDecomp/src/racing/skybox_and_splitscreen.c` (nine `Draw*Screen` look-at sites)
   - `OverKartDecomp/src/os/guLookAtRef.c`
   - `OverKartDecomp/include/PR/gbi.h` (`gSPLookAt`, `G_MV_LOOKATX` `0x84`, `G_MV_LOOKATY` `0x82`)
   - TarmacWeb: `src/Tarmac.Compiler/Encoding/TextureLists.cs`, `Geometry/VertexWriter.cs`, `apps/web/src/ui/TextureEditor.tsx`, `apps/web/src/viewer/mesh.ts`
3. Propose the exact files for **one** batch. Wait for explicit approval (Tarmac64 and the three decomp trees). TarmacWeb may proceed inside that folder.
4. Implement only that batch. Present the full diff. Do not start the next batch until Tyler reviews.

Tarmac64 / OverKartDecomp / AmpedUpDecomp / LibraryDecomp are approval-gated. Do not fork `src/OverKartLibrary/`.

---

## 1. Software vs course data

LookAt is **runtime**. Flags, normals, and texture scale are **compiled**.

```
Camera eye / at / up
  → guLookAtReflect(&MTXLookAt[i], &LookAt[i], …)   // software, every viewport, every frame
  → gSPLookAt(LookAt[i])                              // Fast3D MOVEMEM 0x84 / 0x82
  → course and object DLs
       ColorCombine: G_LIGHTING | G_TEXTURE_GEN
       texture DL:   gsSPTexture((w-1)<<6, (h-1)<<6)
       Vtx RGB:      packed s8 normals (alpha kept)
```

| Lives in ROM (per material / vertex) | Does not live in ROM |
|---|---|
| `G_LIGHTING \| G_TEXTURE_GEN` from GeometryBools | `LookAt` / `gSPLookAt` / camera |
| Packed `s8` normals in Vtx RGB (alpha kept) | OKHeader flag or size change |
| `gsSPTexture((w-1)<<6, (h-1)<<6)` when texgen | `G_TEXTURE_GEN_LINEAR` / `G_LOD` |
| Wrap + power-of-two texel | F3DEX2 packets |

Do **not** grow `sizeof(OKHeader)` `0xD0`. Do **not** change `ok_HeaderROM` `0xBE9178`. Do **not** put LookAt in payload BSS, bank 5, or `ok_FreeSpace`.

---

## 2. Locked decisions

| Item | Rule |
|---|---|
| Ucode | F3DEX 0.95 (1P) and F3DLX 0.95 (2P–4P racing). Same GBI. |
| Texgen | Spherical only: `G_LIGHTING \| G_TEXTURE_GEN` |
| LINEAR / LOD | Out. If checked in a save, compile as spherical (do not emit those bits). Hide/disable in Web UI. |
| F3DEX2 | Out. Do not use `gDma2p`, `G_MVO_LOOKAT*`, or 24-byte lights. |
| LookAt | One per viewport, not per object. Nintendo’s per-object `at = object center` sample is not this feature. |
| Storage | Overlay unused `GfxPool.MTXArr[4]` with `LookAt[4]` (128 bytes) plus 128 bytes pad so `GFXPool` stays at `0x1A0C0`. GfxPool size stays `0x28B70`. |
| Fill | Replace racing `guLookAt` with `guLookAtReflect` (same eye/at/up, including `Camera->UpVector`). Immediate `gSPLookAt` **before** any modelview load of that matrix. |
| Modelview | MK64 racing puts look-at on **projection** and identity on **modelview** (`FadeOutCounter2 == 0`). DMA LookAt while MV is identity so dirs stay world-space camera right/up. |
| Library | No helper that touches `DynamicP`. No KT1-only hook. Vanilla `skybox_and_splitscreen.c` + `main.h` in all three decomp trees. |
| Lighting clears | Keep KT1 `v<=6` and KT16 `gSPClearGeometryMode(G_LIGHTING)`. Env materials turn lighting+texgen back on in ColorCombine. |
| Lights | Do not add a white `Lights0`. Leave `gSPSetLights1` / `MakeLight` as-is. |
| Combiner | Do not silently rewrite. Chrome recipe is `G_CC_DECALRGB` (stock chomp). Default `MODULATERGBA` tints chrome by SHADE. |
| Texture scale | `(width-1)<<6`, `(height-1)<<6`. 32×32 → `0x07C0`. Non-texgen stays `0xFFFF`. |
| Normals | Editor-space floats on `Vertex`. Remap like position: `(nx, ny, nz) → (nx, nz, −ny)`, then `s8` length 127. Persist in XML/JSON. Missing on env-map compile → generate from triangle faces. |
| Non-env materials | Keep vertex RGBA. Do not pack normals. |
| Preview | Web Three.js spherical/equirect from authored normals and camera right/up in **editor Z-up**. Designer GL: no texgen in this effort. |
| F3DSharp | No `gsSPLookAt`. Compiler never emits LookAt. |
| Amped Up | Same vanilla `main.h` + skybox edit. Course chrome works. Object draw stays host-owned. |

---

## 3. F3DEX 0.95 contract

- `G_LIGHTING` makes the last four Vtx bytes packed normals (`nx, ny, nz, alpha`), not RGBA.
- `G_TEXTURE_GEN` replaces stored S/T with `s ∝ (N · LookAtX + 1)`, `t ∝ (N · LookAtY + 1)`.
- `gSPLookAt` is two `G_MOVEMEM` `gDma1p` packets: LookAt X at `G_MV_LOOKATX` (`0x84`), LookAt Y at `G_MV_LOOKATY` (`0x82`). Light size is 16 bytes. Keep LookAt Y `col[1] = 0x80`.
- `guLookAtReflect` already exists in `src/os/guLookAtRef.c`. The file comment that says Fast3DEX2 is leftover and wrong for MK64.
- 2P–4P racing loads F3DLX, not F3DEX. Spherical texgen is kept. LINEAR is not.

---

## 4. Runtime (batch 2)

Files (identical idea in OverKartDecomp, AmpedUpDecomp, LibraryDecomp):

- `src/main.h` — overlay `LookAt LookAt[4]` on unused `MTXArr[4]`; pad so `GFXPool` does not move.
- `src/racing/skybox_and_splitscreen.c` — nine `guLookAt(&DynamicP->MTXLookAt[i], …)` sites (`DrawFullScreen`, `DrawLeftScreen`, `DrawRightScreen`, `DrawUpScreen`, `DrawDownScreen`, `DrawUpLeftScreen`, `DrawUpRightScreen`, `DrawDownLeftScreen`, `DrawDownRightScreen`).

A file-local `LoadViewportLookAt(Camera*, s32 slot)` is allowed. Do not put it in Library.

Do not change `CustomLevels.c` lighting clears unless a later review proves ColorCombine cannot restore lighting.

Smoke: 1P F3DEX and 2P F3DLX boot to a race. Non-env courses must look unchanged.

---

## 5. Compiler (batches 3–4)

Course and objects already share texture compile (`CompileTextureObjects` / `TextureLists`). They do **not** share the vertex writer (course = 14-byte then inflate; objects = 16-byte). Both writers need the packed-normal path.

### GeometryBools

Index order (F3DEX095_Parameters): ZBUFFER, SHADE, SHADING_SMOOTH, CULL_FRONT, CULL_BACK, CULL_BOTH, FOG, **LIGHTING (7)**, **TEXTURE_GEN (8)**, TEXTURE_GEN_LINEAR (9), LOD (10), CLIPPING.

If TEXTURE_GEN is on: force LIGHTING on. Never OR LINEAR or LOD into `GeometryModes`.

Designer: existing `GeoModeBox` `G_TEXTURE_GEN`. Checking it checks LIGHTING and unchecks LINEAR/LOD.

Web: existing “Environment Map” label. Same force. Hide or disable LINEAR and LOD.

### Vertices

Persist `nx, ny, nz` (float, editor Z-up) and `hasNormal` on each vertex.

- FBX/three.js import: read the normal attribute. Rotate with the mesh (same as position rotation, no translation).
- XML: Designer per-vertex `Normal` `xyz`. Web packed `VertNormals` (`nx,ny,nz;` per vert). Missing = old save, not an error.
- Compile: if the material is texgen and a vert has no normal, generate from triangle faces (area-weighted average, then normalize).
- Pack: remap `(nx, nz, −ny)`, scale so `sqrt(x²+y²+z²) == 127`, write `s8` into RGB. Keep alpha. Ignore surface-property color overrides for RGB when packing.

### `gsSPTexture`

Texgen materials: `(width-1)<<6`, `(height-1)<<6`, on. Else `65535, 65535` as today. Untextured path stays off/`65535`.

### Combiner

Leave as authored. Document DECALRGB as chrome.

---

## 6. Authoring

- Environment Map is a per-material Geometry Mode. Course mesh and map objects use the same material DL.
- Chrome texture should wrap and be a power of two. 32×32 matches stock `0x07C0`.
- Web viewer: SphericalReflectionMapping (or equivalent) from the material texture, authored normals, editor Z-up. Not an F3DEX interpreter.
- Designer GL: no change in this effort.

---

## 7. Batches

1. **Handoff docs** — this file in Tarmac64, OverKartDecomp, TarmacWeb. Stop for review.
2. **Runtime LookAt** — `main.h` + nine skybox sites in all three decomp trees. Identical behavior.
3. **Tarmac64 compiler** — normals import/store/generate; packed Vtx; texgen scale; force LIGHTING; strip LINEAR.
4. **TarmacWeb compiler + UI + viewer** — same ROM contract. Web UI force-LIGHTING. Three.js Z-up spherical preview.
5. **Smoke** — custom course chrome (mesh) and a map object; 1P F3DEX and 2P F3DLX; non-env materials still use vertex color and `0xFFFF` scale.

WinForms Tarmac remains the golden-byte compiler until Web tests match.

---

## 8. Smoke

- Boot custom TT, 1P: env-mapped course triangles follow the camera (chrome moves with view).
- Same course, 2P: F3DLX, both viewports have independent LookAt.
- A map object with the same material chromes under object rotation.
- A neighboring non-env material keeps vertex colors and `gsSPTexture(0xFFFF, 0xFFFF)`.
- LINEAR/LOD checked in an old project compile as spherical only (no hang).
