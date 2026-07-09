## LOD Creation
To create an LOD (Level-Of-Detail) model, you need to follow these simple rules:
* Follow hierarchy
  * LOD meshes need to be a child of the Parent Full Detail Mesh
* Name correctly
  * LODs need to have the full case-correct name of the Parent Full Detail Mesh followed by _LOD<index number>
  * The higher the LOD index number is (Object_LOD3), the lower resolution should the mesh be.
  * LOD mesh name hierarchy doesn't need to be followed, you can have object_lod2 above object_lod1 with no problem
* Set LOD Fade-in distance
  * The Lowest quality LOD (zadek_LOD2) MUST have the value set to 0! (If Mesh has no LODs, set value to 0)
  * If the Lowest quality LOD has a value other than 0, the whole model will not be visible in engine.
  * The distance values need be from Lowest value for Full Detail mesh (zadek) and the Highest value for the last LOD (zadek_lod1) (except the Very Last lowest quality LOD which has to be set to 0)

<img width="385" height="83" alt="LOD_outliner" src="https://github.com/user-attachments/assets/84431012-69d5-49c3-bcc2-2599026cf0b2" />

To set an LOD Fade-In distance, you need to select the LOD and then go into Object Properties, in there you will see a dropdown panel called "4ds Object Properties", at the very bottom you can see the LOD settings.

<img width="397" height="60" alt="LOD_Settings" src="https://github.com/user-attachments/assets/a63f609c-222f-4f71-b5ab-35c509d490ee" />

*WIP*
