# Voxen render architecture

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

Rationale: almost all of this stuff (except surface and syncs) has to be recreated when the swapchain goes out of date. At the same time surface and syncs fit logically into its scope of responsibility.

_VulkanRender_
- Grapihcs queue
- Present queue
- Command pool
- Command buffers
- Command buffer- and sync-related syncs

Rationale: this is a "generic" graphics-related stuff - it doesn't depend on any specific graphics algorithm (i.e. pipeline state, shaders, render passes, textures, buffers etc.). This class is responsible for beginning and ending the frame.

**Question:** who is responsible for frame acquisition and presentation?

_VulkanPipelineManager_
- Pipeline layouts
- Pipelines
- Render passes
- Pipeline cache

Rationale: centralized pipeline creation is strongly encouraged in Vulkan as it gives the driver more opportunities to reuse common parts and minimize pipeline switching overhead.

**Question:** is it responsible for descriptor sets?

**Question:** and what about push constants?

**Question:** will it become a God-like object once the number of pipelines reaches 10-20 or more? On the other side, do we really need so many pipelines?

## Entities using `VkDeviceMemory` (resource management)

_VulkanMemoryAllocator_

(this one is about device-visible memory allocation, not `VkAllocationCallbacks`)

**TBD**

Rationale: as with pipelines, Vulkan encourages centralized memory management. Moreover, selecting memory heaps and types is a non-trivial task by itself - it's better to be handled by a dedicated class.

_VulkanTextureManager_

**TBD**

_VulkanBufferManager_

**TBD**

**Question:** what about staged uploads?

## Render process

**TBD**