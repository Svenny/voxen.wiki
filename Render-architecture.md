## Entities not using `VkDeviceMemory`

_VulkanBase_
- Instance
- Physical device
- Device

Rationale: this stuff is not directly related to graphics. Also it needs to be accessible from a lot of other classes (mostly relates to VkDevice). In case of lost device this class is intended to be the only survivor (who will either try to restart the rendering subsystem or terminate the game).

**Question:** is this _Base_ suffix meaningful?

_VulkanSwapchain_
- Surface
- Swapchain
- Images
- Image views
- Framebuffers
- Swapchain-related syncs

Responsible for: swapchain creation/destruction/recreation, frame acquisition and presentation.

Rationale: almost all of this stuff (except surface and syncs) has to be recreated when the swapchain goes out of date. At the same time surface and syncs fit logically into its scope of responsibility.

_VulkanCommandMaster_
- Grapihcs queue
- Present queue
- Command pool
- Command buffers
- Command buffer- and sync-related syncs

Responsible for: getting queues, command pools creation/destruction, command buffers allocation, initiating/finishing command buffers recording, submitting them.

Rationale: this is a "generic" graphics-related stuff - it doesn't depend on any specific graphics algorithm (i.e. pipeline state, shaders, render passes, textures, buffers etc.).

_VulkanPipelineMaster_
- Pipeline layouts
- Pipelines
- Pipeline cache
- Descriptor pools
- Descriptor sets

Responsible for: creating/destroying pipelines, updating dynamic state, updating push constants.

Rationale: centralized pipeline creation is strongly encouraged in Vulkan as it gives the driver more opportunities to reuse common parts and minimize pipeline switching overhead.

**Note:** it may become a God-like object once the number of pipelines reaches 10-20 or more. On the other side, do we really need so many pipelines?

_VulkanRenderPassMaster_
- Render passes

Responsible for: creating/destroying render passes, walking over rendering graph.

**Note:** same thing as above. Once again, do we really need so many render passes?

_VulkanDescriptorMaster_
- Descriptor pools
- Descriptor sets

Responsible for: creating/destroying descriptor pools, allocating/writing descriptor sets.

## Entities using `VkDeviceMemory` (resource management)

_VulkanMemoryAllocator_

(this one is about device-visible memory allocation, not `VkAllocationCallbacks`)

- Device memory objects

Responsible for: doing device memory allocations, assisting in resource allocation by finding the suitable memory heap and type.

Rationale: as with pipelines, Vulkan encourages centralized memory management. Moreover, selecting memory heaps and types is a non-trivial task by itself - it's better to be handled by a dedicated class.

_VulkanTextureManager_

- Images
- Image views
- Samplers

Responsible for: creating/destroying textures and samplers, reading and uploading data, mipmaps generation.

_VulkanBufferManager_

- Buffers

Responsible for: creating/destroying buffers, uploading data.

## Render process

**TBD**