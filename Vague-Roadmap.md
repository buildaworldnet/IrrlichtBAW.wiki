For the 0.3 Release:  
1) My own render state update system, as some render commands/materials dont need to check and update every render state

For the 0.3.1 Release:
1) Atomic Reference Counting
2) Compute Shaders

For the 0.4 Release:
1) Abandon Linux, MAC OS X and possibly windows device in favour in SDL2  
2) Bounding Box culling to avoid animating/boning meshes which are guaranteed to be off-screen  
3) Better CPU to GPU Mesh conversion modes (making sure vertex attributes are interleaved)  
4) InstancedSkinnedMeshSceneNode with LoDs (together with a re-skin function for cpu meshes to reduce the number of bone weights per vertex)  
8) 1D Textures  
9) Quantization optimization post-load for CPU mesh vertex attributes  
10) MultiDraw{Indirect} and some other Vulkan like features  
11) Assimp for model format import/export which will load textures without putting them in GPU memory, this will enable multi-threading of mesh loading  

Sometime Later:
A) STL vector and list used in place of irrlicht's containers  
B) C++x11 mutexes and maybe some other stuff  
C) GPU Boning  
D) SSE3 SIMD Dual Quaternion Class  
E) Dual Quaternion Skinning  
F) SSE3 SIMD classes used for all 2D/3D math  
G) Multisample renderbuffers and textures  

Version 1.0 Roadmap:  
1) AVX/AVX2 versions of all SIMD stuff with separate library builds  
2) Vulkan Renderer  
3) Android builds  