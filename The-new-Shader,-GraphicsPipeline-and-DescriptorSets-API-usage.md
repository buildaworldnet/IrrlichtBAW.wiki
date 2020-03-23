# General overview

## Prologue

Imagine that you would like to use raw API like OpenGL or Vulkan to get your desired image into a shader and use it to draw a mesh for instance. You could furthermore use the shader to compute some lights, refractions, etc, with usage of all data passed. The question is - how can you perform all the stuff above with our Irrlicht API usage? Well, several steps have to be done.

## Quick brief of preparing to rendering process

First of all, we have to provide `ICPUImageView` Asset, so if you have `ICPUImage` Asset solely, you have to create an `ICPUImageView` of the Image. An `ICPUShader` is required, so you have to create one by providing `GLSL string` or by using existing shader saved in spriv binary code. Within `ICPUShader`, you create `ICPUSpecializedShader` specifing an _entry point_, _stage_ kind and filling values used for _specialization constants_. Next step is to create a pipeline. There are two options you have to choose while creating - `ICPUComputePipeline` for compute shaders and `ICPURenderpassIndependentPipeline` for graphics shaders where you can use shaders like Vertex Shader, Tessellation Shader, Geometry Shader or Fragment Shader. To create a pipeline you have to provide it's _layout_ - `ICPUPipelineLayout`. There is no difference in creating it for graphics pipeline and compute pipeline. The _pipeline layout_ consists of _descriptor set layouts_ and _push constant ranges_ - `SPushConstantRange`. Remember that in our engine there can be 4 _descriptor sets_, so the _pipeline layout_ consists of 4 _descriptor set layouts_ as well.

To make your textures (`ICPUImageView`) or descriptors available for a shader, you have to _bind_ them in appriopriate way, but to be able to _bind_ them, you have to handle the descriptor set - `ICPUDescriptorSet`. To create `ICPUDescriptorSet` you need to create it's _layout_ first. The _layout_ tells the user which descriptor types are in certain bindings in a set, but they doesn't tell you which descriptors they are directly, because it is a descriptor set task to inform about it - `ICPUDescriptorSetLayout`. Remember that while binding a _descriptor set_ to **N** number (index), it has to have a compatible _layout_ with a _description set layout_ which is being used in _pipeline layout_ a pipeline under **N** number (index) is currently using. 

Actually all you need to perform to render your first image with camera usage is covered in another tutorial. See this for more details: https://github.com/buildaworldnet/IrrlichtBAW/wiki/IrrlichtBaW-API---displaying-images-on-screen-example-in-a-pill
 
# Precise terminology description 

## Pipeline

- TODO

## Pipeline layout

- TODO

## Descriptor Set

- TODO 

## Descriptor Set Layout

- TODO

## Shader

- TODO

## Push Constants

- TODO - remake those words bellow into official descritpion

Push Constants serve a similar purpose to a Uniform Buffer Object, however they serve as a fast path with regard to data upload from the CPU and data access from the GPU. They are implemented by taking some GPU core registers and pre-loading them with the appropriate values before the shader starts, register count is very limited so one needs to tightly specify the ranges of the "virtual memory" that will actually be used. The virtual memory range is also very small, just 128 bytes.

Push Constants are an alternative to an UBO where it performs really poorly, mostly very small and very frequent updates. Examples of which are:

Global Object ID
Material/Mesh flags implemented as bits
Unique per DrawCall indices or bit-flags
To get a value from a UBO the following needs to happen:

The shader invocation needs to start
The location corresponding to the GPU memory holding the UBO must be determined
This memory needs to be fetched
On first run it won't be in the cache so 1000 cycle latency is incurred, otherwise just 30
To get a value from a Push Constant the following needs to happen

Before the Draw is recorded in the CPU-side command buffer the push constant update is recorded
When the Draw is recorded in the CPU-side command buffer, a register update is scheduled if push constant updated
Command Buffer is executed by GPU-side (driver or hardware) scheduler and dispatcher
The registers mapped to push constant ranges are updated with new values
Shader Invocation starts
Value already in registers, no additional operations on the GPU core are necessary
Push Constants are especially useful to specify a per-draw-call uint offset into a large UBO or SSBO that hold all the data for multiple draw calls. There is no way to get per-draw-call data from a large array without either:

sending the index into the array as a push constant
knowing the index into the array as a constant
uploading the index into an UBO (very slow and stalling)
using 1 descriptor set per each draw with same UBO bound at slightly different offsets
using 1 descriptor set with "dynamic UBO" but this set needs to be rebound with new dynamic offsets before every draw-call
The last two options are impossible when "UBO binding offset alignment requirement" doesn't hold, for example you have an array of tighly packed 196 byte structs of per-mesh-buffer data, but the Graphics API only wants the UBO buffers to be bound with offsets aligned to 256.
So as you can see push constant is the only robust way to do this.