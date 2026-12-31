# Tube holder: notes for AI agents

An adjustable plastic socket for the end of a fluorescent tube, for Blender. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Tube holder.blend", link=False) as (src, dst):
    dst.objects = ["Tube holder"]
piece = dst.objects[0]
bpy.context.scene.collection.objects.link(piece)

modifier = piece.modifiers["Tube holder"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Height"]).value = 0.02405
getattr(modifier.properties.inputs, ids["Turned"]).value = 1.5708
piece.update_tag()
```

## What to rely on

- **Origin:** in the middle of the base. The flat face of the tube cap touches X = 0, and the pins go into +X.
- **Hanging down from a light:** at the +X end, turn it 180° round X. At the other end, turn it 180° round Y.
- **Material slots:** `Body`, `Turning part`, `Contacts`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- **Faces:** about 2,000 at Hero, 740 at Standard and 90 at Background.
- Units are metres.

## Known traps

- **Give the tube the same pin spacing.**
- **Turn the tube with it.** Both have a **Turned** setting, and both start with the pins level.
- **Background has no slot.**

## Change it

The script is `tube-holder/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Check several widths for gaps, because the slot is cut.
