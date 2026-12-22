<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `mw.py` 0.2.10, printed from the tool's own help.

| command | what it does |
|---|---|
| [`scan`](#scan) | identify engine, runtime, anti-cheat and loaders |
| [`backup`](#backup) | copy saves/game files with a hash manifest |
| [`restore`](#restore) | restore a backup, or --verify only |
| [`proof`](#proof) | did the loader log the mod? |
| [`publish-prep`](#publish-prep) | write a Workshop VDF or Thunderstore manifest |
| [`gmod-sprite-npc`](#gmod-sprite-npc) | Garry's Mod: build a DrGBase sprite-nextbot addon from frame folders |
| [`source-align`](#source-align) | Source maps: do props slope the same way as the clips under them? |

## scan

Identify engine, runtime, anti-cheat and loaders

<details><summary>Usage and options</summary>

```text
usage: mw.py scan [-h] [--json] install

positional arguments:
  install

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## backup

Copy saves/game files with a hash manifest

<details><summary>Usage and options</summary>

```text
usage: mw.py backup [-h] [--build BUILD] out paths [paths ...]

positional arguments:
  out
  paths

options:
  -h, --help     show this help message and exit
  --build BUILD  game build id (Steam buildid) to record
```

</details>

## restore

Restore a backup, or --verify only

<details><summary>Usage and options</summary>

```text
usage: mw.py restore [-h] [--verify] backup

positional arguments:
  backup

options:
  -h, --help  show this help message and exit
  --verify
```

</details>

## proof

Did the loader log the mod?

<details><summary>Usage and options</summary>

```text
usage: mw.py proof [-h] --mod MOD [--log LOG] install

positional arguments:
  install

options:
  -h, --help  show this help message and exit
  --mod MOD
  --log LOG
```

</details>

## publish-prep

Write a Workshop VDF or Thunderstore manifest

<details><summary>Usage and options</summary>

```text
usage: mw.py publish-prep [-h] [--appid APPID] [--item ITEM] [--preview PREVIEW]
                          [--visibility VISIBILITY] [--title TITLE] [--description DESCRIPTION]
                          [--changenote CHANGENOTE] [--version VERSION] [--url URL] [--dep DEPS]
                          {workshop,thunderstore} folder

positional arguments:
  {workshop,thunderstore}
  folder

options:
  -h, --help            show this help message and exit
  --appid APPID
  --item ITEM
  --preview PREVIEW
  --visibility VISIBILITY
  --title TITLE
  --description DESCRIPTION
  --changenote CHANGENOTE
  --version VERSION
  --url URL
  --dep DEPS
```

</details>

## gmod-sprite-npc

Garry's Mod: build a DrGBase sprite-nextbot addon from frame folders

<details><summary>Usage and options</summary>

```text
usage: mw.py gmod-sprite-npc [-h] [--clean] spec out

positional arguments:
  spec        JSON: addon, title, category, fps, npcs[{class, name, frames, health, speed, damage,
              ...}]
  out         addon folder to write (garrysmod/addons/<name> to test locally)

options:
  -h, --help  show this help message and exit
  --clean     delete the addon folder first
```

</details>

## source-align

Source maps: do props slope the same way as the clips under them?

<details><summary>Usage and options</summary>

```text
usage: mw.py source-align [-h] --models MODELS [--clip CLIP] vmf

positional arguments:
  vmf

options:
  -h, --help       show this help message and exit
  --models MODELS  folder holding models/... with compiled .vvd files (repeatable)
  --clip CLIP      regex for the walkable proxy brush material
```

</details>
