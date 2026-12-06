New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. The plugin, as in [Install](#install-the-plugin) below. Nothing else is needed.

Stuck? See [Troubleshooting](Troubleshooting).

## Requirements

- Claude Code, to use the skill.
- Python 3.9 or later for `mw.py`. It uses the standard library only.

## Install the plugin

From the repository's `main` branch (after 0.1.0 the repository carries `.claude-plugin/marketplace.json`), in Claude Code:

<!-- outputs: skip (Claude Code slash commands) -->
<!-- snippets: skip (Claude Code slash commands) -->
```text
/plugin marketplace add m4bwav/modwright
/plugin install modwright@modwright
```

The 0.1.0 tag has no `marketplace.json`, so at that tag clone the repository and copy `skills/modwright` into a plugin of your own.

## First scan

Ask Claude "mod this game", or run the script yourself on the game's install folder. On the repository's `farm` test fixture (a fake Unity Mono game with BepInEx 5), run from `evals/fixtures`:

```sh
python ../../skills/modwright/scripts/mw.py scan farm
```

```text
engine: Unity
runtime: Mono
anticheat: []
loaders_installed: ['BepInEx 5']
recommended_loader: BepInEx 5 (or MelonLoader)
loader_logs: ['BepInEx/LogOutput.log']
notes: []
```

Next: [Commands](Commands) or the [Recipes](Recipes) workflow.
