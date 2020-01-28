# General overview



## Prologue

Well, before we start make sure you have knowladge what an _Asset_ is. Get involved if you don't know anything about it: https://github.com/buildaworldnet/IrrlichtBAW/wiki/Asset-Pipeline-Philosophy.

There are two ways of creating and preparing an Asset. You can create it _by your own_ or use one of predefined _loaders_ for that purpose. In case of using loaders, a few things have to be performed to get the Asset.

## Loaders usage

To get started you have to consider there is a _device_ you can use to get a video driver, scene manager and Asset manager. A device is a properly created `irr::core::smart_refctd_ptr<irr::IrrlichtDevice>`

```
auto* driver = device->getVideoDriver();
auto* smgr = device->getSceneManager();
auto* am = device->getAssetManager();
```

Next step is to provided parameters that will be used for loading purpose to specify and force some options used for loading process. Type:

`asset::IAssetLoader::SAssetLoadParams loadingParams;`

Having done it, you can execute a functions returning Assets. Note we didn't specified any options in loading parameters, so default options will be in use. Remember that Assets are always loaded as a _bundle_ (set of same type Assets), not as a single Asset! Type:

`auto meshes_bundle = am->getAsset("../../media/sponza/sponza.obj", loadingParams);`

It may occour the loaded Asset bundle is empty, so you should provide a function checking whether there are actually Assets in bundle. For tutorial purpose, I will assert if it's empty. Type (it isn't necessary though):

`assert(!meshes_bundle.isEmpty());`

Now we shound pull our Asset knowing where it is placed in bundle. For loaders forced to load always a single Asset you can get it from beginning of bundle. Pay attention we know from loaded content it's a mesh Asset - `ICPUMesh`. It's important to know the type of the Asset, because you will have to _cast_ your Asset to use it properly. If you cast it wrong, your program will fall apart. Type:
 
```
auto mesh = meshes_bundle.getContents().first[0];
auto mesh_raw = static_cast<asset::ICPUMesh*>(mesh.get());
```

Instead of casting it explicitly, you can use `IAsset::castDown<asset::ICPUMesh>(mesh);` and we are done.



# Writing a loader

// TODO