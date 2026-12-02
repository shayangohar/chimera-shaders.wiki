### Alpha Piscium crashes on recent NVIDIA drivers

On NVIDIA drivers 621.14 and 621.24, [Alpha Piscium](https://modrinth.com/shader/alpha-piscium) crashes the game with `VK_ERROR_DEVICE_LOST` a few seconds after you join a world. This is a driver bug: Iris's Vulkan build for 26.3 renderer crashes the same way, and the pack runs fine on driver 610.74. I'm not sure the latest driver where it works, but 610.74 is the last driver I tried where it worked.

### Packs known to fail

- Steadfast (fixed in next release)

### Performance

Some hardware configurations, particularly AMD, see a loss of performance rather than gain

### Distant particles and mobs disappear

[VulkanMod Reforged](https://modrinth.com/mod/vulkanmod-reforged) culls particles and entities on its own, so smoke, portal particles and faraway mobs can thin out or vanish. To bring the particles back, set Particle Culling to Off in VulkanMod's video settings.

### Chunks load more slowly than with Sodium

VulkanMod Reforged builds chunks on fewer threads than Sodium and limits how many it uploads each frame, with or without shaders. You can raise Builder threads and Chunk uploads per frame in VulkanMod's video settings.

### Create machines can be slow

[Flywheel](https://github.com/Engine-Room/Flywheel), Create's instanced renderer, doesn't run on VulkanMod, so [Create](https://modrinth.com/mod/create) falls back to drawing each machine on its own. Large builds can cost a lot of frames.

### "Missing Vulkan texture" warning in the log

`Missing Vulkan texture for shader texture 0 on unit 2 (descriptor Sampler2)` appears once per session. Appears to be harmless, Chimera replaces VulkanMod's fallback texture with the one Iris would use before anything is drawn.

Found something else? See [Reporting bugs](Reporting-bugs).
