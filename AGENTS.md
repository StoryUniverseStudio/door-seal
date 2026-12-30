# Door seal: notes for AI agents

One adjustable soft door seal for Blender, for fridges, freezers and cabinets. `README.md` explains it to people. This file covers what you need to use or change it.

## Files

| File | What it is |
|---|---|
| `Door seal.blend` | One adjustable object |
| `Door seal - *.blend` | The ready-made ones, as plain meshes |
| `source/door_seal.py` | The node group. **This is the master** |
| `source/build.py` | The ready-made list, and rebuilds every `.blend` here |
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

- **Ready-made objects:** `Seal 430 x 600`, `Seal 560 x 1100`.
- **Origin:** the middle of the opening. The back of the seal is at Y = 0, and it stands out towards +Y by Thickness.
- **Material slots:** `Rubber`. **UVs:** `UVMap`, in metres. **Attributes:** `wear` and `cavity`, on points, 0 to 1.
- Units are metres.

## Known traps

- **Objects in the shared files sit in a row,** so set the location after appending.
- **It doesn't squash by itself.** Make Thickness a little less than the gap it fills.
- **Background is a plain frame,** with no pleat.

## Change it

1. Edit `source/door_seal.py`, or `READY_MADE` in `source/build.py`. New settings go last.
2. Run `blender -b --factory-startup --python-exit-code 1 -P source/build.py`. It stops if any surface has gaps.
3. Render a corner close up, new and with full Waviness.
4. Keep object names, setting names and origins the same, because other models depend on them. If one has to change, make it a new major version.

## Rules for changes

- Keep everything CC0. Only add textures or models that are CC0 themselves, and link each one in the readme.
- Say in the readme that AI was used, and name the model.
- Don't put personal details, private project names or folder paths in any file. Blender writes your folder path into every `.blend` it saves, so search the uncompressed file for it before committing.
- Keep each file under 100 MB, which is GitHub's limit.
- Add a line to **Versions** in the readme, change `version` in `asset.json`, and tag the release to match.
- Keep the rest of `asset.json` true. After a rebuild, set each dependency to the version you built with. If you add or remove a texture, change `sources`.
