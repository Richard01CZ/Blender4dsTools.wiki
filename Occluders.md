# Occluders

An **occluder** is an invisible convex volume that blocks visibility — anything fully hidden behind it is skipped by the renderer. Use them inside solid geometry (buildings, terrain walls) to improve performance.

In the viewport, occluders display as **orange wireframes**.

## Creating an occluder

1. Model a simple convex mesh that fills the solid, view-blocking shape.
2. Set **Frame Type** to `Occluder` in *4DS Object Properties*.

Occluders have **no editable settings** of their own — only the shared *Node Culling Flags* and *User Props* blocks ([[Flags Reference]]).

## Geometry rules (validated at export)

| Rule | Notes |
|---|---|
| Must be a **closed** mesh | No open edges / holes |
| Must be **convex** | Concave occluders abort the export — use several convex ones instead |
| Normals should face **outward** | Inward-facing normals export with a warning (opposite of sectors!) |

> [!TIP]
> `Edit Mode ▸ Mesh ▸ Normals ▸ Recalculate Outside` gives correct outward normals. For a quick convex shape, use `Mesh ▸ Convex Hull` on a rough selection.

## Tips

- Keep occluders in their **own Blender collection** — it keeps the scene organized and makes them easy to hide while modeling.
- Keep them as low-poly as possible; they are pure math for the engine, not visuals.
- An occluder should sit slightly **inside** the visible geometry that hides it, so it never pokes through walls.
