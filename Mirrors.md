# Mirrors

A **mirror** is a flat reflective surface (bathroom mirrors, shop windows). It consists of the mirror mesh itself plus a helper **viewbox** that defines where the reflection is active.

- Blender object: **Mesh**
- Frame Type: `Visual`, Visual Type: `Mirror`
- Viewport color: 🟢 pale green (the object's local axes are shown to help orientation)

## Required setup

A mirror **must** have exactly one viewbox child, and the orientation of the mirror matters:

### 1. The mirror mesh

| Requirement | Details |
|---|---|
| Mesh with geometry | An empty mesh aborts the export |
| Face points along **local +Y** | The reflective surface must look down its own +Y axis, otherwise a warning is logged and the reflection may face the wrong way |
| Local **+Z up**, **+X left** | Wrong axis orientation logs warnings — the reflection may appear rotated or mirrored sideways |

> [!TIP]
> If your mirror was modeled facing another direction, rotate it in **Edit Mode** (so the object's local axes stay clean) until the face normal runs along local +Y.

### 2. The viewbox

The viewbox defines the volume in which the engine renders the reflection:

| Requirement | Details |
|---|---|
| **Empty** object with **Cube** display type | |
| Named `<anything>_viewbox` | e.g. `mirror01_viewbox` |
| **Direct child** of the mirror object | Not a grandchild |
| Exactly **one** per mirror | None or several aborts the export |
| No children of its own | |

Scale and position the viewbox cube to cover the area from which the mirror should reflect. The viewbox is embedded into the mirror's data on export — it does not become a separate frame (its Frame Type stays `Dummy`, which is correct).

## Mirror settings

*4DS Object Properties ▸ Mirror Settings*:

| Setting | Meaning |
|---|---|
| **Color** | Fallback color shown when the reflection is out of range, and used as the sky color (the skybox itself isn't rendered in mirrors) |
| **Active Range** | Distance up to which the reflection is rendered |

## What appears in a mirror?

Only objects with the **Mirrorable** logic flag enabled are rendered in mirrors — set it per object under *4DS Object Properties ▸ Logic Flags* (see [[Flags Reference]]).
