# General overview

## Prologue

Imagine that you would like to use raw API like OpenGL or Vulkan to get your desired image into a shader and use it to draw a mesh for instance. You could furthermore use the shader to compute some lights, refractions, etc, with usage of all data passed. The question is - how can you perform all the stuff above with our Irrlicht API usage? Well, several steps have to be done.

## Quick brief of preparing to rendering process

First of all, we have to provide `ICPUImageView` Asset, so if you have `ICPUImage` Asset solely, you have to create an `ICPUImageView` of the Image. An `ICPUShader` is required, so you have to create one by providing `GLSL string` or by using existing shader saved in spriv binary code. Within `ICPUShader`, you create `ICPUSpecializedShader` specifing an _entry point_, _stage_ kind and filling values used for _special constants_. Next step is to create a pipeline. There are two options you have to choose while creating - `ICPUComputePipeline` for compute shaders and `ICPURenderpassIndependentPipeline` for graphics shaders where you can use shaders like Vertex Shader, Tessellation Shader, Geometry Shader or Fragment Shader. To create a pipeline you have to provide it's _layout_ - `ICPUPipelineLayout`. There is no difference in creating it for graphics pipeline and compute pipeline. The _pipeline layout_ consists of _descriptor set layouts_ and _push constant ranges_ - `SPushConstantRange`. Remember that in our engine there can be 4 _descriptor sets_, so the _pipeline layout_ consists of 4 _descriptor set layouts_ as well.

To make your textures (`ICPUImageView`) or descriptors available for a shader, you have to _bind_ them in appriopriate way, but to be able to _bind_ them, you have to handle the descriptor set - `ICPUDescriptorSet`. To create `ICPUDescriptorSet` you need to create it's _layout_ first. The _layout_ tells the user which descriptor types are in certain bindings in a set, but they doesn't tell you which descriptors they are directly, because it is a descriptor set task to inform about it - `ICPUDescriptorSetLayout`. Remember that while binding a _descriptor set_ to **N** number (index), it has to have a compatible _layout_ with a _description set layout_ which is being used in _pipeline layout_ a pipeline under **N** number (index) is currently using. 
 
# Precise description