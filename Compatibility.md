## Tested packs

At default settings, each of these packs loads and renders in game as it does under Iris:

- [Alpha Piscium](https://modrinth.com/shader/alpha-piscium) (crashes on recent NVIDIA drivers, see [Known issues](Known-issues))
- [AstraLex](https://modrinth.com/shader/astralex)
- [Auroras](https://modrinth.com/shader/auroras-shaders)
- [Bliss](https://modrinth.com/shader/bliss-shader)
- [Bloop](https://modrinth.com/shader/bloop-shaders)
- [Body Camera](https://modrinth.com/shader/body-camera-shader)
- [BSL](https://modrinth.com/shader/bsl-shaders)
- [BSL Classic](https://modrinth.com/shader/bsl-shaders-classic)
- [Clarity](https://modrinth.com/shader/clarityshader)
- [Complementary Reimagined](https://modrinth.com/shader/complementary-reimagined)
- [Complementary Unbound](https://modrinth.com/shader/complementary-unbound)
- [Cursed Fog](https://modrinth.com/shader/cursed-fog)
- [DrDestens](https://modrinth.com/shader/drdestens-shaders)
- [E-LITE](https://modrinth.com/shader/lite-shaders)
- [Ebin Resurrected](https://modrinth.com/shader/ebin-resurrected)
- [Eclipse](https://modrinth.com/shader/eclipseshaders)
- [Escheridia](https://modrinth.com/shader/escheridia)
- [Fantasy Reimagined](https://modrinth.com/shader/fantasy-shaders)
- [FastPBR](https://modrinth.com/shader/fastpbr)
- [Glimmer](https://modrinth.com/shader/glimmer-shaders)
- [Hysteria](https://modrinth.com/shader/hysteria-shaders)
- [I Like Vanilla](https://modrinth.com/shader/i-like-vanilla)
- [Insanity](https://modrinth.com/shader/insanity-shader)
- [Just Colored Lighting](https://modrinth.com/shader/just-colored-lighting)
- [Kappa](https://modrinth.com/shader/kappa-shader)
- [Lux](https://modrinth.com/shader/lux-v1)
- [MakeUp UltraFast](https://modrinth.com/shader/makeup-ultra-fast-shaders)
- [Mellow](https://modrinth.com/shader/mellow)
- [Miniature](https://modrinth.com/shader/miniature-shader)
- [Noble](https://modrinth.com/shader/noble)
- [Nostalgia](https://modrinth.com/shader/nostalgia-shader)
- [Pegasus](https://modrinth.com/shader/pegasus)
- [Photon](https://modrinth.com/shader/photon-shader)
- [Pixel Perfect](https://modrinth.com/shader/pixel-perfect-shaders)
- [RedHat](https://modrinth.com/shader/redhat-shaders)
- [RenderPearl](https://modrinth.com/shader/renderpearl)
- [Rethinking Voxels](https://modrinth.com/shader/rethinking-voxels)
- [Reverie](https://modrinth.com/shader/reverie_shader)
- [Shrimple](https://modrinth.com/shader/shrimple)
- [Sildur's Vibrant](https://modrinth.com/shader/sildurs-vibrant-shaders)
- [Solas](https://modrinth.com/shader/solas-shader)
- [Spooklementary](https://modrinth.com/shader/spooklementary)
- [Spring](https://modrinth.com/shader/spring-shaders)
- [Super Duper Vanilla](https://modrinth.com/shader/super-duper-vanilla)
- [Vanilla Plus](https://modrinth.com/shader/vanilla-plus-shader)
- [Visual Vibrance](https://modrinth.com/shader/visual-vibrance)

Every option value and settings profile in these packs were also compiled through Chimera, though not necessarily checked visually. Compilation is not a guarantee of successful loading, so your mileage may vary depending on how obscure your shaderpack is or what options you run. My manual testing and visual checking was centered on BSL, Complementary, Photon, Solas, and Rethinking Voxels (due to these packs being a combination of my most favorite and the most popular packs). 

## Hardware

My personal machine is an RTX 5080 on driver version 621.24. AMD and Intel SHOULD work. Can't really say for sure.

## Supported Mods

- [Euphoria Patches](https://modrinth.com/mod/euphoria-patches)
- [Create](https://modrinth.com/mod/create), with experimental instanced rendering through Chimera's own Flywheel backend (see [Known issues](Known-issues))
- [Aeronautics](https://modrinth.com/mod/create-aeronautics) (won't crash and WILL render, though Sable sub-levels are broken in Photon, see [Known issues](Known-issues))

## Not supported

- [Distant Horizons](https://modrinth.com/mod/distanthorizons). Chimera skips a pack's `dh_*` programs. (Hopefully not for long!)
- A pack's Colorwheel (`clrwl_*`) programs. Chimera draws Create's instances with the pack's block entity programs instead.
- [Voxy](https://modrinth.com/mod/voxy) (will likely never be supported without a full mod rewrite AFAIK)
- [Photonics](https://modrinth.com/mod/photonics) - if you want voxel lighting, I suggest [Rethinking Voxels](https://modrinth.com/shader/rethinking-voxels)
- Shaders with [Physics Mod](https://modrinth.com/mod/physicsmod) compat (the shader itself will load, compat features will not)

## Shader failure

Should a shader program fail to build, Chimera skips that program and draws that part of the scene the vanilla way. A chat message will identify the program and give you a report to copy to clipboard, while also writing one to `chimera/reports` in your game folder. 

If this happens, please see [Reporting bugs](Reporting-bugs).
