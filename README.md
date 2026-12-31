# Tube holder

An adjustable plastic socket for the end of a fluorescent tube, for Blender.

![Three white plastic sockets, with their slots and round turning parts showing](images/preview.jpg)

- **It works like a real one:** the round part turns, to line its slot up and let the tube out
- **Metal contacts** inside the slot
- **Fits any tube:** set its height, width and pin spacing
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Tube holder.blend`, or append the **Tube holder** object to your scene. Select it and change the settings in its **Tube holder** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Body** and **Turning part** go with [Plastic](https://github.com/StoryUniverseStudio/plastic), and **Contacts** with [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

It stands on its origin. The tube goes on its -X side, touching X = 0. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Height | From the surface it stands on to the middle of the tube |
| Width | Side to side |
| Thickness | Front to back |
| Pin spacing, Pin width | The same as on the tube |
| Turned | 0 holds the tube, and 90° lets it out |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Body, Turning part, Contacts | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "tube-holder-t8:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Tube holder T8 | 13 × 24 × 32 mm | For 1 inch tubes |
| Tube holder T12 | 13 × 24 × 38 mm | For 1.5 inch tubes |
| Tube holder T5 | 13 × 18 × 24 mm | For 5/8 inch tubes |

## Where the design comes from

It goes with [Fluorescent tube](https://github.com/StoryUniverseStudio/fluorescent-tube). Its own sizes are estimates, because we found no full drawing. For comparison, a tall [Leviton socket](https://1000bulbs.com/product/5314/SOCK-L13357U.html) is 52 mm high, including the part that slides out of sight.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Plastic](https://github.com/StoryUniverseStudio/plastic) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.1:** at Background, flat faces now look flat, instead of catching the light as if they were curved. Hero and Standard are the same as before
- **1.0.0:** first version
