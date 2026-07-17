# Morph Animations

Morph animation deforms a mesh by blending between stored vertex positions (Blender **shape keys**). In 4DS it is used for facial animation, cloth, water and similar effects.

| Visual type | Use when |
|---|---|
| **Morph** | Morph targets only, no skeleton |
| **Single Morph** | Morph targets **plus** bone skinning — see [[Armatures and Skinning]] |

## The 4DS Morph Groups panel

When a mesh's visual type is **Morph** or **Single Morph**, a panel appears in **Object Data Properties ▸ 4DS Morph Groups**.

The 4DS format organizes morphs into **groups** (called *regions* in the file — e.g. "mouth", "eyes") that each contain a list of **morph targets**:

- **Top list — Morph Groups**: one entry per region. Add/remove with the `+` / `−` buttons and rename by double-clicking.
- **Bottom list — Targets**: the shape keys belonging to the active group.
  - The target at **index 0 acts as the group's basis** (rest position) — it's labeled *Basis* in the list.
  - Every other target shows its **value slider** and a checkbox for multi-selection.

### Target buttons

| Button | Action |
|---|---|
| `+` | Add an **existing shape key** to the group (a picker dialog lists unassigned keys) |
| `−` | Remove the selected/checked targets **from the group only** — the shape key itself is not deleted |
| `▲` / `▼` | Move the target up/down (also reorders the underlying shape keys) |
| **Transfer** (copy icon) | Copy morphs from other objects — see below |
| **Apply as Basis** (checkmark icon) | Make the active target the new basis: all other keys are shifted so the mesh's rest shape becomes this target's shape |

> [!NOTE]
> Shape keys are always forced to **Relative** mode by the panel.

## Transferring morphs between objects

**Transfer Morph** copies the *active* shape key from every other selected object onto the active object:

1. On each source object, select the shape key you want to copy (in its shape key list).
2. Select the source object(s), then **shift-select the destination object** (making it active).
3. Press the **Transfer** button in the Morph Groups panel.

Requirements and safety checks:

- Source and destination must have **identical topology** (same vertex count *and* layout). A vertex-count match with different topology is detected and rejected.
- The Basis key cannot be transferred.
- Corrupted morph data (NaN/infinite coordinates) is rejected.
- Transferred keys are appended to the active morph group; failures are reported per object.

## How morphs are exported

You normally don't need to know this, but it explains a few warnings:

- The number of **targets per group** is padded to the largest group in the mesh — smaller groups repeat their basis for the missing slots.
- Regions must be **disjoint** in the file (the engine applies them sequentially and the last writer wins). If the same vertex moves in several groups, the exporter automatically assigns it to the group where it moves the **most**; no data is lost, but keep regions cleanly separated for predictable results.
- Vertex movements below a tiny noise floor (far smaller than any intentional movement) are ignored.
- Morph data is exported **per LOD**: a LOD mesh needs its own shape keys (with the same names) to morph in-game.

## Common errors

| Message | Fix |
|---|---|
| *Morph/Single Morph visual has no morph groups* | Add at least one group with targets in the 4DS Morph Groups panel, or change the visual type |
| *Shape key '…' in a morph group not found* | A group references a deleted/renamed shape key — remove the stale entry or fix the name |
| *Singlemorph has no shape keys* | A Single Morph must have morph targets — add them or switch to Single Mesh |
| *Singlemesh has shape keys* | A Single Mesh must **not** have morph targets — switch it to Single Morph or delete the keys |
