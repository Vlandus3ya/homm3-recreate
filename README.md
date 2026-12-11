# Heroes of Might and Magic III: Recreate

**Heroes III: Recreate** is a modification project for the original **Heroes of Might and Magic III: Complete Edition**. It is intended to extend the classic game while preserving its original retro presentation, interface, and gameplay identity.

The project is developed and tracked in this GitHub repository. It is **not** a standalone remake, a replacement game engine, or a VCMI-based project.

> **Development status: ACTIVE — DEVELOPMENT HAS RESUMED.** The project direction is now an add-on/mod for the original Heroes III: Complete Edition. Work will focus on a clean, documented mod structure and compatibility with the original game installation.

## Project direction

### Original Heroes III: Complete Edition mod

- The original Heroes III: Complete Edition installation is the base game.
- Recreate adds or changes content through a mod package and compatible modding mechanisms.
- The classic interface, visual style, and core gameplay should remain recognizable.
- The project does not use VCMI as an engine, runtime, editor, or required dependency.
- HD Mod and Horn of the Abyss are treated as separate optional components unless a specific compatibility requirement is established and tested.

The exact mod-loading and scripting approach must be verified against the user's target Complete Edition build before implementation depends on it. Do not assume that a VCMI format or API is compatible with the original game.

### Compatibility policy

The first target is the original Windows release of Heroes III: Complete Edition. Before adding executable patches, scripts, or binary-specific files, record the exact game executable/version and test against a backed-up copy of the game.

Compatibility with other distributions, HD Mod, or HotA must be documented separately and tested rather than assumed.

## Current repository state

The repository contains early Windows utilities and build infrastructure from a previous prototype direction. They are not yet a working Recreate mod.

- **Launcher (`h3r.exe`)** — an early Windows utility. Its current implementation contains legacy VCMI runtime references and must be redesigned or retired for the Complete Edition mod workflow.
- **Modding Studio** — an early native Windows front end. Its current implementation delegates some operations to the VCMI Map Editor and is not currently a usable editor for this mod.
- **Open Resources** — an initial specification for project-owned resources, not a completed mod resource pack.
- **Build and installer workflows** — inherited workflows need review so they package only Recreate-owned files and do not require VCMI.

These legacy components should be preserved until their replacement or removal is deliberate and reviewed.

## Initial development milestones

1. **Identify the target game build** — record the exact Complete Edition executable/version and installation layout.
2. **Audit modding options** — verify which data formats, scripting systems, and loading methods work with that exact build.
3. **Create a minimal mod package** — include only original Recreate metadata and a harmless test change.
4. **Validate installation and removal** — make installation reversible and avoid overwriting original game files.
5. **Add Recreate content** — implement features incrementally, with compatibility notes and tests.

## Original game content and licensing

Heroes III is third-party intellectual property. The repository must not redistribute proprietary game files or content without permission.

- Do not commit or package original game executables, data archives, graphics, music, sounds, maps, campaigns, or installer files.
- Do not copy or trace proprietary Heroes III or HotA artwork, audio, maps, or other protected content into Recreate.
- Keep user-owned game files outside the public repository; local tools may refer to a user's existing installation without copying its contents into Git.
- Recreate-created materials must have documented authorship and licensing.
- Review third-party licenses and attribution before publishing any release.

## Planned platform

- Windows, initially targeting the original game's supported environment.
- The mod must preserve the classic Heroes III presentation.
- Any helper utilities should be optional and must not require VCMI.

## Development environment

The repository currently includes a CMake-based Windows utilities project. Its existing build commands build those utilities only; they do **not** build or install a playable Recreate mod.

```powershell
cmake -S . -B build-win32 -A Win32
cmake --build build-win32 --config Release
cmake -S . -B build-x64 -A x64
cmake --build build-x64 --config Release
```

## Intro credits

1. **Vladislav Sanko (Vlandus3ya)** — Creator and Beta Tester.
2. **ChatGPT (GPT-6)** — Coding assistance.
