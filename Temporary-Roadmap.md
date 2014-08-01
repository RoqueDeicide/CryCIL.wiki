1. **Implement mesh editing functionality.**
   1. **Expose native mesh interface.**
   2. **Implement NativeMesh.** Scriptbind for CMesh structure. Used by all non-scriptbind meshes for exporting into CryEngine.
   3. **Implement NativeRenderMesh.** Scriptbind for IRenderMesh structure. Used for quick tweaking of values (animation, recoloring)
   4. **Implement FaceMesh.** Mesh represented by a collection of faces. Incredibly memory-heavy (more then 100 bytes per face), but significantly simplifies face manipulation, since you don't need to care about any duplicates.
   5. **Implement HalfEdgeMesh.**
   6. **Implement WingedEdgeMesh.**