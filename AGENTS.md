# Door seal: notes for AI agents

One adjustable soft door seal for Blender, for fridges, freezers and cabinets. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Door seal.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Door seal.blend", link=False) as (src, dst):
    dst.objects = ["Door seal"]
seal = dst.objects[0]
bpy.context.scene.collection.objects.link(seal)

modifier = seal.modifiers["Door seal"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Width"]).value = 0.5
getattr(modifier.properties.inputs, ids["Waviness"]).value = 0.6
seal.update_tag()
```

## What to rely on

- **Origin:** the middle of the opening. The back of the seal is at Y = 0, and it stands out towards +Y by Thickness.
- **Material slots:** `Rubber`. **UVs:** `UVMap`, in metres. **Attributes:** `wear` and `cavity`, on points, 0 to 1.
- Units are metres.

## Known traps

- **It doesn't squash by itself.** Make Thickness a little less than the gap it fills.
- **Background is a plain frame,** with no pleat.

## Change it

The script is `door-seal/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render a corner close up, new and with full Waviness, at all three detail levels.
