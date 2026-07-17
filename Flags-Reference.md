# Flags Reference

Object-level flags shown in the *4DS Object Properties* panel. Each block has a **Raw Int / Raw Hex** field showing the combined value plus one toggle per bit. Flags labeled *Unknown* have no confirmed effect — keep imported values unless you're experimenting.

Material flags are documented on the [[Materials]] page.

## Rendering Flags (Render Flags 1)

Shown for all visual types. Most bits appear unused by the engine.

| Bit | Hex | Toggle | Effect |
|---|---|---|---|
| 0–5 | `0x01`–`0x20` | Unknown 1–6 | Unknown |
| 6 | `0x40` | **Hide Mesh** | Makes the mesh invisible; an animated mesh gets teleported to XYZ 0,0,0 |
| 7 | `0x80` | **No Shading** | Disables shading — the object gets a uniform color, as if in shadow |

## Logic Flags (Render Flags 2)

Shown for all visual types.

| Bit | Hex | Toggle | Effect |
|---|---|---|---|
| 0 | `0x01` | **Z-Bias** | The object acts as a decal (poster, wall picture) — drawn slightly above the surface to prevent Z-fighting. ⚠️ The decal surface **must face its local Z axis** for this to work correctly |
| 1 | `0x02` | **Shadows on Diffuse** | Receives dynamic shadows (player, vehicles) on diffuse materials |
| 2 | `0x04` | **Shadows on Alpha** | Receives dynamic shadows on alpha (transparent) materials |
| 3 | `0x08` | **Mirrorable** | The object is visible in [[Mirrors]] |
| 4 | `0x10` | Unknown 5 | Used for equipment (backpacks, hats, weapons) — may apply to HD2 only |
| 5 | `0x20` | **Projection on Diffuse** | Receives projected textures (headlights, bullet-hole decals) on diffuse materials |
| 6 | `0x40` | **Projection on Alpha** | Receives projected textures on alpha materials |
| 7 | `0x80` | **No Fog** | The object is not affected by scene fog |

## Node Culling Flags

Shown for every frame type, including joints (bones).

| Bit | Hex | Toggle | Effect |
|---|---|---|---|
| 0 | `0x01` | **Enabled** | The object is enabled and visible in-game |
| 1–2 | `0x02`, `0x04` | Unknown 2–3 | Unknown |
| 3 | `0x08` | **Cast Shadow** | The object casts shadows on itself |
| 4–5 | `0x10`, `0x20` | Unknown 5–6 | Unknown |
| 6 | `0x40` | **Hierarchy ?** | The object is a parent with children; if disabled, children are ignored by the engine |
| 7 | `0x80` | Unknown 8 | Unknown |

## Sector Flags

Shown for [[Sectors and Portals|sector]] meshes. Two 32-bit values, editable as hex.

| Value | Bit hex | Toggle | Effect |
|---|---|---|---|
| Flags 1 | `0x00000001` | **Enabled** | Enables the sector |
| Flags 1 | `0x00000400` | Unknown 7 | Unknown |
| Flags 1 | `0x00000800` | Unknown 8 | Possibly marks the sector as an interior |
| Flags 2 | — | *(raw only)* | No known bits |

## Portal Flags

Shown for [[Sectors and Portals|portal]] meshes.

| Bit hex | Toggle | Effect |
|---|---|---|
| `0x00000001` | Unknown 1 | Unknown |
| `0x00000002` | Unknown 2 | Unknown |
| `0x00000004` | **Enabled** | Enables rendering through the portal |
| `0x00000008` | Unknown 4 | Possibly makes the portal a mirror surface |

## Target Flags

Shown for [[Dummies and Targets|Target]] empties: a single raw 16-bit value (default `1`). Individual bits are not mapped.
