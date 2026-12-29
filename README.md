vkd3d-proton 3.2.0 + automatic Wave32-on-Wave64 emulation (64-bit only)  -  EXPERIMENTAL

INSTALL
  1. Copy x64/d3d12.dll and x64/d3d12core.dll next to the game's main .exe
     (NOT into the game's D3D12 subfolder). Back up any files with those names first.
  2. Environment variable:   WINEDLLOVERRIDES=d3d12,d3d12core=n,b
  3. No quirks file and no VKD3D_SHADER_QUIRKS are needed any more.

RECOMMENDED FOR TESTING
  VKD3D_DEBUG=info
  VKD3D_LOG_FILE=<a path your launcher can see>/vkd3d.log

WHAT IT DOES
  On GPUs whose minimum subgroup size is above 32 (AMD Polaris / Vega) every compute / mesh / task
  shader with more than 32 threads gets Wave32 semantics emulated by dxil-spirv, and [WaveSize(32)]
  shaders with more than 32 threads are allowed to run instead of failing pipeline creation.
  On RDNA and newer nothing changes.

HOW TO VERIFY IT IS ACTIVE (vkd3d.log)
  Always, at startup:
     "Wave32 emulation: ACTIVE for compute-like shaders with more than 32 threads (WaveLaneCountMin = 64)..."
  Only when a [WaveSize(32)] shader with >32 threads gets compiled:
     "Wave32 emulation: allowing [WaveSize(32)] shader <hash> (<n> threads) on wave64 hardware."
  If the ACTIVE line is missing, these are not the DLLs being loaded.

SWITCH IT OFF (A/B testing)
  VKD3D_DISABLE_WAVE32_EMULATION=1      (log then says "DISABLED")

IMPORTANT: SHADER CACHE
  Shaders already in vkd3d's disk cache are NOT recompiled. Anything cached by stock vkd3d-proton
  (or by an earlier build) keeps its old SPIR-V. For a clean test, rename
     <prefix>/shadercache/VKD3D_shader_cache/vkd3d-proton.<game>.exe.cache
  to *.bak. The next start recompiles everything, which is slow once.

KNOWN LIMITS
  - Never run on a real GPU by the author of the patch; tested only by the people who try it.
  - Fragment shaders and quad operations are not touched.
  - The half-split helper relies on the driver compiler not merging two identical branches.
  - Needs the clustered-subgroup Vulkan feature (RADV has it).
