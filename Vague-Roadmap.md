For the 0.3 Release:  
1) My own render state update system, as some render commands/materials dont need to check and update every render state
2) IShader* instead of E_MATERIAL_TYPE and all uniform updates done through UBOs

For the 0.3.1 Release:
2) Compute Shaders **HALF DONE**

For the 0.4 Release:
1) Abandon Linux, MAC OS X and possibly windows device in favour in SDL2  
2) Bounding Box culling to avoid animating/boning meshes which are guaranteed to be off-screen
3) InstancedSkinnedMeshSceneNode with LoDs (together with a re-skin function for cpu meshes to reduce the number of bone weights per vertex)
4) Finish SSE4.2 implementations of the math classes

Sometime Later:
B) C++x11 mutexes and maybe some other stuff  **HALF DONE**
C) GPU Boning  
D) SSE4.2 SIMD Dual Quaternion Class  
E) Dual Quaternion Skinning  
F) SSE4.2 SIMD classes used for all 2D/3D math  

Version 1.0 Roadmap:  
1) AVX/AVX2 versions of all SIMD objects 
2) Vulkan Renderer  
3) Android builds  