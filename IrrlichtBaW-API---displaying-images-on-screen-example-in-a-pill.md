# General overview

## Prologue

Switching to an engine requires you to expand knowledge about it's operation and usage. Because of that we decided to provide a simple tutorial for general overview that doesn't get you into specific hardware details or low-level API implementation, but may help you understand a little bit how it looks like, how to use it to see anything on the screen and what you should study about the API to get started.

# IrrlichtBaW example

## Initialization and basic stuff

Let's get started. First of all you have to create a logical device - **IrrlichDevice**. A device provides many useful high-level objects. Thanks to them you can for instance manipulate a scene, manage your assets and handle file system or log useful messages. To create it you have to provide **SIrrlichtCreationParameters** object holding some specific initialization information about driver being used, size of window, stencil buffer or depth buffer.

```C++
irr::SIrrlichtCreationParameters params;
params.Bits = 24;
params.ZBufferBits = 24; 
params.DriverType = video::EDT_OPENGL;
params.WindowSize = dimension2d<uint32_t>(1280, 720);
params.Fullscreen = false;
params.Vsync = true;
params.Doublebuffer = true;
params.Stencilbuffer = false;
auto device = createDeviceEx(params);
```

Once device is created, you can fetch a driver - **IVideoDriver**, that will be useful for following operations such as beginning a scene, attaching a frame buffer or creating GPU objects from CPU assets. We will also fetch a scene manager and asset manager for later puposes.

```C++
auto driver = device->getVideoDriver();
auto sceneManager = device->getSceneManager();
auto assetManager = device->getAssetManager();
```

## Texture - image data

Before we begin with stuff assocciated with pipelines and descriptor sets, we will handle image asset that will be holding our data and revelant image parameters. We will deal with it by using one of predefined loaders capable of loading some file formats. Loaders are created to reduce loading process of various data type to just a few function calls - they return a ready to use CPU asset. In our case we will use png loader which returns **ICPUImage**. Image isn't enough to deal will rendering, we need to provide it's _view_, but first things first.

```C++
asset::IAssetLoader::SAssetLoadParams loadingParams;
auto images_bundle = assetManager->getAsset("../../media/color_space_test/R8G8B8A8_1.png", loadingParams);
assert(!images_bundle.isEmpty());
auto image = images_bundle.getContents().first[0];
auto image_raw = static_cast<asset::ICPUImage*>(image.get());
```

Remember that loaders return a bundle. It's desired when your asset loader handles a file containing data you can get many assets of same type from. Because we are pretty sure that in our case only one asset will be returned, we fetch it by specifying 0 index in _contents_ call. Note that we extra use `.first` at the call - that's because _contents_ holds the beginning of assets bundle as first member and the end of assets bundle as second member.

Once image asset is ready, we can start creating it's view - **ICPUImageView**, to finally create **IGPUImageView** that is our first step to success. To create an image view, we need to provide it's creation parameters struct **ICPUImageView::SCreationParams** holding information about subresource range, type of a view and an image itself.

```C++
ICPUImageView::SCreationParams viewParams;
viewParams.flags = static_cast<ICPUImageView::E_CREATE_FLAGS>(0u);
viewParams.image = core::smart_refctd_ptr_static_cast<asset::ICPUImage>(image);
viewParams.format = asset::EF_R8G8B8A8_SRGB;
viewParams.viewType = IImageView<ICPUImage>::ET_2D;
viewParams.subresourceRange.baseArrayLayer = 0u;
viewParams.subresourceRange.layerCount = 1u;
viewParams.subresourceRange.baseMipLevel = 0u;
viewParams.subresourceRange.levelCount = 1u;

auto imageView = ICPUImageView::create(std::move(viewParams));
auto gpuImageView = driver->getGPUObjectsFromAssets(&imageView.get(), &imageView.get()+1u)->front();
```

Note we're using `smart_refctd_ptr_static_cast` - it's because returned image is a **smart_refctd_ptr** of interface type **IAsset** and `viewParams.image` needs more specialized type. We also specify basic parameters for subresource range, but since loaded image isn't complicated and doesn't have any layers nor mipmaps and is just a 2D image, we can simply leave it as above.

## Shaders, pipeline and it's layout, descriptor set and it's layout

Once **IGPUImageView** is created, we have to provide a pipeline that will be used by our driver. We also need to create descriptor set as well to be fully prepared for rendering.

We will create those assets by our own, but take into account that some of assets might be fetched from predefind ones which are provided, cached and ready to use by using asset manager's `findAssets` function - however we won't do that. It's time to create **IGPUDescriptorSetLayout::SBinding** needed for _descriptor set layout_ creation.

```C++
IGPUDescriptorSetLayout::SBinding binding;
binding.binding = 0u;
binding.type = EDT_COMBINED_IMAGE_SAMPLER;
binding.count = 1u;
binding.stageFlags = IGPUSpecializedShader::ESS_FRAGMENT;
binding.samplers = nullptr;
```

We specify we will be using one image sampler attached to binding at 0 index in fragment shader. Note we are operating on GPU object. Having done it we can create a descriptor set layout which will be used for pipeline layout creation. Take a look, actaully there is a rule you might have seen - once you've got an object layout, you can create it's completly. So let's do it.

```C++
auto descriptorSetLayout = driver->createGPUDescriptorSetLayout(&binding,&binding+1u);
auto pipelineLayout = driver->createGPUPipelineLayout(nullptr,nullptr,core::smart_refctd_ptr(descriptorSetLayout),nullptr,nullptr,nullptr);
```

Take a look how many `nullptr` has been put into function call. We have skipped push constant ranges since we won't be using it and specified only one of 4 available descriptor layouts - it's enough for our destination. As I wrote above about layout "rule", having pipeline layout created - we will create a pipeline holding many useful graphics parameters and stuff such as shaders, vertex input parameters, blending parameters, rasterization parameters or primitive assembly parameters and more. First we fill focus on shaders. We will fetch default ones to see how to use caching system.

So to use cache, you have to now some inputs. The most important is a key used to track assets. You have to also specify a type and their amount. We need a vertex and fragment shader to cast anything on a display screen. Fortunately those ones are default cached and we can fetch them to a bundle. Note that they have been written for basic puposes and won't fit in every case. 

```C++
constexpr std::string_view cacheKey = "irr/builtin/materials/lambertian/singletexture/specializedshader";
const IAsset::E_TYPE types[] { IAsset::E_TYPE::ET_SPECIALIZED_SHADER, IAsset::E_TYPE::ET_SPECIALIZED_SHADER, static_cast<IAsset::E_TYPE>(0u) };

auto vertexShader = core::smart_refctd_ptr<ICPUSpecializedShader>();
auto fragmentShader = core::smart_refctd_ptr<ICPUSpecializedShader>();

auto bundle = assetManager->findAssets(cacheKey.data(), types);

auto refCountedBundle =
{
    core::smart_refctd_ptr_static_cast<ICPUSpecializedShader>(bundle->begin()->getContents().first[0]),
    core::smart_refctd_ptr_static_cast<ICPUSpecializedShader>((bundle->begin() + 1)->getContents().first[0])
};

for (auto& shader : refCountedBundle)
    if (shader->getStage() == ISpecializedShader::ESS_VERTEX)
        vertexShader = std::move(shader);
    else if(shader->getStage() == ISpecializedShader::ESS_FRAGMENT)
	fragmentShader = std::move(shader);
```

IrrlichBaW uses virtual caches, so should should start using it as well if it's possible. We have specified a virtual caching key that is assigned to those assets we are trying to fetch. Because it's a bundle, we have to track and distinguish appropiate shaders and move them to correct objects - to `vertexShader` and `fragmentShader`. To help an asset manager you have to tell him an amount of assets - that's why we created an array of asset types with termination casted to `ET_SPECIALIZED_SHADER` - it's required to get asset manager to know the size of assets you will be needing, so remember about terminating your array with asset types. We have to create GPU version of those. 

```C++
auto gpuVertexShader = driver->getGPUObjectsFromAssets(&vertexShader.get(), &vertexShader.get()+1)->front();
    if (!gpuVertexShader)
        assert(true);

auto gpuFragmentShader = driver->getGPUObjectsFromAssets(&fragmentShader.get(), &fragmentShader.get()+1)->front();
    if (!gpuFragmentShader )
        assert(true);

IGPUSpecializedShader* shaders[] = {gpuVertexShader.get(), gpuFragmentShader.get()};
```

Now we are ready to specify some various parameter objects for pipeline creation.


```C++
SVertexInputParams inputParams; //// TODO         devsh I will prepare and describe it in details later
SPrimitiveAssemblyParams primitiveAssemblyParams; //// TODO  I don't want to use triangle extension, I want to show people // what it does

SBlendParams blendParams;
blendParams.logicOpEnable = false;
blendParams.logicOp = ELO_NO_OP;

for (size_t i=0ull; i<SBlendParams::MAX_COLOR_ATTACHMENT_COUNT; i++)
    blendParams.blendParams[i].attachmentEnabled = (i==0ull);
 
SRasterizationParams rasterParams;
rasterParams.faceCullingMode = EFCM_NONE;
rasterParams.depthCompareOp = ECO_ALWAYS;
rasterParams.minSampleShading = 1.f;
rasterParams.depthWriteEnable = false;
rasterParams.depthTestEnable = false;

auto gpuPipeline = driver->createGPURenderpassIndependentPipeline(nullptr, std::move(pipelineLayout), shaders, shaders + sizeof(shaders) / sizeof(IGPUSpecializedShader*), inputParams, blendParams, primitiveAssemblyParams, rasterParams);										 																	
```

The first parameter is `nullptr` because we won't be using push constants. All the phisolophy above is about putting push constants and those parameters and shaders into the function. Now we need to create GPU mesh buffer.

```C++
SBufferBinding<IGPUBuffer> idxBinding {0ull, nullptr};
auto gpuMeshBuffer = core::make_smart_refctd_ptr<IGPUMeshBuffer>(nullptr, nullptr, nullptr, std::move(idxBinding));
gpuMeshBuffer->setIndexCount(3u);
gpuMeshBuffer->setInstanceCount(1u);
```

// TODO to describe above

## Rendering process

// TODO cover basic input view parameters and asset metadata somewhere above

Having done all above we are ready to go further and render the image. We will begin with creating new frame buffer attaching to it color attachment with 0 index.

```C++
auto frameBuffer = driver->addFrameBuffer();
frameBuffer->attach(video::EFAP_COLOR_ATTACHMENT0, std::move(gpuImageView));
```

// TODO describe

We need to....

```C++
auto descriptorSet = driver->createGPUDescriptorSet(core::smart_refctd_ptr(descriptorSetLayout));

IGPUDescriptorSet::SDescriptorInfo info;
info.desc = std::move(inTex); /// TODO it wont work
ISampler::SParams samplerParams = {ISampler::ETC_CLAMP_TO_EDGE,ISampler::ETC_CLAMP_TO_EDGE,ISampler::ETC_CLAMP_TO_EDGE,ISampler::ETBC_FLOAT_OPAQUE_BLACK,ISampler::ETF_LINEAR,ISampler::ETF_LINEAR,ISampler::ESMM_LINEAR,0u,false,ECO_ALWAYS};
info.image = {driver->createGPUSampler(samplerParams),EIL_SHADER_READ_ONLY_OPTIMAL};

IGPUDescriptorSet::SWriteDescriptorSet write = {descriptorSet.get(),0u,0u,1u,EDT_COMBINED_IMAGE_SAMPLER,&info};
driver->updateDescriptorSets(1u,&write,0u,nullptr);
```

// TODO describe


Finally we can obviously render the image!

```C++
device->run();
driver->beginScene(true, true);
			
driver->bindGraphicsPipeline(gpuPipeline.get());
driver->bindDescriptorSets(EPBP_GRAPHICS, gpuPipeline->getLayout(), 0u, 1u, &descriptorSet.get(), nullptr);
			
driver->setRenderTarget(frameBuffer);
driver->drawMeshBuffer(gpuMeshBuffer.get()); 
driver->setRenderTarget(nullptr,false);
			
driver->drawMeshBuffer(gpuMeshBuffer.get());
driver->endScene();
```
// TODO description

# More examples

All the revelant code I described a little bit you will find at // link
Also I recommend you building and opening our examples where you can see more stuff. You will find them here https://github.com/buildaworldnet/IrrlichtBAW/tree/master/examples_tests 