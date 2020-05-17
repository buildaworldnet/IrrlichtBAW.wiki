# General overview



## Prologue

Well, before we start make sure you have knowledge what an _Asset_ is. Get involved if you don't know anything about it: https://github.com/buildaworldnet/IrrlichtBAW/wiki/Asset-Pipeline-Philosophy.

There are two ways of creating and preparing an Asset. You can create it _by your own_ or use one of predefined _loaders_ for that purpose. In case of using loaders, a few things have to be performed to get the Asset.

## Loaders usage

To get started you have to consider there is a _device_ you can use to get a video driver, scene manager and Asset manager. A device is a properly created `irr::core::smart_refctd_ptr<irr::IrrlichtDevice>`

```C++
auto* driver = device->getVideoDriver();
auto* smgr = device->getSceneManager();
auto* am = device->getAssetManager();
```

Next step is to provided parameters that will be used for loading purpose to specify and force some options used for loading process.

```C++
asset::IAssetLoader::SAssetLoadParams loadingParams;
```

Having done it, you can execute a functions returning _Assets_. Note we didn't specified any options in loading parameters, so default options will be in use. Remember that Assets are always loaded as a _bundle_ (set of same type Assets), not as a single Asset!

```C++
auto meshes_bundle = am->getAsset("../../media/sponza/sponza.obj", loadingParams);
```

It may occur the loaded _Asset bundle_ is empty, so you should provide a function checking whether there are actually Assets in bundle. For tutorial purpose, I will assert if it's empty, but it isn't necessary though.

```C++
assert(!meshes_bundle.isEmpty());
```

Now we shoud pull our Asset knowing where it is placed in bundle. For loaders forced to load always a single Asset you can get it from beginning of bundle. Pay attention we know from loaded content it's a mesh Asset - `ICPUMesh`. It's important to know the type of the Asset, because you will have to _cast_ your Asset to use it properly. If you cast it wrong, your program will fall apart. 
 
```C++
auto mesh = meshes_bundle.getContents().first[0];
auto mesh_raw = static_cast<asset::ICPUMesh*>(mesh.get());
```

Instead of casting it explicitly, you should use 

```C++
IAsset::castDown<asset::ICPUMesh>(mesh);
``` 

and we are done.

# Writing a loader

Before you will be able to start handling data in your loader, you have to at least override some functions derived from `IAssetLoader`.

- `virtual bool isALoadableFileFormat(io::IReadFile* _file) const = 0;`
- `virtual const char** getAssociatedFileExtensions() const = 0;`
- `virtual SAssetBundle loadAsset(io::IReadFile* _file, const SAssetLoadParams& _params, IAssetLoaderOverride* _override = nullptr, uint32_t _hierarchyLevel = 0u) = 0;`

So you need to check signature of file in `isALoadableFileFormat`, because the manger can exclude a file that is invalid without reading whole data included in it. You also need to put available extensions a loader can handle in `getAssociatedFileExtensions`. Finally, you should define `loadAsset` function where you will contain all stuff such as private functions encapsulating your implementation of loading data and handle loading at last.

Open an any loader to see how those functions may look like in it's implementation.

# Best practicies

## Use `SContext` struct!

If you ever had to use member variables while loading - store them in a predefined struct called `SContext`. It's due to multithreading purposes.

## Use `IAssetLoaderOverride` as much as possible

It is a class for user to override functions to facilitate changing the way assets are loaded. You can use it to get a file name though, but important is that many behaviours may be overridden.

## Load dependent Assets via `IAssetLoader::interm_getAssetInHierarchy`

You can use it for pulling _dependent_ Assets like textures for a model by specifing hierarchy level. For more information about hierarchy levels, read Irrlicht's documentation.

## Split your Loaders

Look at `COBJMeshFileLoader` that loads textures from materials specified in an _.mtl_ file. You should have _3+ loaders_ for it:

- **OBJ loader** that only reads _.obj_ produces an asset::ICPUMesh necessarily invokes an MTL loader
- **MTL loader** that only reads _.mtl_ files and produces (or returns) a half-filled `asset::ICPURenderpassIndependentPipeline` (that OBJ can modify slightly for raster and vertex input parameters), naturally it invokes image loaders for needed textures.
- **Texture loaders** for _PNG_, _JPEG_, etc.

## If something cannot be passed within the returned asset bundle, use metadata to communicate between loaders

`COBJMeshFileLoader` mentioned earlier will probably want to know the material parameters that go with an _MTL_ pipeline, but a pipeline does not include the actual parameters used such as **push constants** or **descriptor sets** only the _layouts_ (generic material definition, not specific). 

So the specific material definitions should come in the _MTL-specific-metadata-derived-class_ that `COBJMeshFileLoader` could use and can be fetched from it for instance in hot-loop to fill your _Uniform Buffer Object_ though which you will update and send the data to the GPU with.

## Share `ICPUDescriptorSetLayout` as much as possible

You can _over-declare_ **descriptor set layouts**, i.e. a set that has every single resource and more that a shader could use (all the textures, all the buffers for all shader types).

It's completely okay to have a descriptor in a set that is not used by the shader (not the other way round), and it's okay not to populate a descriptor set binding that was specified in the layout as long as it's not statically used by the shader (dead code).

This helps the engine do less strenous resource rebinds (see Vulkan pipeline compatibility rules).

## Don't create copious amount of shaders, use _Ubershader_ whenever possible

Most formats such as _STL_, _PLY_, _OBJ_ and even _glTF_ declare a very limited set of materials.

You **will** find that instead of creating a new `ICPUSpecializedShader` for every single new `ICPURenderpassIndependentPipeline`, it would make much more sense to create the few `ICPUSpecializedShaders` and even `ICPUDescriptorSetLayout` as well as pipeline layouts in the constructor of the loader and cache them under a special path (similar to GLSL built-in includes) in the asset manager cache (then remove upon loader destruction).

You should be aiming to use as few `ICPUShader` as possible, and have them compile to SPIR-V, there isn't really a reason to not generate all the `ICPUShaders` you are going to use in the constructor of the pipeline loader.

## Only time when you can use/generate distinct `ICPUShader` objects (and DescriptorSetLayouts)

is only when specialization constants cannot achieve the material, examples:

- different shader in-out blocks (vertex inputs, shader in-out blocks, fragment color outputs)
- types of variables/descriptors or declarations (especially structs) need to change
when you have a reason to save on descriptor set bindings
(2 and 3 apply to descriptor set layouts)

Normally you can declare all the bindings you'll need for all descriptors, then if specialization constant disables their use, they can remain both in the unspecified in the layout and unpopulated in the set.

**Note**: when you have different vertex inputs or fragment outputs, you need a separate shader only when the shader-format changes, not the API. So you can still use the same shader if you change from `EF_R32G32_SFLOAT` to `EF_R8G8_UNORM`, because the input/output on the shader side is still a `vec2`. However if you change between `SFLOAT/UNORM/SNORM` and `INT` and `UINT`, then you'd have a problem because declaration goes from `vecN` to `ivecN` to `uvecN` in the GLSL.

## When Uber Shader is cheap

When you can pass the argument to an `if` or `switch` as a single push_constant or UBO (bit extraction allowed).

Note that switching between materials implemented via uber-shader does not cause unused descriptors to not be statically-used unlike implementing it via separate shader specializations. **So the descriptor in the layout will have to be populated if only a flow-control-statement dependent on a push constant or UBO guards its usage.** This might be undesireable especially for large buffers or textures as they might waste GPU cache, so sometimes specializing via separate specializations or even `ICPUShader`s is acceptable.

## Examples

1) **STL** _normal_ attribute plus optional _color_ attribute so it would be logical to only create 

- two vertex 
- fragment shader pair 
- descriptor layout 
- pipeline layout (one with per-vertex color, one without)

Even the pipeline you'd be returning could only come in two variants (not many parameters could change).

2) **OBJ** only defines _10 illumination models_, some of which we can't support out of the box (raytracing and similar) so there will probably only be a few permutations. You could collapse some of the permutations through the use of an uber-shader, the rest could be dealt with specialization constants. However OBJ vertex attributes may change (mostly presence, format irrelevant) so a few separate shaders may be needed. All in all, all the shaders and possibly even specializations + layouts can be precomputed for MTL/OBJ.

3) BAW format allows to serialize everything without limits, so nothing can be precomputed.

## Use the Engines Built-in GLSL Headers

We want to avoid redefinitions of _Frensel_, _GGX_, _Smith_, etc. functions that we've already developed (for the BRDF explorer and others). Use the _built-in_ headers!

If you need some functions or formulae, then **make a built-in GLSL header with them and check with @devshgraphicsprogramming if it can be added to the engine core (outside and before the loader, GLSL code shared with all)**, we want as **many GLSL headers in the engine core as possible**.

Even if it can't go into engine core, **split out the common parts of your shaders into built-in includes, and register the built-in includes with the engine in the AssetLoader's constructor**!

### Examples

You could do

```GLSL
#include "whatever/path/we/have/for/builtins/DefaultCameraData.glsl"
```

to include some predefined structures, for instance

```GLSL
struct DefaultCameraData
{
    mat4x3 view;
    mat4x3 viewInverse;
    mat4 proj;
    mat4 projInverse;
    mat4 projView;
    mat4 projViewInverse;
};
```

The system provides also various scenarios, for example when a specific location is needed in layout qualifier

```GLSL
#include "whatever/path/we/have/for/builtins/defaultCameraUBO/location/${loc}.glsl"
#include "whatever/path/we/have/for/builtins/DefaultCameraData.glsl"

layout(set=1, location=${loc}, row_major) DefaultPerViewUBO
{
    DefaultCameraData data;
} defaultPerViewUBO;
```

## Follow a standardized GLSL program structure

### Preprocessor Guard Everything

You want to guard every single function definition and descriptor set declaration with something akin to a header guard.

```GLSL
#ifndef _FRAG_OUTPUT_DEFINED_
#define _FRAG_OUTPUT_DEFINED_
layout(location=0) out vec4 color;
#endif

#ifndef _FRAG_MAIN_DEFINED_
#define _FRAG_MAIN_DEFINED_
void main()
{
   BSDFIsotropicParams parameters;
   ... // generate parameters from lightPos, cameraPos and tangent-space
   Spectrum output = bsdf_eval(parameters);
   color = output.value;
}
#endif
```

Then by prepending the appropriate forward declaration with the same guard, and appending a definition, the programmer could override your shader's functions, just like this.

Append:

```GLSL
#define _FRAG_OUTPUT_DEFINED_
layout(location=0) out uint color;
#define _FRAG_MAIN_DEFINED_
void main();
```

Postpend:

```
void main()
{
   color = packUnorm4x8(vec4(1.0,0.0,0.0,0.0));
}
```

### Every shader needs 3 BSDF functions

```GLSL
#ifndef _BSDF_DEFINED_
#define _BSDF_DEFINED_

// provides `BSDFIsotropicParams`, `BSDFAnisotropicParams`, `BSDFSample` and associated functions like `calc
#include "irr/builtin/glsl/bsdf/common.h"

// Spectrum can be exchanged to a float for monochrome
#define Spectrum vec3

//! This is the function that evaluates the BSDF for specific view and observer direction
// params can be either BSDFIsotropicParams or BSDFAnisotropicParams 
Spectrum bsdf_cos_eval(in BSDFIsotropicParams params)
{
...
}

//! generates a incoming light sample position given a random number in [0,1]^2 + returns a probability of the sample being generated (ideally distributed exactly according to bsdf_cos_eval)
BSDFSample bsdf_cos_gen_sample(in vec2 _sample)
{
...
}

//! returns bsdf_cos_eval/Probability_of(bsdf_cos_gen_sample) but without numerical issues
Spectrum bsdf_cos_sample_eval(out vec3 L, in ViewSurfaceInteraction interaction, in vec2 _sample)
{
   // sample evil implementation (0 div 0 possible and bad efficiency)
   BSDFSample _sample = bsdf_cos_gen_sample(smpl);
   L = _sample.L;
   return bsdf_cos_eval(calcBSDFIsotropicParams(interaction,_sample.L))/_sample.probability;
}

#endif
```

See #384 (comment) for what that common.glsl could look like.

### Do not try to implement lighting in your asset's shaders!

Lighting (_deferred,_ _GI_, _forward_, _direct_, _shadowing_, etc.) is the job of the **renderer/programmer** who knows what they are doing.

The material shaders shall provide **BSDF and Importance Sampling Functions Only**.

Default shader should visualize a simple non shadowed point-light of constant-world-space-intensity positioned at the eye/camera (like current example nr. 5 etc.).

If you know that your material is intended to be transparent, you can enable blending (additive or overlay/`ONE_MINUS_SRC_ALPHA`), I prefer precomputed RGB blend function (so you already multiply source_rgb by source_alpha in the shader).

**Corollary**, the fragment shader will always output a single `vec4` color.

For the benefit of mirror/conductor materials, environment map lighting / IBL is allowed.

So your shader for all loaders will most probably be:

```GLSL
#ifndef _FRAG_MAIN_DEFINED_
#define _FRAG_MAIN_DEFINED_
void main()
{
   BSDFIsotropicParams parameters;
   // your BSDFSample is direction towards light (camera)
   ... // generate parameters from lightPos, cameraPos, viewDir and tangent-space

   // might be inf by chance
   vec3 totalColor = bsdf_eval(parameters);

   if (specContantUsingIBL)
   {
      for (uint i=0u; i<specConstantMaxIBLSamples; i++)
      {
         vec2 _sample2d = gen_2d_sample(i);
         totalColor += bsdf_cos_sample_eval(tspaceViewDir,_sample2d);
      }
   }

   color = totalColor;
}
#endif
```

## Left vs. Right handed model loading flag

Engine supports both models. For instance _OBJ loader_ may flip from right hand to left hand, which means sponza looks right only with a left-hand camera attached. Depending on loader flags a flip may be performed - so the positions and normals around X axie while loading.

The example of following is

```C++
if(_params.loaderFlags & E_LOADER_PARAMETER_FLAGS::ELPF_RIGHT_HANDED_MESHES)
   // perform flip on normal or position vertex
```  