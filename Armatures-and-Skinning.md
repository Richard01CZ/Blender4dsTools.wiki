# Armatures and Skinning

Skinned (boned) models — characters, hands, animated props — use the **Single Mesh** or **Single Morph** visual types together with an **Armature** (frame type *Joint*).

| Visual type | Use when |
|---|---|
| **Single Mesh** | The mesh is deformed by bones only |
| **Single Morph** | The mesh is deformed by bones **and** has morph targets (shape keys) — see [[Morph Animations]] |

> [!IMPORTANT]
> A 4DS file may contain **exactly one armature** and **exactly one skinned mesh**. More of either aborts the export.

## Setting up a skinned mesh

1. Create the mesh and the **Armature**.
2. **Parent the mesh to the armature**: select the mesh, then shift-select the armature, press `Ctrl+P ▸ Object`. (Plain *Object* parenting — the add-on validates the parent relationship; an Armature modifier pointing at the armature also works for weight validation, but the mesh must be parented to the armature.)
3. Set the mesh's **Frame Type** to `Visual` and **Visual Type** to `Single Mesh` (or `Single Morph`).
4. Weight-paint the mesh — vertex group names must match bone names.
5. Mark one root bone as the **blend bone** (see below) and name it **exactly like the mesh**.

## The blend bone

In the 4DS format, every root bone is a child of the skinned mesh's own frame, and vertices can be weighted to that mesh frame directly (they "blend with identity"). To make this work with Blender's armature modifier, the add-on represents the mesh frame as a special bone — the **blend bone**.

- On **import**, the blend bone is created automatically.
- When building a rig **from scratch**, create a root-level bone and mark it yourself:

**To mark a blend bone:** enter **Pose Mode**, select the bone, open **Object Properties ▸ 4DS Object Properties** and click **Set as Blend**. Click again to unmark.

Rules enforced at export:

| Rule | On violation |
|---|---|
| Exactly **one** blend bone per armature | No blend bone → warning; multiple → export error |
| The blend bone must be a **root-level** bone (no parent) | Marking is refused |
| The blend bone must have **no children** | Marking is refused |
| The blend bone's name must **equal the skinned mesh's name** | Export error |

The blend bone is *not* exported as a joint — it represents the mesh frame itself. Vertices weighted to it (or left unweighted) follow the mesh frame.

## Weight rules

The LS3D engine has strict skinning limits. The exporter validates every vertex:

| Rule | Details |
|---|---|
| **Max 2 bone influences per vertex** | More than 2 → export error, or auto-fix if enabled in [[Installation and Setup|preferences]] (keeps the 2 strongest, re-normalizes) |
| **2-bone vertices must use a direct parent–child bone pair** | Otherwise → export error, or auto-fix (keeps the stronger bone at weight 1.0) |
| **Weights must sum to exactly 1.0** | Over 1.0, or a 2-bone vertex not summing to 1.0 → export error. Use **Weight Paint ▸ Weights ▸ Normalize All** |
| **Unweighted vertices** | Silently assigned to the mesh frame (blend bone) — this is valid |

## Joint properties

Bones carry their own 4DS properties. Enter **Pose Mode**, select a bone and open **Object Properties ▸ 4DS Object Properties**:

| Property | Meaning |
|---|---|
| **Blend Bone** toggle | Marks/unmarks this bone as the blend bone |
| **Joint Scale (X/Y/Z)** | The joint's scale as stored in the 4DS file. **Use this instead of scaling the bone** — Blender bone scale is not exported. Added automatically to every pose bone. |
| **Node Culling Flags** | Same flag set as objects — see [[Flags Reference]] |
| **User Props** | Free-text string stored with the joint |

> [!NOTE]
> In Object Mode the panel just shows a hint — bone properties are only editable in **Pose Mode**.

## Good to know

- **Bone order** in the exported file is a fixed alphabetical depth-first traversal, and the skinned mesh frame is automatically written directly before its joints — you don't need to order anything manually.
- **Export uses the rest pose.** Any pose or animation on the armature is temporarily disabled during export and restored afterwards, so an animated scene exports correctly.
- LOD meshes of a skinned mesh (`name_lod1`, …) need bone weights too — skin data is written per LOD ([[Objects and LODs]]).
- Vertex validation errors name the exact vertex index in the system console, e.g. `'body', vertex 152: 3 bone influences (max 2 allowed)`.
