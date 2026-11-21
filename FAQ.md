## Does it work with online games?

It stops at anti-cheat and refuses online multiplayer cheats. Mods go through the game's official route, offline or single player.

## Does it upload my mod?

No. `publish-prep` writes the file and prints the next command (`steamcmd ... +workshop_build_item`, or `tcli build` then `tcli publish`). The upload needs the owner's account and go-ahead.

## Why does proof say not-seen when the build succeeded?

A build is not a load. `not-seen` means no log line names the mod. Check the loader version and the plugin folder, and run the game again after installing.

## Known issues fixed in 0.1.1

1. `publish-prep workshop` without `--visibility` wrote `"visibility" "None"` into the VDF. Since 0.1.1 it defaults to `2` (private).
2. `proof` matched the mod name as a substring, so `--mod Missing` returned `errored` from another mod's `MissingMethodException`. Since 0.1.1 the name must match a whole identifier.

## Behaviour to know

1.
3. The Workshop VDF is written next to the content folder, not inside it.
