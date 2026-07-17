# Dummies and Targets

Two helper frame types built from Blender **Empties**.

## Dummies

A **Dummy** is an invisible helper box — the game uses dummies as mount points, engine positions, seat positions, collision helpers and script anchors (door handles, exhaust positions, etc.).

- Blender object: **Empty** with **Cube** display type (`Object Data Properties ▸ Empty ▸ Display As ▸ Cube`).
- Frame Type: `Dummy` (the only choice for a Cube empty).
- Viewport color: 🔵 blue.

### The dummy's box

A dummy stores an axis-aligned bounding box:

- **Imported** dummies keep their original box dimensions (stored as `bbox_min` / `bbox_max` custom properties on the object).
- **New** dummies export a cube derived from the Empty's **display size** (Size `s` → box from `(-s,-s,-s)` to `(s,s,s)`).

### Settings

Dummies expose only the shared **Node Culling Flags** and **User Props** blocks — see [[Flags Reference]].

> [!NOTE]
> Known issue: dummies on **vehicles** may be displayed at slightly incorrect positions in Blender. The exported data is unaffected.

## Targets

A **Target** is a point that other frames (usually joints) look at — e.g. eye-look targets for characters.

- Blender object: **Empty** with **Plain Axes** display type.
- Frame Type: `Target` (the only choice for a Plain Axes empty).
- Viewport color: 🟢 green.

### Target settings

| Setting | Meaning |
|---|---|
| **Flags** | Target frame flags (16-bit value, default `1`) |
| **Targeted Objects** | The list of objects/bones linked to this target |

### Linking objects to a target

Type a name into the field under the list and press **Add**:

- **Object**: enter the object's name, e.g. `wheel_front`.
- **Bone**: use the syntax **`armature:bone`**, e.g. `myrig:head`.

Each linked object/bone automatically receives a **Track To constraint** (named `LS3D_Track_<target>`, tracking +Y with +Z up) so it visually follows the target in Blender. Removing a list entry removes its constraint again.

On export the links are written as frame references; a link that can't be resolved (deleted or renamed object) is skipped with a warning.
