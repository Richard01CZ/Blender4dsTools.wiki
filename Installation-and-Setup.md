# Installation and Setup

## Requirements

- **Blender 5.1** or newer
- The add-on file: `4ds.py`
- (Recommended) Mafia's textures extracted to a folder on disk — the game's **`maps`** folder — so the importer can load textures automatically

## Installing the add-on

1. In Blender open `Edit ▸ Preferences ▸ Add-ons`.
2. Click the dropdown arrow (top-right) and choose **Install from Disk…**.
3. Select `4ds.py`.
4. Enable the checkbox next to **LS3D 4DS Importer/Exporter** (category *Import-Export*).

After enabling, two new menu entries appear:

- `File ▸ Import ▸ 4DS Mafia Model File (.4ds)`
- `File ▸ Export ▸ 4DS Mafia Model File (.4ds)`

## Add-on preferences

Open `Edit ▸ Preferences ▸ Add-ons`, expand **LS3D 4DS Importer/Exporter** to find the **LS3D Configuration** section.

### Path to Textures

Set this to your Mafia **`maps`** folder (the folder containing the game's texture files). The **importer** uses this path to automatically find and load the diffuse / alpha / environment textures referenced by a `.4ds` file.

- The lookup is **case-insensitive** — `TAXI01.BMP` and `taxi01.bmp` both work.
- If the path is empty or invalid, import still works, but models come in **without textures** and a warning is logged.

> [!TIP]
> Textures in the original game are stored inside the game installation's `MAPS` directory. Point the preference directly at that folder (or at a copy of it).

### Export Weight Corrections

Two optional auto-fixes applied **during export** of skinned meshes (see [[Armatures and Skinning]] for the underlying rules):

| Option | What it does when enabled |
|---|---|
| **More than 2 Bone Influences** | If a vertex is weighted to more than 2 bones, the weakest influences are removed automatically and the remaining two weights are re-normalized to sum to 1.0. Each fix is reported as a warning in the log. |
| **Non-Parent-Child Weights** | If a vertex is weighted to two bones that are *not* a direct parent–child pair, the weaker bone is removed and the stronger bone gets full weight (1.0). Each fix is reported as a warning. |

With these options **disabled** (the default), the same situations abort the export with an error instead, so you can fix the weights manually.

> [!WARNING]
> The auto-fixes modify your vertex groups **permanently** — they edit the actual weights on the mesh, not just the exported data. Save a copy of your `.blend` first if you want to keep the original weighting.

## Next steps

- [[Importing and Exporting]] — bring a game model into Blender
- [[Frame Types]] — understand how 4DS objects map to Blender objects
