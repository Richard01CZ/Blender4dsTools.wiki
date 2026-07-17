# Troubleshooting

Every import/export ends with the **LS3D Log** popup showing error/warning counts and suggested fixes. The full messages (object names, vertex indices) are in the system console: **`Window ▸ Toggle System Console`**.

An export with **any error writes no file** — fix all listed errors and export again.

## General gotchas

| Symptom | Cause / fix |
|---|---|
| Objects missing from the exported model | The exporter always exports the **whole scene** — but meshes whose name contains `_lod` are embedded as LOD levels, and portal/viewbox children are embedded in their parents. Check naming. |
| Model invisible in-game | The **lowest-quality LOD must have Fade Distance = 0** (also for meshes without LODs) — see [[Objects and LODs]]. Also check the **Enabled** culling flag. |
| LODs exported as separate objects | LOD names are **case-sensitive**: `name_lod1` works, `name_LOD1` does not — see [[Objects and LODs]]. |
| Textures missing after import | Set the **Path to Textures** preference to your `maps` folder — see [[Installation and Setup]]. |
| Textures wrong in-game after export | The **image datablock name** is what gets written (uppercased). Name images exactly like the texture file, e.g. `TAXI01.BMP` — see [[Materials]]. |
| *"Unsupported 4DS version"* on import | Only **version 29** (Mafia 1) files are supported; HD2/Chameleon files cannot be imported. |
| *"Not a valid 4DS file"* | The file header is wrong — the file is corrupt or not a 4DS model. |

## Export errors by category

### File-level

| Error | Fix |
|---|---|
| Only one SingleMesh/SingleMorph allowed per 4DS file | Remove or reparent the extra skinned meshes |
| Only one Armature allowed per 4DS file | Remove the extra armatures |

### Armature / blend bone ([[Armatures and Skinning]])

| Error | Fix |
|---|---|
| No SINGLEMESH/SINGLEMORPH parented to the armature | Parent the skinned mesh to the armature (`Ctrl+P ▸ Object`) |
| Only one skinned mesh allowed per armature | Remove/reparent the extras |
| Multiple blend bones | Unmark the extras — exactly one blend bone per armature |
| Blend bone must have the same name as the skinned mesh | Rename the bone or the mesh so they match |
| *(warning)* No blend bone | Mark a root-level bone as blend bone in the Joint panel |

### Skin weights ([[Armatures and Skinning]])

| Error | Fix |
|---|---|
| Vertex has more than 2 bone influences | Limit to 2 bones per vertex, or enable **More than 2 Bone Influences** auto-fix in preferences |
| Vertex weighted to non-parent-child bones | Re-weight to a direct parent–child bone pair, or enable **Non-Parent-Child Weights** auto-fix |
| Bone weights exceed 1.0 / two-bone weights must sum to 1.0 | `Weight Paint ▸ Weights ▸ Normalize All` |
| *(warning)* Bone weights sum to zero | Give the vertex a non-zero weight |

### Single Mesh / Single Morph

| Error | Fix |
|---|---|
| Singlemesh has shape keys | Change visual type to **Single Morph**, or delete the shape keys |
| Singlemorph has no shape keys | Add morph targets, or change visual type to **Single Mesh** |
| No mesh data / no vertices | Add geometry or delete the empty object |
| Not parented to an armature | Select mesh, then armature, `Ctrl+P ▸ Object` |
| No bone weights assigned | Weight-paint the mesh, or use a non-skinned visual type |

### Morphs ([[Morph Animations]])

| Error | Fix |
|---|---|
| No morph groups on a Morph/Single Morph visual | Add groups+targets in the *4DS Morph Groups* panel, or change the visual type |
| Shape key names in groups don't match actual shape keys | Remove stale entries / fix names in the morph groups |

### Sectors & portals ([[Sectors and Portals]])

| Error | Fix |
|---|---|
| Sector is not a CLOSED mesh | Close all holes — every edge must join exactly 2 faces |
| Sector is not a volume | The mesh needs at least 4 faces |
| Sector is NOT convex | Split into convex pieces or simplify (Convex Hull helps) |
| *(warning)* Sector faces oriented OUTWARD | Flip normals — sectors need **inward**-facing faces |
| Portal has too few vertices | Portals need at least 3 vertices |
| Portal exceeds 8 vertex limit | Simplify the portal shape |
| Portal is degenerate | The vertices are collinear — reshape it |
| Portal is not planar | Flatten all vertices onto one plane |

### Occluders ([[Occluders]])

| Error | Fix |
|---|---|
| Occluder is not a CLOSED mesh | Close all holes |
| Occluder is NOT convex | Use a convex shape (Convex Hull) |
| *(warning)* Occluder faces oriented INWARD | Recalculate normals **outside** |

### Mirrors ([[Mirrors]])

| Error | Fix |
|---|---|
| Mirror must be a MESH / visual type must be VISUAL_MIRROR | Check object type and visual type |
| Mirror mesh has no geometry | Add geometry |
| Must have exactly ONE `*_viewbox` child | Add a Cube-display Empty named `<mirror>_viewbox` as a direct child |
| Multiple viewboxes | Delete the extras |
| Viewbox must be an EMPTY / use CUBE display / be a direct child / have no children | Fix the viewbox object accordingly |
| Mirror has invalid face normals | Recalculate normals; the face must point along local +Y |
| *(warnings)* face should point +Y / +X not perpendicular / +Z not up | Rotate the mesh in Edit Mode so the local axes match — see [[Mirrors]] |

### Targets ([[Dummies and Targets]])

| Warning | Meaning |
|---|---|
| Target link has no frame ID / unresolved — skipped | The linked object or bone no longer exists (renamed/deleted); re-add the link |

## Still stuck?

Open the system console **before** running the export — the `[LS3D]` log lines pinpoint the exact object and vertex for every message, and each import/export prints a full stage-by-stage trace.
