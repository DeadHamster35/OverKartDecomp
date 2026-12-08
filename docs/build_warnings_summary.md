# OverKartDecomp build warnings summary

- **Run:** 2026-12-02 01:50:02–01:50:28 ET (incremental; no clean)
- **Command:** `make -j DEBUG=0 AVOID_UB=1 COMPARE=0 OVERKART_BUILD=0 VERSION=us`
- **Compiler:** IDO (GCC runs only as the syntax-only CC_CHECK)
- **Result:** PASS (MAKE_EXIT:0)
- **ROM:** build/us/OverKart_V8.z64 (16,777,216 bytes)
- **ROM SHA1:** eddd5d1d69a69d0b82d533055d0d7632473e1b02 (previous: fec96459676c6f17c23428f76535fd7fc0a3ae1d, 2026-12-02 00:39 ET)

## Recompiled

- src/OverKartLibrary/CustomCourses/CustomLevels.c
- src/OverKart5/OverKartDefaults.c

## Counts

- GCC check warnings: 4 (all -Wunused-parameter, CustomLevels.c)
- Compile errors: 0
- Undefined references / multiple definitions: 0

## Warnings

- src/OverKartLibrary/CustomCourses/CustomLevels.c:1127:58: unused parameter 'Code' (DecodeSP1TriangleOK)
- src/OverKartLibrary/CustomCourses/CustomLevels.c:1151:58: unused parameter 'Code' (DecodeSP2TriangleOK)
- src/OverKartLibrary/CustomCourses/CustomLevels.c:1194:60: unused parameter 'Code' (DecodeSP1QuadrangleOK)
- src/OverKartLibrary/CustomCourses/CustomLevels.c:1228:28: unused parameter 'ramaddress' (DecodeVertex2OK)

## Prior run

- 2026-12-02 00:33:06–00:39:53 ET: full build, PASS, 416 objects, 0 warnings, SHA1 fec96459676c6f17c23428f76535fd7fc0a3ae1d.
## Earlier attempt this session

- 2026-12-02 00:26:36–00:29:08 ET: FAIL (MAKE_EXIT:2) in `data/overkart/ok_rom_assets.s:27`: `Error: file not found: assets/OverKartLibrary/NewFont.MIO0`. The file was gitignored by `/assets/**/*.mio0` and so missing from the fresh tree. Fixed by copying the identical tracked `assets/OverKart5/NewFont.MIO0` (SHA1 50056B58…) into `assets/OverKartLibrary/`, and `.gitignore` now un-ignores `*.MIO0`/`*.mio0` under `assets/OverKartLibrary` and `assets/OverKart5` (staged, not committed). Log: `Code\_build_overkart_fail1.log`.

## Setup notes (2026-12-01/02)

- Toolchain: `tools\mingw64` from coco875 mk64-tools v0.0.8 `mips-tools-chain-windows.zip`.
- Torch: HarbourMasters/torch at c9c21627, built in `tools/torch/cmake-build-release`; local patch in `src/factories/mk64/CourseMetadata.cpp` accepts the `distance_limmit_ptr` YAML key (falls back to `D_800DCBB4`).
- `make assets -j VERSION=us`: PASS.