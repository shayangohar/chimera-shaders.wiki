### Alpha Piscium crashes on recent NVIDIA drivers

On NVIDIA drivers 621.14 and 621.24, [Alpha Piscium](https://modrinth.com/shader/alpha-piscium) crashes the game with `VK_ERROR_DEVICE_LOST` a few seconds after you join a world. This is a driver bug: Iris's Vulkan build for 26.3 renderer crashes the same way, and the pack runs fine on driver 610.74. I'm not sure the latest driver where it works, but 610.74 is the last driver I tried where it worked.

### Performance

Some hardware configurations, particularly AMD, see a loss of performance rather than gain

### Distant particles and mobs disappear

[VulkanMod Reforged](https://modrinth.com/mod/vulkanmod-reforged) culls particles and entities on its own, so smoke, portal particles and faraway mobs can thin out or vanish. To bring the particles back, set Particle Culling to Off in VulkanMod's video settings.

### Create's instanced rendering is experimental

[Flywheel](https://github.com/Engine-Room/Flywheel), Create's instanced renderer, doesn't run on VulkanMod, so Chimera has its own Flywheel backend. With it, [Create](https://modrinth.com/mod/create)'s moving parts draw as instances again, which is a lot faster in big builds. It's off by default: turn on Instanced Rendering in the Create section of Chimera's Performance tab. If something looks wrong, turn it off and [let me know](Reporting-bugs).

Chimera draws the instances with a pack's block entity programs, not its Colorwheel (`clrwl_*`) ones, so a pack with Colorwheel support may not look exactly like it does on Iris with Colorwheel.

Vanillin breaks it: Vanillin bundles an older Flywheel, which the game loads instead of Create's, and Chimera's backend needs Create's.

### Sable sub-levels render wrong in Photon

[Sable](https://github.com/ryanhcode/sable) sub-levels, like the ships in [Create Aeronautics](https://modrinth.com/mod/create-aeronautics), render incorrectly with [Photon](https://modrinth.com/shader/photon-shader). Someone reported this to me and it's still there.

### "Missing Vulkan texture" warning in the log

`Missing Vulkan texture for shader texture 0 on unit 2 (descriptor Sampler2)` appears once per session. Appears to be harmless, Chimera replaces VulkanMod's fallback texture with the one Iris would use before anything is drawn.

Found something else? See [Reporting bugs](Reporting-bugs).
