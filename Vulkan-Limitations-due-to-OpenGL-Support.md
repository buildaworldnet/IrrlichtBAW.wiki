# What are they
1. No ability to use separate descriptor sets
2. Every UBo/SSBO is a Dynamic UBO/SSBO (for now)
3. No texture/sampler separation, combined imageSamplers only

# Justifications (1-3)
Because the Vulkan spec gloriously doesn't keep separate binding points for different descriptor types (OpenGL opaque uniform types), normal good old working GLSL shaders will cease to work as every uniform needs its own unique (set,binding) tuple.

But OpenGL has separate binding indices for all of these!

And while yes, arrays exist, you can only have the exact same UBO buffer structs and SSBO buffer structs in an array, only the same texture/sampler type, same images etc.

The problem is all of this needs to be fitted in an video::SMaterial replacement (to arrive soon).

This lead me to an original solutions of:
1) Assign a separate set to each shader resource type (UBO=0, SSBO=1, combinedImageSamplers/uniformTexelBuffers=2, storageImages/storageTexelBuffers=3, inputAttachments=4)
2) Slam everything together in set=0 and hope it works and doesn't hit some implementation limit 
3) Assign sub-ranges of bindings of set(s) to different types of resources

I almost abandoned the first idea, since many GPUs only support 4 descriptor sets (NVIDIA!!!! INTEL!!!!).
However I noticed that 8 out of the current 11 vulkan descriptors map to only 3 distinct OpenGL object bind-point types!

The only ones left out were sampledImages, samplers and inputAttachments.

OpenGL does not allow samplers to be shared between contexts (threads), and also it does not allow for binding different samplers to unit slots with the same texture.
Because of this we can only support imageview+sampler objects cross-API.

InputAttachments do not exist in OpenGL and have no API role, however in Vulkan they are necessary as a replacement to an explicit TextureBarrier.
This can also help to implement an implicit TextureBarrier insertion for OpenGL when we are writing to the same FBO we're rendering to.

P.S. Still intend on creating texture view (vk image view) objects under OpenGL.