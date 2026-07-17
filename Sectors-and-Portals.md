# Sectors and Portals

**Sectors** divide a scene into volumes (typically interiors) so the engine only renders what can be seen. **Portals** are flat openings — doorways, windows — that connect a sector to the outside world or to other sectors.

In the viewport, sectors display as **cyan wireframes** and portals as **purple wireframes**.

![Clark's Motel with its interior sectors shown as cyan wireframes](https://raw.githubusercontent.com/Richard01CZ/Mafia4Blender_4ds/main/images/scene.jpg)
*Clark's Motel — the cyan wireframes are its interior sectors.*

## Creating a sector

1. Model a mesh that encloses the interior space.
2. Set **Frame Type** to `Sector` in *4DS Object Properties*.

### Sector geometry rules (validated at export)

| Rule | Notes |
|---|---|
| Must be a **closed** mesh | No open edges / holes — every edge shared by exactly 2 faces |
| Must be a **volume** | At least 4 faces |
| Must be **convex** | Concave sectors abort the export — split them into multiple convex sectors |
| Normals must face **inward** | A convex sector with outward-facing normals exports with a warning; flip them (`Edit Mode ▸ Mesh ▸ Normals ▸ Flip`) |

### Sector settings

| Setting | Meaning |
|---|---|
| **Raw Flags 1 / 2 (Hex)** | The raw 32-bit sector flag values |
| **Enabled** | Sector is active |
| **Unknown 7 / Unknown 8** | Not fully understood — *Unknown 8* possibly marks the sector as an interior |

See [[Flags Reference]] for the flag bit values.

## Creating a portal

A portal is a **flat mesh** that is:

1. A **child of the sector** object,
2. Frame Type set to `Sector` as well,
3. Named with the suffix **`_portal<number>`** — e.g. `dum_portal1`, `dum_portal2` (the suffix is case-insensitive).

The *4DS Object Properties* panel automatically shows **Portal Settings** instead of sector settings for such objects.

### Portal geometry rules (validated at export)

| Rule | Notes |
|---|---|
| **3 to 8 vertices** | Keep portals simple — a quad is typical |
| Must be **planar** | All vertices on a single flat plane |
| Must not be degenerate | Vertices can't be collinear |

The portal's plane (normal + distance) is **recalculated from the geometry** on every export, so you can freely move/reshape portals. Portals are written sorted by name.

### Portal settings

| Setting | Meaning |
|---|---|
| **Raw Flags** | The raw portal flag value |
| **Near / Far** | Near and far range of the portal |
| **Enabled** | Enables rendering through the portal (bit `0x04`) |
| **Unknown 1 / 2 / 4** | Not fully understood — *Unknown 4* possibly marks the portal as a mirror surface |

## Tips

- Portals are exported as part of their parent sector, not as separate frames — the hierarchy and naming are what make a mesh a portal.
- Keep sector shells simple: convex, low-poly, snapped to the interior walls.
- A model can contain several sectors; each needs its own portals to be reachable by the renderer.
