# Frame Types

In the 4DS format every object in a model is a **frame**. The frame type decides what the object *is* — a visible mesh, a sector volume, a helper dummy, a bone, etc.

In Blender, the frame type is set per object in **Object Properties ▸ 4DS Object Properties ▸ Frame Type**. The choices offered depend on the Blender object type, so you can't pick an invalid combination.

## Frame types in 4DS

| ID | Frame type | Status | Blender object | Documentation |
|---|---|---|---|---|
| 1 | **Visual** | ✅ | Mesh (Sphere Empty for lens flares) | [[Objects and LODs]] and the visual-type pages |
| 2 | Light | ❌ (HD2) | — | |
| 3 | Camera | ❌ (HD2) | — | |
| 4 | Sound | ❌ (HD2) | — | |
| 5 | **Sector** | ✅ | Mesh (wireframe volume) | [[Sectors and Portals]] |
| 6 | **Dummy** | ✅ | Empty — Cube display | [[Dummies and Targets]] |
| 7 | **Target** | ✅ | Empty — Plain Axes display | [[Dummies and Targets]] |
| 8 | User | ❌ (HD2) | — | |
| 9 | Model | ❌ | — | |
| 10 | **Joint** | ✅ | Armature bones | [[Armatures and Skinning]] |
| 11 | Volume | ❌ (HD2) | — | |
| 12 | **Occluder** | ✅ | Mesh (wireframe volume) | [[Occluders]] |
| 13–15 | Scene / Area / Landscape | ❌ (HD2) | — | |

## Which frame types can each Blender object be?

| Blender object | Available frame types |
|---|---|
| **Mesh** | Visual, Sector, Occluder |
| **Empty (Cube display)** | Dummy |
| **Empty (Plain Axes display)** | Target |
| **Empty (Sphere display)** | Visual → Lens Flare |
| **Armature** | Joint |

> [!TIP]
> The **Empty display type** (`Object Data Properties ▸ Empty ▸ Display As`) controls which frame types an Empty can become. Use **Cube** for dummies, **Plain Axes** for targets and **Sphere** for lens flares.

### Automatic detection

New or freshly imported objects get a sensible default frame type:

- Armature → **Joint**
- Empty with Plain Axes display → **Target**
- Any other Empty → **Dummy**
- Mesh → **Visual**

## Visual types

When the frame type is **Visual**, a second dropdown — **Visual Type** — selects the visual sub-type:

| ID | Visual type | Status | Purpose |
|---|---|---|---|
| 0 | **Object** | ✅ | Standard static mesh — see [[Objects and LODs]] |
| 1 | LitObject | ❌ | |
| 2 | **Single Mesh** | ✅ | Skinned (boned) mesh — see [[Armatures and Skinning]] |
| 3 | **Single Morph** | ✅ | Skinned mesh with morph targets — see [[Armatures and Skinning]] and [[Morph Animations]] |
| 4 | **Billboard** | ✅ | Camera-facing mesh — see [[Billboards]] |
| 5 | **Morph** | ✅ | Morph targets without a skeleton — see [[Morph Animations]] |
| 6 | **Lens Flare** | ✅ | Glow effect (Sphere Empty) — see [[Lens Flares]] |
| 7 | Projector | ❌ | |
| 8 | **Mirror** | ✅ | Reflective surface — see [[Mirrors]] |
| 9 | Emitor | ❌ | |

## Viewport color coding

The add-on automatically colors objects in the viewport (`Object Properties ▸ Viewport Display ▸ Color`) so you can identify frame types at a glance. To see the colors, set the viewport shading *Color* mode to **Object**.

### Frame type colors

| Frame type | Color | Hex |
|---|---|---|
| Visual (Object) | ⚪ White | `#FFFFFF` |
| Sector | 🩵 Cyan (wireframe) | `#00FFFF` |
| Portal | 🟣 Purple (wireframe) | `#9926FF` |
| Occluder | 🟠 Orange (wireframe) | `#FFAA00` |
| Dummy | 🔵 Blue | `#0000FF` |
| Target | 🟢 Green | `#00FF00` |
| Joint | 🩵 Light blue | `#00B6FF` |

### Visual sub-type colors

| Visual type | Color | Hex |
|---|---|---|
| Object | ⚪ White | `#FFFFFF` |
| Single Mesh | 🩷 Salmon | `#FFB6B2` |
| Single Morph | 🩷 Pink | `#FFA2E8` |
| Billboard | 🟢 Dark green | `#00B600` |
| Morph | 🟣 Magenta | `#FF00FF` |
| Lens Flare | 🟡 Pale yellow | `#FFFFAA` |
| Mirror | 🟢 Pale green | `#7FFF7F` |

Sectors, portals and occluders are additionally switched to **wireframe display** so they don't obscure the model.
