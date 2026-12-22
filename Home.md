modwright is an agent plugin for modding PC games safely and proving the mod works. It has one skill, `modwright`, and one standard-library Python script, `mw.py`, with five commands.

A mod counts as done only when a loader log line names it and the owner has seen it work in game.

## What it does

- Finds the engine and runtime of an install (Unity Mono or IL2CPP, Unreal, Godot, GameMaker, Ren'Py, RPG Maker MV/MZ, Source, Bethesda Creation, XNA/FNA/MonoGame) and recommends a loader.
- Stops at anti-cheat: Easy Anti-Cheat, BattlEye, Riot Vanguard, XIGNCODE3, nProtect GameGuard, PunkBuster, EQU8, miHoYo protect.
- Backs up saves and the files a mod will touch with SHA-256 hashes, then verifies or restores them.
- Reads the loader log (BepInEx, MelonLoader, Unity Mod Manager, UE4SS) to say whether the mod loaded.
- Writes a Steam Workshop VDF or a Thunderstore `manifest.json`. It never uploads.

It is not for Minecraft (minewright), Roblox (roblox-agent) or MADNESS Project Nexus (madnesswright).

## Pages

- [Getting started](Getting-Started): install, first scan.
- [Commands](Commands): every `mw.py` command and option.
- [Command list](Command-List): every command of `mw.py` 0.2.10 with its options, from the tool's own help.
- [How detection works](How-Detection-Works): engine, runtime, anti-cheat and loader markers.
- [Exit codes and errors](Exit-Codes-And-Errors)
- [Recipes](Recipes): the full modding workflow.
- [FAQ](FAQ), including the 0.1.0 issues fixed in 0.1.1.
- [Versions and upgrading](Versions-And-Upgrading)
- [Development](Development)
