**WARNING: this is a pretty outdated design draft. Don't use as a code reference.**

***

## Entities not using `VkDeviceMemory`

### Render
- `Vulkan*` class instances

Responsible for: starting/stopping rendering subsystem, initiating frame rendering.

Rationale: this class is a bridge between Vulkan-specific code and the other codebase. This way, its main role is to prevent `Vk*` things from being seen by any outside code.

### VulkanBase
- Instance

Responsible for: creating/destroying instance, checking version, layers/extensions and enabling instance-level debug functionality.

### VulkanDevice
- Physical device
- Device

Responsibe for: selecting physical device, creating/destroying/recreating device.

### VulkanSwapchain
- Surface
- Swapchain
- Images
- Image views
- Framebuffers
- Swapchain-related syncs

Responsible for: swapchain creation/destruction/recreation, frame acquisition and presentation.

Rationale: almost all of this stuff (except surface and syncs) has to be recreated when the swapchain goes out of date. At the same time surface and syncs fit logically into its scope of responsibility.

### VulkanCommandManager
- Grapihcs queue
- Present queue
- Command pool
- Command buffers
- Command buffer- and sync-related syncs

Responsible for: getting queues, command pools creation/destruction, command buffers allocation, initiating/finishing command buffers recording, submitting them.

Rationale: this is a "generic" graphics-related stuff - it doesn't depend on any specific graphics algorithm (i.e. pipeline state, shaders, render passes, textures, buffers etc.).

### VulkanPipelineManager
- Pipeline layouts
- Pipelines
- Pipeline cache

Responsible for: creating/destroying pipelines, updating dynamic state, updating push constants.

Rationale: centralized pipeline creation is strongly encouraged in Vulkan as it gives the driver more opportunities to reuse common parts and minimize pipeline switching overhead.

**Note:** it may become a God-like object once the number of pipelines reaches 10-20 or more. On the other side, do we really need so many pipelines?

### VulkanRenderPassManager
- Render passes

Responsible for: creating/destroying render passes, walking over rendering graph.

Rationale: render passes are the core of all graphics algorithms. Walking the game rendering graph is about the same as running the game loop in terms of (internal) complexity.

**Note:** same thing as above. Once again, do we really need so many render passes?

### VulkanDescriptorManager
- Descriptor pools
- Descriptor set layouts
- Descriptor sets

Responsible for: creating/destroying descriptor pools, descriptor set layouts, allocating/writing descriptor sets.

## Entities using `VkDeviceMemory` (resource management)

### VulkanMemoryAllocator

(this one is about device-visible memory allocation, not `VkAllocationCallbacks`)

- `VkDeviceMemory`

Responsible for: doing device memory allocations, assisting in resource allocation by finding the suitable memory heap and type.

Rationale: as with pipelines, Vulkan encourages centralized memory management. Moreover, selecting memory heaps and types is a non-trivial task by itself - it's better to be handled by a dedicated class.

### VulkanTextureManager

- Images
- Image views
- Samplers

Responsible for: creating/destroying textures and samplers, reading and uploading data, mipmaps generation.

Rationale: textures are a pretty broad topic, which well deserves a dedicated class.

### VulkanBufferManager

- Buffers

Responsible for: creating/destroying buffers, uploading data.

Rationale: buffers don't fit logically into any of the above classes.

## Approximate overview of one frame rendering process

It should roughly look as follows:

1. Frame rendering is initiated by the game loop with a call to `VulkanRender::renderWorld(...)` passing the latest world's state, intra- or extrapolation factor and other stuff.
2. `VulkanRender` asks `VulkanSwapchain` to acquire the next frame.
3. `VulkanRender` asks `VulkanCommandManager` to begin recording command buffer.
4. `VulkanRender` calls `VulkanRenderPassManager` to begin render pass.
5. `VulkanRenderPassManager` traverses the rendering graph, calling other things on the way (binding pipelines, buffers, descriptor sets etc.). Actual graphics algorithms are executed here.
6. `VulkanRender` asks `VulkanCommandManager` to finish recording command buffer and submit it.
7. `VulkanRender` asks `VulkanSwapchain` to present the frame.

Of course, all of this is done with proper synchronization and in parallel where feasible.

***

_P.S. Why do we have so many managers here? Where are all the workers?_