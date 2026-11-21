## Does it work with online games?

It stops at anti-cheat and refuses online multiplayer cheats. Mods go through the game's official route, offline or single player.

## Does it upload my mod?

No. `publish-prep` writes the file and prints the next command (`steamcmd ... +workshop_build_item`, or `tcli build` then `tcli publish`). The upload needs the owner's account and go-ahead.

## Why does proof say not-seen when the build succeeded?

A build is not a load. `not-seen` means no log line names the mod. Check the loader version and the plugin folder, and run the game again after installing.

## Known issues in 0.1.0

Found while verifying this wiki; not fixed in 0.1.0.

1. `publish-prep workshop` without `--visibility` writes `"visibility" "None"` into the VDF, where the skill says private (`2`) is the default. Pass `--visibility 2`.
2. `proof` matches the mod name as a case-insensitive substring in error lines. On the `farm` fixture, `--mod Missing` returns `errored` because another mod's error line contains `MissingMethodException`. Read `error_lines` before trusting an `errored` verdict.
3. The Workshop VDF is written next to the content folder, not inside it.
