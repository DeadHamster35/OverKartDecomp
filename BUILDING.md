# Building OverKart

Follow these steps in order. Windows only.

## Words you'll see

- **ROM**: the game file. Yours must be **Mario Kart 64 (USA)** in `.z64` format.
- **Assets**: the game's graphics, sounds and course data. They are not included here. You copy them out of your own ROM (step 7).
- **Toolchain**: the programs that build the game. You download it once (step 3).
- **Terminal**: the text window where you type commands (PowerShell or Command Prompt).

## What you need

- [Git for Windows](https://git-scm.com/download/win)
- An internet connection (the first build downloads a few things)
- A Mario Kart 64 (USA) ROM

## Steps

**1. Download the project.** Open a terminal and run:

```
cd C:\
git clone https://github.com/DeadHamster35/OverKartDecomp.git
cd OverKartDecomp
```

Use a short folder path with no spaces.

**2. Stop Windows Defender from blocking the build.** Open **Windows Security** > **Virus & threat protection** > **Manage settings** > **Exclusions** > **Add an exclusion** > **Folder**, and pick the `OverKartDecomp` folder.

**3. Get the toolchain.** Download `mips-tools-chain-windows.zip` from [mk64-tools v0.0.8](https://github.com/coco875/mk64-tools/releases/tag/v0.0.8). Unzip it and put the `mingw64` folder inside the `tools` folder. You should now have `tools\mingw64\w64devkit.exe`.

**4. Add your ROM.** Copy your ROM into the `OverKartDecomp` folder and rename it to exactly:

```
baserom.us.z64
```

**5. Open the build window.** In your terminal, inside the `OverKartDecomp` folder, run:

```
tools\mingw64\w64devkit.exe
```

The prompt changes. Do steps 6, 7 and 8 in this window. Typing `make` in a normal terminal will not work.

**6. Build the tools (first time only).**

```
make -C tools -j
```

This can take 20 minutes or more. Let it finish. If it shows an error, stop and fix that first.

**7. Extract assets (first time only).**

```
make assets -j
```

**8. Build the game.**

```
make -j
```

Your ROM is at:

```
build\us\OverKart_V8.z64
```

## Next time

Open the build window (step 5) and run `make -j`. You do not need to build the tools or extract assets again.

## Problems

- **"make is not recognized"**: you are in a normal terminal. Do step 5 first.
- **Asset extraction fails right away**: your ROM is missing, misnamed, or not the USA version. Redo step 4.
- **Build stops with a weird error on the first run**: check that the Defender exclusion (step 2) is set and you are online, then run the same command again.