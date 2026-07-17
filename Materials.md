# Materials

LS3D materials are edited in **Material Properties ▸ 4DS Material Properties**. This panel is the *only* place you should edit game materials — it drives both the exported data and an automatically generated shader node tree used for the viewport preview.

![A skinned custom character textured through the 4DS Material Properties panel](https://raw.githubusercontent.com/Richard01CZ/Mafia4Blender_4ds/main/images/textured_model_material_panel.jpg)
*A custom skinned character, textured entirely through the 4DS Material Properties panel.*

> [!WARNING]
> The add-on rebuilds the material's node tree (nodes labeled `LS3D_*`) whenever you change a texture or flag. **Don't edit the generated nodes by hand** — your changes will be overwritten and are not exported. Always use the panel.

## Creating a material

Click **Create LS3D Material** in the panel to create and assign a new material with sensible defaults, or use the material slot list at the top of the panel to manage existing slots.

## Colors & Opacity

| Property | Meaning |
|---|---|
| **Diffuse** | Base surface color (tints the diffuse texture when *Vertex Colors* is enabled) |
| **Ambient** | Ambient light response color |
| **Emission** | Self-illumination color |
| **Opacity** | Overall transparency (1.0 = opaque) |

## Diffuse & General

Enable **Use Diffuse Texture** (header toggle) and pick an image under *Diffuse Texture*.

| Toggle | Meaning |
|---|---|
| **Unlit** | Disables lighting calculations (exact engine behavior unknown) |
| **Double Sided** | Disables backface culling — the surface renders from both sides |
| **Vertex Colors** | Tints the texture with the defined colors (Ambient / Diffuse / Emission) |
| **MipMap** | Enables mip-mapping for the texture |
| **Disable U-Tile** | Disables horizontal tiling of the texture |
| **Disable V-Tile** | Disables vertical tiling of the texture |
| **Anim Diffuse** | Enables diffuse texture animation (see *Texture Animation* below) |

## Alpha / Transparency

Enable **Alpha Enable** (header toggle) to activate transparency, then choose *how* the alpha is sourced:

| Toggle | Meaning |
|---|---|
| **Use Alpha Texture** | Uses a separate grayscale image (the *Alpha Texture* slot) as the alpha map |
| **Alpha In Texture** | Uses the alpha channel embedded in the diffuse texture file |
| **Color Key** | Uses the diffuse texture's color key — the **first color entry of its indexed palette** becomes transparent |
| **Mode Additive** | Additive blending — black (RGB 0,0,0) becomes invisible and acts as the base of the additive blend |
| **Anim Alpha** | Enables alpha texture animation (see *Texture Animation* below) |

> [!NOTE]
> If **Alpha Enable** is on but no alpha texture is specified, the engine looks for a texture named like the diffuse texture with a **`+`** suffix and uses that as the alpha map.
>
> A separate alpha texture is only written to the file when a diffuse texture exists, **Use Alpha Texture** is on, and *Alpha In Texture*, *Color Key* and *Mode Additive* are all **off** — those modes replace the separate alpha image.

## Environment Mapping

Enable **Use Environment Texture** (header toggle) for fake reflections / detail maps, then configure:

| Setting | Meaning |
|---|---|
| **Overlay / Multiply / Additive** | Blend mode of the environment texture over the diffuse |
| **Global Reflection** | Projects the texture like a reflection |
| **Project Y** | Projects the environment texture along Mafia's Y axis (up/down) |
| **Project Z** | Projects the environment texture along Mafia's Z axis (front/back) |
| **Env Intensity** | Strength of the environment layer (0–1) |
| **Environment Texture** | The image to use |

## Texture Animation

When **Anim Diffuse** or **Anim Alpha** is enabled, a *Texture Animation* box appears:

| Setting | Meaning |
|---|---|
| **Anim Frames** | Number of frames in the animation (maximum **99**) |
| **Anim Period** | Time in **milliseconds** each frame stays visible |

Frame naming conventions used by the engine:

- Animated **diffuse** textures end with a two-digit frame number: `WATER01.BMP`, `WATER02.BMP`, … (assign the **first** frame, ending `01`).
- Animated **alpha** textures end with a three-digit frame number, starting `001`.

## Textures and file names

- The material references Blender **image datablocks**; what gets written to the `.4ds` file is the **image name**, converted to UPPERCASE. Keep image names identical to the real file name in the `maps` folder (e.g. `TAXI01.BMP`).
- On import, textures are loaded from the [[Installation and Setup|Path to Textures]] preference with a case-insensitive filename match.

## Material IDs and reserved slots

Materials in a 4DS file are referenced by numeric ID. The exporter builds the material table like this:

1. Every material named exactly **`4ds_material_<number>`** (e.g. `4ds_material_3`) is **always exported**, even if nothing uses it, and sorted by its number first. Use this naming to pin materials to specific ID slots (imported files use these names to preserve original IDs).
2. All other materials follow, sorted **alphabetically** by name.

The final ID table is printed to the system console on every export (`[4DS Export] Final Material Table`).

## Raw flags

The **Global Material Flags ▸ Raw Hex** field shows the underlying 32-bit flag value (e.g. `0x04058019`) and accepts direct hex input for power users. The full bit layout:

| Bit | Hex | UI toggle |
|---|---|---|
| 0 | `0x00000001` | Unlit |
| 8 | `0x00000100` | Env: Overlay |
| 9 | `0x00000200` | Env: Multiply |
| 10 | `0x00000400` | Env: Additive |
| 11 | `0x00000800` | *(unknown / not exposed)* |
| 12 | `0x00001000` | Env: Global Reflection |
| 13 | `0x00002000` | Env: Project Y |
| 14 | `0x00004000` | Env: Project Z |
| 15 | `0x00008000` | Alpha Enable |
| 16 | `0x00010000` | Disable U-Tile |
| 17 | `0x00020000` | Disable V-Tile |
| 18 | `0x00040000` | Use Diffuse Texture |
| 19 | `0x00080000` | Use Environment Texture |
| 20–22 | `0x00100000`–`0x00400000` | *(unknown)* |
| 23 | `0x00800000` | MipMap |
| 24 | `0x01000000` | Alpha In Texture |
| 25 | `0x02000000` | Anim Alpha |
| 26 | `0x04000000` | Anim Diffuse |
| 27 | `0x08000000` | Vertex Colors |
| 28 | `0x10000000` | Double Sided |
| 29 | `0x20000000` | Color Key |
| 30 | `0x40000000` | Use Alpha Texture |
| 31 | `0x80000000` | Mode Additive |
