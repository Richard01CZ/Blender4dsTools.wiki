# Importing and Exporting

## Importing a `.4ds` file

`File ▸ Import ▸ 4DS Mafia Model File (.4ds)`

Only **4DS version 29** (Mafia: The City of Lost Heaven) files can be imported. HD2 (v41) and Chameleon (v42) files are rejected with an *"Unsupported 4DS version"* error.

### What the importer does

1. **Materials** — every material in the file is recreated with its full set of LS3D properties (colors, flags, textures) and an automatically generated shader node tree for viewport preview. Textures are loaded from the [[Installation and Setup|Path to Textures]] preference (case-insensitive filename match).
2. **Frames** — every frame becomes a Blender object: meshes, empties (dummies, targets, lens flares), sectors, portals, occluders. LOD levels are created as separate `…_lod1`, `…_lod2` mesh objects.
3. **Armature** — if the file contains joints, a single armature is built, including the special **blend bone** (see [[Armatures and Skinning]]), and skin weights are applied to the mesh.
4. **Hierarchy** — parent/child relationships are restored, including objects parented to bones.
5. **Target links** — Target frames get their linked objects restored (with *Track To* constraints).
6. **Animated object count** — read from the end of the file into the scene's **Animated Objects** setting.
7. **Viewport display** — every object is color-coded by its frame/visual type (see [[Frame Types]]).

When the import finishes (or fails), the **LS3D Log** popup summarizes errors and warnings — full details are printed to the system console (`Window ▸ Toggle System Console`).

## Exporting a `.4ds` file

`File ▸ Export ▸ 4DS Mafia Model File (.4ds)`

> [!IMPORTANT]
> The exporter always exports the **entire scene**, not just the selection. Every Mesh, Empty and Armature object in the current scene becomes part of the file. Objects you don't want in the model must be removed from the scene (or moved to another scene).

### What the exporter does

1. **Validation** — every object is checked against the rules of its frame/visual type *before* anything is written. If any error is found, the export **aborts** and nothing is saved. The LS3D Log popup lists the error count and **suggested fixes**; full messages are in the system console. See [[Troubleshooting]] for the complete list.
2. **Rest pose** — armatures are temporarily forced into their **rest position** and all object-level animation is disabled while exporting, because the 4DS file stores rest-pose transforms. Your scene is restored afterwards.
3. **Materials** — all used materials are collected, de-duplicated and written in a stable order (see [[Materials]] for how material IDs work).
4. **Frames** — objects are written parents-first, children sorted by name. A skinned mesh is automatically placed directly before its armature's joints, as the engine requires.
5. **Animated object count** — the scene's **Animated Objects** value is written as the last byte of the file.

### Rules enforced at export

- Only **one armature** and **one skinned mesh** (Single Mesh / Single Morph) per file.
- Sector, portal, occluder and mirror geometry must satisfy their shape rules ([[Sectors and Portals]], [[Occluders]], [[Mirrors]]).
- Skin weights must follow the engine's limits, unless the auto-fix preferences are on ([[Armatures and Skinning]]).
- Object names are written in the **Windows-1250** encoding and truncated at **255 characters**.
- Blender's Z-up coordinates are converted to Mafia's Y-up automatically — you never need to rotate your model.

## Animated objects and `.5ds` files

The **Animated Objects** setting (shown at the top of the *4DS Object Properties* panel, under **Model Settings**) is a number from 0–255 stored in the `.4ds` file.

When it is non-zero, the LS3D engine looks for a **`.5ds` animation file with the same name** as the `.4ds` model and uses it to animate that many objects. Set it to the number of animated objects your model's animation uses; leave it at 0 for static models.

## The LS3D Log

Every import and export ends with the **LS3D Log** popup:

- **Errors** — problems that stopped the operation (export aborts on the first validation pass with errors).
- **Warnings** — non-fatal issues; the file was still written/read but may need attention.
- **Suggested fixes** — one-line hints for the most common problems.

The popup only shows counts and hints. The **full details** — which object, which vertex, which flag — are printed to the console: `Window ▸ Toggle System Console`.
