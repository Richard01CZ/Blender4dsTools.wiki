# Lens Flares

A **lens flare** (glow) renders a camera-facing glow sprite — street lamps, car headlights, the sun.

- Blender object: **Empty** with **Sphere** display type
- Frame Type: `Visual`, Visual Type: `Lens Flare`
- Viewport: small 🟡 pale-yellow sphere

## Creating a lens flare

1. Add an **Empty** and set `Object Data Properties ▸ Empty ▸ Display As ▸ Sphere`.
2. In *4DS Object Properties*, set **Frame Type** to `Visual` — the only visual type offered for a sphere empty is **Lens Flare**.
3. Position the empty where the glow should appear (e.g. inside the lamp head).

## Lens flare settings

*4DS Object Properties ▸ Lens Flare*:

| Setting | Meaning |
|---|---|
| **Screen Position** | Screen-space offset of the glow (Mafia lens-flare position value) |
| **Material** | The [[Materials|LS3D material]] used for the glow sprite — typically an additive material with a glow texture |

> [!IMPORTANT]
> Assign a material — a lens flare without a valid material can crash the engine. The assigned material is automatically included in the exported material table even though the empty has no material slots.

The exported flare contains a single glow entry (position + material), which matches how Mafia's own models use the type.
