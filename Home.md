# Milestone 0
Pre-alpha - implement all the features we've seen in Voxen tech demo back in 2017.

Priority development directions:
- Input & controls
  - GLFW key/mouse callbacks
  - Mapping key codes to actions
  - Queue for tick-rate input events
  - Player controller (camera, movement)
- Config & saves
  - Create user data directory
  - Config class
  - Runtime config read/write
  - World save/load
  - CLI
    - Debug commands
    - Poor man's GUI replacement
- World simulation
  - Quadtree-of-octrees for chunk loading and LODs
  - Improve LOD algorithm
  - Chunks with contents
  - Isosurface builder
  - Chunk generator
    - Noise functions
    - Material selection
  - Improve chunk cache
  - Voxel brush
- Rendering
  - Design rendering subsystem architecture
  - Decouple rendering from simulation
  - Vulkan pipelines (with shaders)
    - Terrain pipeline
    - Debug octree nodes pipeline
    - Debug text pipeline
    - Skybox pipeline
    - Voxel brush pipeline
  - Reuse objects across pipelines where possible
  - Resource management
    - Textures
    - Vertex/index buffers
    - Automatic memory type selection
    - Staged uploads
  - Integrate shaders compilation into build process

Other directions:
- Decouple rendering and ticking into separate threads
- Unified file I/O infrastructure