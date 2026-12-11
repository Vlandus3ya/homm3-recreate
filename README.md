# Heroes of Might and Magic III: Recreate

**Heroes of Might and Magic III: Recreate** is a Windows-focused project to recreate the classic, retro-style Heroes III experience through an independent implementation. The goal is to preserve the original game's presentation and feel rather than modernize it or replace its identity with another engine.

The planned Windows targets are separate **Win32 (32-bit)** and **x64 (64-bit)** builds. Linux is not an initial target.

> **Development status: ACTIVE — DEVELOPMENT HAS RESUMED.** Work on Heroes III: Recreate has resumed. The project is continuing toward an independent implementation that preserves the classic retro style and does not use VCMI. Public distribution remains subject to review of third-party licensing and attribution requirements.

## Project direction

### Independent implementation — no VCMI

Recreate is **not based on VCMI and will not use VCMI as its game engine or editor foundation**. The project is intended to have its own implementation and preserve the classic Heroes III retro form.

The repository may still contain older VCMI-related code, references, submodule configuration, or build scripts from an earlier direction. Those are legacy remnants, not dependencies or part of the agreed target architecture. They must not be treated as the foundation of future Recreate development.

The long-term goal is to implement the game systems independently. The current repository does **not** yet contain a complete, playable standalone Heroes III engine; the independent engine and its systems remain development work.

### Original game content and licensing

The project aims to recreate the classic experience, but no permission to redistribute Ubisoft-owned Heroes III materials has been confirmed.

Until the necessary permissions are confirmed:

- Do not include or publicly distribute proprietary Heroes III assets, music, sounds, maps, campaigns, or executable tools.
- Do not publish builds that bundle those materials.
- Keep existing source code, branches, and project history preserved.
- Any future release plan must be reviewed for third-party licensing and attribution requirements.

Original Recreate-owned resources may be created separately. They must not copy or trace proprietary Heroes III artwork, audio, maps, or other protected materials.

## Current repository state

The current codebase contains early Windows utilities and build infrastructure inherited in part from the previous VCMI-oriented prototype. These files are not evidence that the independent game engine is implemented.

- **Launcher (`h3r.exe`)** — an early Windows launcher/diagnostic utility. Its current implementation still contains legacy VCMI runtime references and must be adapted before it can serve the independent engine.
- **Modding Studio** — an early native Windows front end. Its current implementation still delegates some work to the VCMI Map Editor; this is legacy behavior and is not the intended Recreate editor architecture.
- **Open Resources** — an initial specification for creating original project-owned game resources. It is a plan/scaffold, not a complete playable resource pack.
- **Build and installer workflows** — existing workflows may still refer to the old VCMI-based prototype. They need to be revised as the independent architecture is implemented.

## Planned platform targets

- Windows Win32 (32-bit).
- Windows x64 (64-bit).
- Classic, retro-style presentation inspired by the original Heroes III.
- An independently developed game implementation, tools, and resource pipeline.

## Build on Windows

The current CMake project requires Visual Studio 2022 with the Desktop development with C++ workload, CMake 3.20+, and Windows SDK.

The existing build commands are:

```powershell
cmake -S . -B build-win32 -A Win32
cmake --build build-win32 --config Release
cmake -S . -B build-x64 -A x64
cmake --build build-x64 --config Release
```

These commands build the repository's current utilities; they do not produce a complete playable Recreate game.

## Intro credits

1. **Vladislav Sanko (Vlandus3ya)** — Creator and Beta Tester.
2. **ChatGPT (GPT-6)** — Coding assistance.
