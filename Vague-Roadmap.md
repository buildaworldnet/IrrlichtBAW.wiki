For the 0.3 Release:  
1) Create the OpenGL context in Core Profile  
2) Up the minimum OpenGL version to 4.0 (Sandy Bridge Intel, Fermi Nvidia, Radeon HD5000)  
3) Abandon Linux, MAC OS X and possibly windows device in favour in SDL2  
4) remove all s8,u8,s16,u16,s32,u32,s64,u64 and f32 and replace with float and types from stdint.h  
5) CPU culling workarounds for small instance counts to avoid GPU idling  
6) Bounding Box culling to avoid animating/boning meshes which are guaranteed to be off-screen  
7) Better CPU to GPU Mesh conversion modes (making sure vertex attributes are interleaved)  
8) Native irrlicht mesh format save and load + encryption (index and attribute buffers)  
9) InstancedSkinnedMeshSceneNode with LoDs (together with a re-skin function for cpu meshes to reduce the number of bone weights per vertex)  
10) 1D Textures  
11) Compute Shaders  
12) Quantization optimization post-load for CPU mesh vertex attributes  
13) MultiDraw{Indirect} and some other Vulkan like features  
14) My own render state update system, as some render commands/materials dont need to check and update every render state  
15) Assimp for model format import/export which will load textures without putting them in GPU memory, this will enable multi-threading of mesh loading  

Sometime Later:
A) Atomic Reference Counting  
B) STL vector and list used in place of irrlicht's containers  
C) C++x11 mutexes and maybe some other stuff  
D) GPU Boning  
E) SSE3 SIMD Dual Quaternion Class  
F) Dual Quaternion Skinning  
G) SSE3 SIMD classes used for all 2D/3D math  
H) Multisample renderbuffers and textures  

Version 1.0 Roadmap:  
1) AVX/AVX2 versions of all SIMD stuff with separate library builds  
2) Vulkan Renderer  
3) Android builds  