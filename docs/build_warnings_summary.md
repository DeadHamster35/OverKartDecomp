# OverKartDecomp build warnings summary

- **Run:** 2026-12-08 18:58:35–18:58:46 ET (incremental; no clean; 0 files recompiled, relink only)
- **Command:** `make -j DEBUG=0 AVOID_UB=1 COMPARE=0 OVERKART_BUILD=0 VERSION=us`
- **Compiler:** IDO (GCC runs only as the syntax-only CC_CHECK)
- **Result:** PASS (MAKE_EXIT:0)
- **ROM:** build/us/OverKart_V8.z64 (16,777,216 bytes)
- **ROM SHA1:** 4c905cf1df2399a5f4dab47d00ecad518ab9168a (previous: eddd5d1d69a69d0b82d533055d0d7632473e1b02, 2026-12-02 01:50 ET)

## What changed

- mk64.ld (uncommitted) now links `guLookAtRef.o`, fixing the 18:40 ET `undefined reference to 'guLookAtReflect'` link failure.

## Counts

- Compile errors: 0
- Undefined references / multiple definitions: 0
- New warnings this run: 0 (nothing recompiled; the 18:40 ET run's 73 GCC check and 35 IDO warnings still apply to those files, listed below)

## Previous run (2026-12-08 18:40 ET, FAIL at link)
- **Run:** 2026-12-08 18:40:17–18:40:45 ET (no clean; 75 files compiled)
- **Command:** `make -j DEBUG=0 AVOID_UB=1 COMPARE=0 OVERKART_BUILD=0 VERSION=us`
- **Compiler:** IDO (GCC runs only as the syntax-only CC_CHECK)
- **Result:** FAIL (MAKE_EXIT:2) at link (`Makefile:836: build/us/mk64.us.elf`)
- **ROM:** not produced; build/us/OverKart_V8.z64 on disk is still the 2026-12-02 01:50 ET build (SHA1 eddd5d1d69a69d0b82d533055d0d7632473e1b02)

### Error

- `src/racing/skybox_and_splitscreen.c:24: undefined reference to 'guLookAtReflect'` (in `LoadViewportLookAt`).
- `guLookAtReflect` is defined in `src/os/guLookAtRef.c:107` and `build/us/src/os/guLookAtRef.o` compiles, but `mk64.ld` never lists `guLookAtRef.o` (only `guLookAtF.o` at lines 215 and 383), so the object isn't linked.
- The call came in with commit a12c867 "Torch Added" (2026-12-08 03:26 ET), which changed skybox_and_splitscreen.c and guLookAtRef.c.
- Likely fix (Tyler to apply): add `BUILD_DIR/src/os/guLookAtRef.o(.text*);` after line 215 and `BUILD_DIR/src/os/guLookAtRef.o(.rodata*);` after line 383 of mk64.ld.

### Counts

- Compile errors: 0
- Undefined references: 1 (guLookAtReflect)
- GCC check warnings (unique): 73
- IDO cfe warnings: 35 (mostly 835 nonportable character in OKMenu.c/OverKart.c, plus 568/613/624/625/709)

### GCC check warnings
- build/us/src/cpu_vehicles_camera_path.jp.c:2834:9: warning: unused variable 'stackPadding0' [-Wunused-variable]
- build/us/src/cpu_vehicles_camera_path.jp.c:2835:9: warning: unused variable 'stackPadding1' [-Wunused-variable]
- build/us/src/cpu_vehicles_camera_path.jp.c:2839:9: warning: unused variable 'stackPadding2' [-Wunused-variable]
- build/us/src/cpu_vehicles_camera_path.jp.c:2840:9: warning: unused variable 'stackPadding3' [-Wunused-variable]
- build/us/src/cpu_vehicles_camera_path.jp.c:2851:9: warning: unused variable 'stackPadding8' [-Wunused-variable]
- build/us/src/cpu_vehicles_camera_path.jp.c:962:10: warning: unused variable 'var_a0_3' [-Wunused-variable]
- build/us/src/cpu_vehicles_camera_path.jp.c:969:10: warning: unused variable 'var_v1' [-Wunused-variable]
- src/actors/green_shell/update.inc.c:186:37: warning: left-hand operand of comma expression has no effect [-Wunused-value]
- src/audio/external.c:1911:13: warning: the address of 'D_800E9EC4' will always evaluate as 'true' [-Waddress]
- src/audio/external.c:341:67: warning: argument 3 of type 'f32 *' {aka 'float *'} declared as a pointer [-Warray-parameter=]
- src/audio/external.c:883:25: warning: cast to pointer from integer of different size [-Wint-to-pointer-cast]
- src/audio/external.c:900:5: warning: statement with no effect [-Wunused-value]
- src/code_80086E70.c:1284:18: warning: comparison is always true due to limited range of data type [-Wtype-limits]
- src/code_80086E70.c:1300:18: warning: comparison is always true due to limited range of data type [-Wtype-limits]
- src/code_80086E70.c:1315:18: warning: comparison is always true due to limited range of data type [-Wtype-limits]
- src/cpu_vehicles_camera_path/bomb_kart.inc.c:218:31: warning: comparison is always false due to limited range of data type [-Wtype-limits]
- src/cpu_vehicles_camera_path/cpu_speed_control.inc.c:129:34: warning: unused parameter 'targetSpeed' [-Wunused-parameter]
- src/math_util_2.c:345:12: warning: function returns address of local variable [-Wreturn-local-addr]
- src/math_util_2.c:354:12: warning: function returns address of local variable [-Wreturn-local-addr]
- src/math_util_2.c:363:12: warning: function returns address of local variable [-Wreturn-local-addr]
- src/math_util_2.c:461:18: warning: comparison is always true due to limited range of data type [-Wtype-limits]
- src/menus.c:491:25: warning: left-hand operand of comma expression has no effect [-Wunused-value]
- src/OverKart5/Gametypes/CTF.c:98:65: warning: unused parameter 'BattleBaseF3D' [-Wunused-parameter]
- src/OverKart5/Gametypes/Soccer.c:82:42: warning: unused parameter 'BattleBaseF3D' [-Wunused-parameter]
- src/OverKart5/OKMenu.c:1314:30: warning: comparison of integer expressions of different signedness: 'short int' and 'Uint' {aka 'unsigned int'} [-Wsign-compare]
- src/OverKart5/OKMenu.c:1450:29: warning: unused parameter 'StatsMode' [-Wunused-parameter]
- src/OverKart5/OKMenu.c:1662:36: warning: unused parameter 'pad' [-Wunused-parameter]
- src/OverKart5/OKMenu.c:1662:51: warning: unused parameter 'newbutton' [-Wunused-parameter]
- src/OverKart5/OKMenu.c:1735:30: warning: comparison of integer expressions of different signedness: 'int' and 'Uint' {aka 'unsigned int'} [-Wsign-compare]
- src/OverKart5/OKMenu.c:411:101: warning: comparison of integer expressions of different signedness: 'char' and 'Uint' {aka 'unsigned int'} [-Wsign-compare]
- src/OverKart5/OKMenu.c:439:40: warning: comparison of integer expressions of different signedness: 'int' and 'Uint' {aka 'unsigned int'} [-Wsign-compare]
- src/OverKart5/OKMenu.c:477:40: warning: comparison of integer expressions of different signedness: 'int' and 'Uint' {aka 'unsigned int'} [-Wsign-compare]
- src/OverKart5/OKMenu.c:497:40: warning: comparison of integer expressions of different signedness: 'int' and 'Uint' {aka 'unsigned int'} [-Wsign-compare]
- src/OverKart5/OKMenu.c:561:66: warning: comparison of integer expressions of different signedness: 'int' and 'Uint' {aka 'unsigned int'} [-Wsign-compare]
- src/OverKart5/OKMenu.c:581:66: warning: comparison of integer expressions of different signedness: 'int' and 'Uint' {aka 'unsigned int'} [-Wsign-compare]
- src/OverKart5/OverKart.c:1277:39: warning: comparison of integer expressions of different signedness: 'int' and 'Uint' {aka 'unsigned int'} [-Wsign-compare]
- src/OverKart5/OverKartObjectHandler.c:304:26: warning: unused parameter 'Car' [-Wunused-parameter]
- src/OverKart5/OverKartObjectHandler.c:95:36: warning: unused parameter 'HitType' [-Wunused-parameter]
- src/OverKartLibrary/CustomCourses/CustomLevels.c:1127:58: warning: unused parameter 'Code' [-Wunused-parameter]
- src/OverKartLibrary/CustomCourses/CustomLevels.c:1151:58: warning: unused parameter 'Code' [-Wunused-parameter]
- src/OverKartLibrary/CustomCourses/CustomLevels.c:1194:60: warning: unused parameter 'Code' [-Wunused-parameter]
- src/OverKartLibrary/CustomCourses/CustomLevels.c:1228:28: warning: unused parameter 'ramaddress' [-Wunused-parameter]
- src/OverKartLibrary/CustomCourses/CustomSurfaces.c:1187:46: warning: unused parameter 'Camera' [-Wunused-parameter]
- src/OverKartLibrary/CustomCourses/CustomSurfaces.c:722:29: warning: unused parameter 'Null' [-Wunused-parameter]
- src/OverKartLibrary/CustomCourses/CustomSurfaces.c:802:56: warning: unused parameter 'pos_F' [-Wunused-parameter]
- src/OverKartLibrary/CustomObjects/ObjectHandler.c:13:38: warning: unused parameter 'Kno' [-Wunused-parameter]
- src/OverKartLibrary/CustomObjects/ObjectHandler.c:21:39: warning: unused parameter 'Kno' [-Wunused-parameter]
- src/OverKartLibrary/CustomObjects/ObjectHandler.c:28:36: warning: unused parameter 'Kno' [-Wunused-parameter]
- src/OverKartLibrary/CustomObjects/ObjectHandler.c:36:37: warning: unused parameter 'Kno' [-Wunused-parameter]
- src/OverKartLibrary/CustomObjects/ObjectHandler.c:43:34: warning: unused parameter 'Kno' [-Wunused-parameter]
- src/OverKartLibrary/CustomObjects/ObjectHandler.c:49:42: warning: unused parameter 'Kno' [-Wunused-parameter]
- src/OverKartLibrary/CustomObjects/ObjectHandler.c:5:47: warning: unused parameter 'Kno' [-Wunused-parameter]
- src/OverKartLibrary/CustomObjects/ObjectHandler.c:56:42: warning: unused parameter 'Kno' [-Wunused-parameter]
- src/OverKartLibrary/CustomObjects/OKAnime.c:112:40: warning: unused parameter 'Scale' [-Wunused-parameter]
- src/OverKartLibrary/Gametypes/GameTypesGeneric.c:165:27: warning: unused parameter 'LocalCamera' [-Wunused-parameter]
- src/OverKartLibrary/Gametypes/GameTypesGeneric.c:182:28: warning: unused parameter 'LocalCamera' [-Wunused-parameter]
- src/OverKartLibrary/MarioKart3D.c:424:42: warning: unused parameter 'Distance' [-Wunused-parameter]
- src/OverKartLibrary/MarioKart3D.c:477:21: warning: unused parameter 'Distance' [-Wunused-parameter]
- src/OverKartLibrary/MarioKartObjects.c:14:78: warning: unused parameter 'localVelocity' [-Wunused-parameter]
- src/OverKartLibrary/Player/MarioKartStats.c:322:22: warning: unused parameter 'Mode' [-Wunused-parameter]
- src/OverKartLibrary/Player/Pathfinding.c:201:120: warning: unused parameter 'MarkerCounts' [-Wunused-parameter]
- src/OverKartLibrary/Player/Pathfinding.c:201:83: warning: unused parameter 'TargetY' [-Wunused-parameter]
- src/OverKartLibrary/Player/Pathfinding.c:247:103: warning: unused parameter 'MarkerCounts' [-Wunused-parameter]
- src/OverKartLibrary/Player/Pathfinding.c:313:53: warning: unused parameter 'FirstMarkerDistance' [-Wunused-parameter]
- src/OverKartLibrary/Player/Pathfinding.c:731:38: warning: unused parameter 'TargetPlayer' [-Wunused-parameter]
- src/OverKartLibrary/Player/Pathfinding.c:767:39: warning: unused parameter 'TargetPosition' [-Wunused-parameter]
- src/OverKartLibrary/SharedFunctions.c:389:52: warning: unused parameter 'v_buff' [-Wunused-parameter]
- src/player_controller.c:757:38: warning: comparison is always true due to limited range of data type [-Wtype-limits]
- src/racing/actors_extended.c:849:18: warning: left-hand operand of comma expression has no effect [-Wunused-value]
- src/render_objects.c:2948:13: warning: unused variable 'Dummy' [-Wunused-variable]
- src/replays.c:514:26: warning: comparison of integer expressions of different signedness: 'u32' {aka 'unsigned int'} and 'int' [-Wsign-compare]
- src/update_objects.c:7813:31: warning: passing argument 2 of 'KwanmInitCI8' from incompatible pointer type [-Wincompatible-pointer-types]
- src/update_objects.c:7814:25: warning: passing argument 3 of 'KwanmInitCI8' from incompatible pointer type [-Wincompatible-pointer-types]

### Previous summary (2026-12-02 01:50 ET)

- **Run:** 2026-12-02 01:50:02–01:50:28 ET (incremental; no clean)
- **Command:** `make -j DEBUG=0 AVOID_UB=1 COMPARE=0 OVERKART_BUILD=0 VERSION=us`
- **Compiler:** IDO (GCC runs only as the syntax-only CC_CHECK)
- **Result:** PASS (MAKE_EXIT:0)
- **ROM:** build/us/OverKart_V8.z64 (16,777,216 bytes)
- **ROM SHA1:** eddd5d1d69a69d0b82d533055d0d7632473e1b02 (previous: fec96459676c6f17c23428f76535fd7fc0a3ae1d, 2026-12-02 00:39 ET)

### Recompiled

- src/OverKartLibrary/CustomCourses/CustomLevels.c
- src/OverKart5/OverKartDefaults.c

### Counts

- GCC check warnings: 4 (all -Wunused-parameter, CustomLevels.c)
- Compile errors: 0
- Undefined references / multiple definitions: 0

### Warnings

- src/OverKartLibrary/CustomCourses/CustomLevels.c:1127:58: unused parameter 'Code' (DecodeSP1TriangleOK)
- src/OverKartLibrary/CustomCourses/CustomLevels.c:1151:58: unused parameter 'Code' (DecodeSP2TriangleOK)
- src/OverKartLibrary/CustomCourses/CustomLevels.c:1194:60: unused parameter 'Code' (DecodeSP1QuadrangleOK)
- src/OverKartLibrary/CustomCourses/CustomLevels.c:1228:28: unused parameter 'ramaddress' (DecodeVertex2OK)

### Prior run

- 2026-12-02 00:33:06–00:39:53 ET: full build, PASS, 416 objects, 0 warnings, SHA1 fec96459676c6f17c23428f76535fd7fc0a3ae1d.
### Earlier attempt this session

- 2026-12-02 00:26:36–00:29:08 ET: FAIL (MAKE_EXIT:2) in `data/overkart/ok_rom_assets.s:27`: `Error: file not found: assets/OverKartLibrary/NewFont.MIO0`. The file was gitignored by `/assets/**/*.mio0` and so missing from the fresh tree. Fixed by copying the identical tracked `assets/OverKart5/NewFont.MIO0` (SHA1 50056B58…) into `assets/OverKartLibrary/`, and `.gitignore` now un-ignores `*.MIO0`/`*.mio0` under `assets/OverKartLibrary` and `assets/OverKart5` (staged, not committed). Log: `docs\_build_overkart_fail1.log`.

### Setup notes (2026-12-01/02)

- Toolchain: `tools\mingw64` from coco875 mk64-tools v0.0.8 `mips-tools-chain-windows.zip`.
- Torch: HarbourMasters/torch at c9c21627, built in `tools/torch/cmake-build-release`; local patch in `src/factories/mk64/CourseMetadata.cpp` accepts the `distance_limmit_ptr` YAML key (falls back to `D_800DCBB4`).
- `make assets -j VERSION=us`: PASS.
