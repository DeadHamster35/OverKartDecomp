# Local Gravity — agent handoff (reimplement from zero)

This feature was implemented, smokes, then **lost**. There is no remaining gravity code. Rebuild it from this document. Do not invent a new design unless Tyler asks.

Canonical copies: `Tarmac64/docs/local-gravity-handoff.md` and `OverKartDecomp/docs/local-gravity-handoff.md`. Keep them identical.

## Current repo state (2026-11-16)

Gravity is **gone** from Tarmac64, OverKartDecomp, AmpedUpDecomp, and LibraryDecomp.

Still present (use these; do not replace):

- `AddGravityEdit`, `CheckMapBGZXHook`, `CustomCheckBump2` — existing water/surface hooks
- `SEARCHLIST { Address, Status u8, Area u8, Flag u16 }`
- `CompileSurfaceTable` still writes SEARCHLIST Flag as hardcoded `Int16 0`
- `SearchList3(section->Address, section->Status, section->Area)` — third arg becomes `FaceStruct.Flag` low bits; **0x0100 is unused** and is the gravity bit
- `MakeAlignMatrix(dest, axisZ, cosAxisY, axisX, yaw)` — args are **(nZ, nY, nX)**, not (nX, nY, nZ)

Do **not** revert TKMK00 / map-select / banner HotSwap work.

## Goal

Per-mesh **local gravity** so extreme slopes are drivable (later Mario Kart style). Full loops are a stretch, not the bar.

Not a surface ID. Grass/dirt stay `surfaceMaterial`. One-sided meshes only.

NTSC USA only. Do not grow `sizeof(Player)`, `OKHeader`, or `ok_HeaderROM`. Do not invent RAM. IDO C. Tarmac is .NET Framework 4.8 WinForms. Library `src/OverKartLibrary/` must be **byte-identical** in OverKartDecomp, AmpedUpDecomp, and LibraryDecomp.

Tyler (user). Bug reports on this feature are go-ahead to implement; present the diff after. No commit unless asked. Require-approval rules still apply to unrelated drive-by edits.

## Locked design

| Item | Rule |
|---|---|
| Toggle | Per collision mesh, Tarmac checkbox **Local Gravity** |
| ROM | SEARCHLIST `Flag 0x0001` |
| Runtime face | `FaceStruct.Flag 0x0100` (`GRAVITY_FACE_FLAG`) |
| Up | Authored face normal. **One-sided.** If last position is behind the plane (`n·p_old + Sold < 0`), ignore the face. Never flip toward the kart. Never flip vs world +Y |
| Continuity | While already latched, if `newUp · prevUp < 0`, flip the new normal so Up does not pop 180° (winding glitch only) |
| Gravity | `−Up * car->Gravity` |
| Contact | Real `DistanceZX = planeDist − radius`. Positive = air. `≤ 0` = snap. **Never clamp positive to 0** |
| Steer | `Direction[1]` is a yaw **accumulator**, not world yaw. Persist Fwd in the tangent plane. Rodrigues around Up with `delta = LastHeading − heading` (matches stock fwd `(−sin, 0, cos)`). Do not negate when `up.y < 0` |
| Hop | `next += Jump * Up`. Do not add Jump only to world Y |
| Drift | Local `Slipang` from motion in (right, fwd). Do **not** force `Slipang = 0` |
| Hold | 8 ticks keep last Up if the face is missed. Do **not** blank a non-gravity ZX floor during hold (that falls through the track on exit) |
| Camera / sprite | Same Right / Up / Fwd. No world-Euler affine. No `MakeAlignMatrix(upX, upY, upZ, heading)` |

Course **Z** is start-line heading (angle 0 = +Z). Tyler misspoke “Y-positive/Y-negative”; he meant driving **with** vs **against** the start line. Opposite-Z felt worse because of one-way ZX tests and the MakeAlignMatrix X/Z swap — not because faces need two sides.

## Data contract (Tarmac → ROM → Face)

1. `OK64F3DObject.localGravity` bool. XML load default `"false"`, save with other object fields.
2. Designer: `LocalGravityBox` CheckBox on `groupBox6` at `(12, 99)`, text `"Local Gravity"`. Bind in `updateSMDisplay` when `CheckStop == false`. Handler `LocalGravityBox_CheckedChanged`.
3. `CompileSurfaceTable`: replace hardcoded flag 0 with `localGravity ? 1 : 0` (`Int16`, byteswapped like today).
4. Load in `render_courses.c` `SearchListFile`:

```c
SearchList3(section->Address, section->Status,
    (u16)section->Area | ((section->Flag & 0x0001) ? 0x0100 : 0));
```

`SearchList3` writes `Triangle->Flag = sectionId` then ORs FACING_* and slope bits. `0x0100` must survive. Do not use `0x200` (SEARCHLIST `0x4000`), `0x400` (CheckSlope vtx.flag==1), `0x800` (OoB), `0x1000` (shadow), or FACING bits.

Do not reuse GapJump vertex blue or Force Tumble vtx.flag.

Optional accepted side fix (not gravity): all surface objects sharing one preview color was a `CreateCollisionsNoHeader` empty shared `colorValues` bug — each object needs its own color.

## Library BSS

```c
#define GRAVITY_ALIGN_EPS   0.0001f
#define GRAVITY_MESH_FLAG   0x0001
#define GRAVITY_FACE_FLAG   0x0100
#define GRAVITY_HOLD_TICKS  8

typedef struct GravityStateEntry {
    s16 Active;
    s16 Hold;
    s16 LastHeading;
    u16 LastIndex;
    f32 Up[3];
    f32 Fwd[3];
} GravityStateEntry;

GravityStateEntry GravityState[8];
```

Clear on menu/fade (`StartingIndicator < 3 \|\| >= 6 \|\| FadingFlag[4]` in `AddGravityEdit`). Index = `car - &GamePlayers[0]`, clamp 0..7.

## Physics step

### 1. Find a gravity face (front only)

After `CheckBump2`, `UpdateGravityHit(bump, radius, px, py, pz, lastx, lasty, lastz)`.

3D barycentric test (`GravityTestFace`):

- Require `GRAVITY_FACE_FLAG`
- AABB padded by `pad`
- `oldDist = n·last + Sold`; if `oldDist < 0` **return 0** (backface)
- `planeDist = n·p + Sold`; reject if `|planeDist| > pad`
- Barycentric slack about ±0.25
- Keep authored `Sola/Solb/Solc` — **no toward-kart flip**
- `outDist = planeDist - radius`

Search order: `LastIndex`, `LastZX`, `LastXY`, `LastYZ`, then collision grid cells at new XZ, old XZ, and midpoint. `pad = 3*radius + |p−last|`, cap `8*radius`. Use `CollisionGridTable` / `CollisionTable` / `GRID_SIZE` (32), same cell math as `CheckBump2`.

Pick the smallest `outDist` (most in contact). Copy to ZX (`LastZX`, `FlagZX`, `DistanceZX`, `BumpZX`). Then `GravityLatch`. Recompute floor distance with Sold sign matching Up vs face (if continuity flipped Up). Clear gravity XY/YZ so they are not walls (`DistanceXY/YZ = 1`, `Flag = 0`).

If no hit: `GravityHoldOrRelease` (decrement Hold; at 0, `Direction[1] = Atan2t(−Fwd.x, Fwd.z)`, UpVector world Y, clear state). **Do not** zero `FlagZX`/`DistanceZX` on a non-gravity floor.

### 2. Latch

Normalize BumpZX → Up. If already Active and `Up · prevUp < 0`, flip new normal so Up does not pop 180° (winding glitch only).

First mount only:

- Tangent from `align[][2]`, project off Up
- Tangent from `Velocity`, project off Up
- If velocity tangent is usable **and** (align unused **or** `align·vel < 0`), seed Fwd from **velocity** (entering against start-line heading)
- Else seed from align
- `LastHeading = Direction[1]`; `Slipang = 0` on first mount only

`Active = 1`, `Hold = 8`, `LastIndex = LastZX`.

### 3. Gravity / speed / hop

`GravityFillGravity`: `g = −Up * car->Gravity`.

`AddGravityEdit`: after stock `AddGravity`, if Active **and not `D_JUMP`**, restore `Gravity1[Kart]` and `JumpFirstspeed = 1`. JumpSet wants Gravity 500 during hop — do not stomp it.

While Active: apply gravity XYZ; integrate Y with the **same divisor as XZ** (not `JumpFirstspeed`); skip `nextY -= 0.02`.

`GravityApplyHop`: `next += Jump * Up` (fallback `nextY += Jump` if inactive).

`GravityTangentialSpeed`: speed = length of velocity with Up component removed.

`GravityReverseDelta`: `−dot(Position−OldPosition, Fwd)`.

Stock `N_JUMP` overwrites gravity to world-down **before** the gravity fill — fill must run **after** that block so local gravity wins.

### 4. Align / steer

`GravityMakeAlignMatrix(dest, car, heading)`:

- Inactive: `MakeAlignMatrix(dest, 0, 1, 0, heading)`
- Project stored Fwd off Up
- If Fwd empty: seed align Z, then velocity, then `(0,1,0)` / `(1,0,0)` projected. **Never** `MakeAlignMatrix(upX, upY, upZ, heading)` (X/Z swapped; kills YZ / start-line loops)
- If `heading == Direction[1]` or `Direction[1]+0x8000`: `delta = LastHeading − heading`; Rodrigues around Up; `LastHeading = heading`
- Camera passes a different heading: **do not** rotate, **do not** write `LastHeading`
- `right = up × fwd`; write `dest` columns: 0 right, 1 up, 2 fwd; store Fwd

Rodrigues: `v' = v cosθ + (up×v) sinθ` with `θ = LastHeading − heading`.

### 5. Slip / walls / slope

`SetSlipAngle`: if Active, `GravitySetSlipAngle` then return.

Local slip: motion `(new−old)` projected off Up; `sx = motion·right`, `sz = motion·fwd`; `Slipang = Atan2t(sx, sz)` (×2 in the stock high-speed path), same Sterrangle smoothing/clamps as stock. Low-speed / no-steer path still uses `Sterrangle * 9`. Need `SterrCounter[]` (spawn_players.h via MainInclude).

`CheckWall`: skip `SetRolloverFall` and `AccelOff(18)` if Active.

`GravitySkipSlope`: true if Active — skip CheckSlope tumble.

`CheckMapBGZXHook`: if Active, `normal = −BumpZX`, `new += normal * DistanceZX`, `HitVelocity(normal, dist, vel, 1, 2)`, return. Else existing water / `CheckMapBGZX`.

`SpinKart` AccelOff(6) on XY/YZ: skip if Active.

### 6. Camera / sprite

`GravitySetCameraUp`: camera Up = state Up (else world Y).

`GravityFillKartAffine`: Mat4 rows right/up/fwd * scale, translation pos. Same layout as `Createaffine` identity (row0=X, row1=Y, row2=Z). `DrawMainkart`: if Active use this instead of `Createaffine` + `ScaleMatrix`.

`GravitySetSpriteYaw`: `relative = Atan2t(camToKart·right, camToKart·fwd)`; `AngleY[screen] = relative − Direction[1] − Slipang` so existing `AngleY + Direction[1] + Slipang` is the tangent-plane view. Call from `KartPosset` instead of world XZ `Atan2t` when Active.

`KartPosset` dir[] math otherwise unchanged.

## Vanilla wrappers (all three decomp trees)

| File | Change |
|---|---|
| `render_courses.c` | Flag 0x0001 → sectionId 0x0100 |
| `player_controller.c` LOD | `GravityIsActive` → `RunKart` not Simple |
| `RunKart` / `SpinKart` / result path | fill gravity, hop along Up, Y divisor, skip 0.02, SetUpVector, MakeAlignMatrix, SkipSlope, TangentialSpeed, reverse delta |
| `SetSlipAngle` | gravity branch |
| `CheckWall` | skip tumble / AccelOff |
| `KartPosset` | sprite yaw |
| `camera.c` DirectionCamera / Battle | MakeAlignMatrix + SetCameraUp. LibraryDecomp must include OverKartHooks.h |
| `render_player.c` DrawMainkart | FillKartAffine. OverKartDecomp: OverKart5Hooks.h; LibraryDecomp: OverKartHooks.h; AmpedUp: AmpedUpHooks.h |
| `SharedFunctions.c` | `UpdateGravityHit` after CheckBump2, pass last xyz |
| `CustomSurfaces.c` | `AddGravityEdit`, `CheckMapBGZXHook`, `CustomLavaSpinKart` |

Hop sites (apply `GravityApplyHop` when Active, else `nextY += Jump` and the 0.02 bias):

- `RunKart` (inside lakitu/broken/water guard)
- `SpinKart`
- Result / `RunKart` variant that already has `if (!GravityIsActive) nextY -= 0.02`

Do not bother with the Simple/Lakitu path that forces world Up — LOD already routes gravity karts to RunKart.

## Public API (`CustomSurfaces.h` + `OverKartHooks.h`)

```c
s32  GravityIsActive(Player* car);
void GravitySetUpVector(Player* car);
void GravityFillGravity(Player* car, f32* gx, f32* gy, f32* gz);
void GravityApplyHop(Player* car, f32* nextX, f32* nextY, f32* nextZ);
void GravitySetSlipAngle(Player* car, s8 playerIndex, f32 oldX, f32 oldZ, f32 newX, f32 newZ);
void GravityMakeAlignMatrix(Mat3 dest, Player* car, s16 heading);
f32  GravityTangentialSpeed(Player* car, Vec3f vel);
f32  GravityReverseDelta(Player* car);
s32  GravitySkipSlope(Player* car);
void GravityFillKartAffine(Mat4 dest, Player* car, Vec3f pos, f32 scale);
void GravitySetCameraUp(Player* car, Camera* camera);
void GravitySetSpriteYaw(Player* car, Camera* camera, s8 screenId);
void UpdateGravityHit(Bump* bump, f32 radius, f32 px, f32 py, f32 pz, f32 lastx, f32 lasty, f32 lastz);
```

## Do not bring back

| Failed idea | What happened |
|---|---|
| C-Loop / surface 232 / 0xE8 | Undone. World-Y heading, inverted steer, bad sprites |
| Clamp `DistanceZX > 0` to 0 | Fake grounded, hover, HitVelocity kills gravity |
| First-latch flip vs `(0,1,0)` | Ceiling / far side of loop → world-up → fall off |
| `Slipang = 0` while latched | Ice; drift never starts (`DriftReset`) |
| Hop on world Y | Does not leave a wall; `D_JUMP` cleared next frame |
| Blank non-gravity ZX during hold | Fall through the track when leaving the mesh. **Last accepted fix: delete that** |
| Toward-kart / two-sided test | Tyler: loop is one-sided; do not test backfaces |
| Rodrigues `heading − LastHeading` | Inverted steer vs stock |
| `MakeAlignMatrix(upX, upY, upZ, heading)` | Function wants (nZ, nY, nX). Breaks start-line Z loops |
| World `SinT/CosT(Direction[1])` every frame | Facing locked to world Y |
| Hemisphere lock / LoopViewYaw / billboard hacks | Rejected |

## Implementation order

1. Tarmac: `localGravity` XML + compile bit + checkbox + import-guide one-liner.
2. Library: state, TestFace/search/latch/hold, fill gravity, align, hop, slip, affine, sprite yaw, `UpdateGravityHit` in `CustomCheckBump2`, `CheckMapBGZXHook` / `AddGravityEdit` / `CustomLavaSpinKart` branches.
3. Copy `CustomSurfaces.c/.h`, `OverKartHooks.h`, `SharedFunctions.c` to all three Library trees. Verify hashes.
4. Vanilla wrappers in OverKartDecomp, AmpedUpDecomp, LibraryDecomp.
5. Present diff. Tyler smokes in-game.

## Smoke

- Sit on a gravity slope: settle, no hover, no tumble, no speed dump from pitch
- Steer both ways; sprite facing follows stick
- Hop and drift on the surface
- Drive off onto normal ground: land, do **not** fall through
- Same slope both course-Z headings (start-line and opposite)
- Stock courses unchanged
- Loops at speed may still collapse; extreme slopes are the success bar

## Files

**Tarmac64:** `Tarmac64 Library/TM64_Geometry.cs`, `Tarmac64 Retail/Main.cs`, `Main.Designer.cs`, `docs/import-guide.md` (if present)

**Library (identical ×3):** `src/OverKartLibrary/CustomCourses/CustomSurfaces.c`, `.h`, `OverKartHooks.h`, `SharedFunctions.c`

**Vanilla each decomp:** `src/racing/render_courses.c`, `src/player_controller.c`, `src/camera.c`, `src/render_player.c`

## Style

- IDO C: decls at top of block, no C99 for-loop decls
- Match surrounding code; no `#pragma once` conversions, no Library cleanup
- Propose C and ASM together only if a new ROM hook is required; this feature is C + existing JALs
- After Library edits, copy to the other two trees in the same effort
