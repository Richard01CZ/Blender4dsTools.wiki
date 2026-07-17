# LS3D 4DS Importer/Exporter

A Blender add-on for importing and exporting **`.4ds` model files** used by the **LS3D engine** — the engine behind *Mafia: The City of Lost Heaven*.

| | |
|---|---|
| **Add-on version** | 0.6.2 |
| **Blender** | 5.1 or newer |
| **File format** | 4DS version 29 (Mafia) — HD2 (v41) and Chameleon (v42) are **not** supported |
| **Menu location** | `File ▸ Import ▸ 4DS Mafia Model File (.4ds)` / `File ▸ Export ▸ 4DS Mafia Model File (.4ds)` |
| **Authors** | Richard01_CZ, Sev3n |

> [!NOTE]
> This wiki documents add-on version **0.6.2**. The add-on is under active development — some details may change between releases.

## 🚀 Quick Start

1. **[[Installation and Setup]]** — install the add-on and point it at your Mafia `maps` (textures) folder.
2. **[[Importing and Exporting]]** — open a `.4ds` file, or export your scene to one.
3. Select any object and open **Object Properties ▸ 4DS Object Properties** to set its **[[Frame Types|Frame Type]]** and per-type settings.
4. Set up game materials in **Material Properties ▸ 4DS Material Properties** — see **[[Materials]]**.

## 📚 Documentation

### Getting started
- **[[Installation and Setup]]** — installation, add-on preferences, texture path
- **[[Importing and Exporting]]** — how import/export works, the LS3D Log, animated objects & `.5ds` files

### Core concepts
- **[[Frame Types]]** — what frames are, which types exist, viewport color coding
- **[[Objects and LODs]]** — standard visual objects, LOD creation rules, user properties
- **[[Materials]]** — the full LS3D material system: textures, alpha, environment maps, animation
- **[[Flags Reference]]** — every object-level flag: rendering, logic, culling, sector and portal flags

### Frame & visual types
- **[[Sectors and Portals]]** — interior sectors and the portals connecting them
- **[[Occluders]]** — visibility-blocking volumes
- **[[Dummies and Targets]]** — helper boxes and look-at target points
- **[[Billboards]]** — camera-facing objects
- **[[Mirrors]]** — reflective surfaces with viewboxes
- **[[Lens Flares]]** — glow / lens-flare effects

### Skinning & morphs
- **[[Armatures and Skinning]]** — Single Mesh / Single Morph, joints, the blend bone, weight rules
- **[[Morph Animations]]** — morph groups (regions), morph targets, transferring morphs

### Help
- **[[Troubleshooting]]** — every export error explained, with fixes

## ✅ Feature Support

### Frame types

| 4DS frame type | Status | Blender representation |
|---|---|---|
| Visual | ✅ Supported | Mesh (or Sphere Empty for lens flares) |
| Sector | ✅ Supported | Mesh (wireframe, inward-facing normals) |
| Dummy | ✅ Supported | Empty (Cube display) |
| Target | ✅ Supported | Empty (Plain Axes display) |
| Joint | ✅ Supported | Armature bones |
| Occluder | ✅ Supported | Mesh (wireframe) |
| Model | ❌ Unsupported | — |
| Light / Camera / Sound / User / Volume / Scene / Area / Landscape | ❌ Unsupported (HD2-era types) | — |

### Visual types

| Visual type | Status | Notes |
|---|---|---|
| Object | ✅ Supported | Standard static mesh |
| Single Mesh | ✅ Supported | Skinned mesh (armature + weights) |
| Single Morph | ✅ Supported | Skinned mesh + morph targets |
| Morph | ✅ Supported | Morph targets without a skeleton |
| Billboard | ✅ Supported | Camera-facing object |
| Mirror | ✅ Supported | Reflective surface |
| Lens Flare | ✅ Supported | Glow effect |
| LitObject / Projector / Emitor | ❌ Unsupported | |

## 🙏 Credits

Created by **Richard01_CZ** and **Sev3n**.

Special thanks to: *Asa, Oravin, kirill_mapper, FlashX, sadness_smile, huckleberrypie, h0ns4* — for research, testing and flag documentation.
