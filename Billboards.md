# Billboards

A **billboard** is a mesh that rotates itself to always face the camera — classic uses are trees, lamps, glows and distant props.

- Blender object: **Mesh**
- Frame Type: `Visual`, Visual Type: `Billboard`
- Viewport color: 🟢 dark green

## Billboard settings

*4DS Object Properties ▸ Billboard Settings*:

| Setting | Meaning |
|---|---|
| **Rotation Mode** | `All axes` — the object always fully faces the camera. `Single axis` — the object only spins around one axis (e.g. a tree that rotates around its trunk but doesn't tilt). |
| **Rotation Axis** | Shown for *Single axis* mode: `X`, `Y` or `Z` — the **Blender** axis to rotate around. `Z` (Blender up) is the usual choice for standing objects; the add-on converts it to Mafia's up axis automatically. |

Billboards also expose the standard *Rendering*, *Logic* and *Culling* flag blocks, the *LOD* fade distance and *User Props* — see [[Flags Reference]] and [[Objects and LODs]].

## Tips

- Model the billboard facing the **front** at rest; the engine handles the rotation at runtime.
- Materials with [[Materials|alpha transparency]] (color key or alpha texture) are typical for billboard foliage and glows.
