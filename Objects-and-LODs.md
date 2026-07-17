# Objects and LODs

A **Visual ▸ Object** is the standard static mesh — walls, props, furniture, car bodies. This page also covers the settings shared by most visual types: rendering/logic flags, user properties, and **LOD (Level of Detail)** creation.

## Setting up a standard object

1. Select a Mesh object.
2. In **Object Properties ▸ 4DS Object Properties** set **Frame Type** to `Visual` and **Visual Type** to `Object`.
3. Assign an LS3D material — see [[Materials]].

The panel then shows these blocks:

<img align="right" width="300" src="https://raw.githubusercontent.com/Richard01CZ/Mafia4Blender_4ds/main/images/object_panel.png" alt="The 4DS Object Properties panel">

| Block | Purpose |
|---|---|
| **Rendering Flags** | Per-object render behavior (hide mesh, no shading…) — see [[Flags Reference]] |
| **Logic Flags** | Decal Z-bias, dynamic shadows, projections, fog… — see [[Flags Reference]] |
| **Node Culling Flags** | Enabled / cast shadow / hierarchy — see [[Flags Reference]] |
| **Level Of Detail** | The LOD **Fade Distance** for this mesh (see below) |
| **User Props** | Free-text string stored with the frame (used by game scripts/tools) |

<br clear="all">

## LOD Creation

LODs let the engine swap a mesh for cheaper versions at a distance. To create LOD models, follow these rules:

### 1. Follow hierarchy

- LOD meshes need to be a **child of the parent full-detail mesh**.

### 2. Name correctly

- Each LOD must be named after the full-detail mesh, followed by the suffix `_lod<index>`:
  `zadek` → `zadek_lod1` → `zadek_lod2`
- The **higher** the LOD index, the **lower resolution** the mesh should be.
- Up to **9 LOD levels** (`_lod1` … `_lod9`) are supported.
- The order of LOD objects in the Outliner doesn't matter — only the names do.

> [!WARNING]
> The name match is **exact and case-sensitive**. The base name must match the parent mesh perfectly and the suffix must be lowercase `_lod1`, `_lod2`, … — a mesh named `zadek_LOD1` will **not** be detected as a LOD and would be exported as a separate object.

<img width="385" height="83" alt="LOD_outliner" src="https://github.com/user-attachments/assets/84431012-69d5-49c3-bcc2-2599026cf0b2" />

### 3. Set the LOD Fade Distance

Select each LOD (and the full-detail mesh) and set **4DS Object Properties ▸ Level Of Detail ▸ Fade Distance**:

- Distances go from the **lowest** value on the full-detail mesh up to the **highest** value on the last-but-one LOD.
- The **lowest-quality LOD** (e.g. `zadek_lod2`) **MUST have Fade Distance = 0** — otherwise the whole model will not be visible in the engine.
- A mesh with **no LODs** should also keep its value at **0**.

<img width="397" height="60" alt="LOD_Settings" src="https://github.com/user-attachments/assets/a63f609c-222f-4f71-b5ab-35c509d490ee" />

### How LODs are exported

- Any mesh whose name contains `_lod` is treated as a LOD level and is **not** exported as its own frame — it is embedded into its base mesh's frame.
- The exporter finds LODs **by name** across the scene (`<BaseName>_lod1` … `_lod9`) and writes them into the base object in index order.
- Skinned meshes ([[Armatures and Skinning]]) and morphing meshes ([[Morph Animations]]) export their skin/morph data **per LOD** as well — LOD meshes of a Single Mesh need bone weights too.

## User Properties

Most frame types expose a **User Props** text field. This free-form string is stored in the 4DS file with the frame and is used by the game and editing tools for extra parameters. It is preserved on import/export — if you don't know what a value means, leave it as it is.
