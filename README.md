# Door seal

One adjustable soft door seal for Blender, for fridges, freezers and cabinets.

![A grey door seal, showing the pleat that lets it squash](images/preview.jpg)

- **Modelled, not painted on:** a foot, a soft pleat and a flat face, with mitred corners
- **Old or new:** seals can be straight, or wavy with age
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Door seal.blend`, or append the **Door seal** object to your scene. Select it and change the settings in its **Door seal** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Rubber** goes with the soft plastics in [Plastic](https://github.com/StoryUniverseStudio/plastic).

It stands upright. The origin is in the middle, where the back of the seal touches the door. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Width, Height | Over the outside |
| Seal width | How wide the strip is |
| Thickness | How far it stands out from the door |
| Waviness | Old seals lose their shape |
| Dirt | In the pleat, for materials that show dirt |
| Seed | Slightly different wear for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Rubber | The material |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "seal-430-x-600:Hero"
```

| Object | Size |
|---|---|
| Seal 430 x 600 | For a small fridge |
| Seal 560 x 1100 | For a taller one |

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

The section is an estimate, from general knowledge of magnetic fridge seals. It's made to go with [Mini fridge](https://github.com/StoryUniverseStudio/mini-fridge).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Plastic](https://github.com/StoryUniverseStudio/plastic).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
