# Milestone 0
Pre-alpha - implement all the features we've seen in Voxen tech demo back in 2017.

Priority development directions:
- Input & controls
  - ~~GLFW key/mouse callbacks ([#3](/Svenny/voxen/issues/3))~~
  - ~~Mapping key codes to actions ([#18](/Svenny/voxen/issues/18))~~
  - Queue for tick-rate input events
  - ~~Player controller (camera, movement) ([#4](/Svenny/voxen/issues/4))~~
- Config & saves
  - ~~Create user data directory ([#15](/Svenny/voxen/issues/15))~~
  - ~~Config class ([#5](/Svenny/voxen/issues/5))~~
  - ~~Runtime config read/write ([#5](/Svenny/voxen/issues/5))~~
  - World save/load ([#16](/Svenny/voxen/issues/16))
  - ~~CLI ([#6](/Svenny/voxen/issues/6))~~
    - Debug commands
    - Poor man's GUI replacement
- World simulation
  - Quadtree-of-octrees for chunk loading and LODs ([#10](/Svenny/voxen/issues/10))
  - Improve LOD algorithm
  - Chunks with contents ([#14](/Svenny/voxen/issues/14))
  - Isosurface builder
  - Chunk generator ([#17](/Svenny/voxen/issues/17))
    - Noise functions
    - Material selection
  - Improve chunk cache
  - Voxel brush
- Rendering
  - ~~Design rendering subsystem architecture ([#2](/Svenny/voxen/issues/2))~~
  - ~~Decouple rendering from simulation~~
  - Vulkan pipelines (with shaders)
    - Terrain pipeline
    - ~~Debug octree nodes pipeline~~
    - Debug text pipeline
    - Skybox pipeline
    - Voxel brush pipeline
  - Reuse objects across pipelines where possible
  - Resource management
    - Textures
    - Vertex/index buffers
    - Automatic memory type selection
    - Staged uploads
  - ~~Integrate shaders compilation into build process ([#9](/Svenny/voxen/issues/9))~~

Other directions:
- ~~Decouple rendering and ticking into separate threads~~
- Unified file I/O infrastructure
- Switch to HLSL for shaders