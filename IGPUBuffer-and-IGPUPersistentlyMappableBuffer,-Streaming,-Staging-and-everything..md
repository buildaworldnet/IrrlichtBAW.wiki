In order to bridge the gap between Vulkan and OpenGL the API will be hidden a bit, but not too much.

Changes from ver 0.3-alpha4 and some API documentation

https://docs.google.com/document/d/1C9nhBILOx1WRjuibnYjpo4UPQ81-rTTc0zf3Di79SnU/edit#

Further changes will need to be made for Vulkan to separate IGPUBuffer from the underlying memory allocation (which may pool the backing for multiple resources such as IGPUBuffers and ITextures).

https://docs.google.com/document/d/1OLf3Yb8ZpuJkU_BFcuBttVOn2xrMOhEiBVxZt3BG_x4/edit#

Esp. w.r.t. IGPUPersistentlyMappableBuffer mapping, as only the memory allocation will be mappable.