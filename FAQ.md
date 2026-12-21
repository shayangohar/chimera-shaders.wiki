### Do I need Iris or OptiFine installed?

No. Chimera acts in place of both, and is incompatible with either due to the nature of VulkanMod.

### Does it work on Linux?

No reason it shouldn't. If you try it, [let me know](https://github.com/shayangohar/chimera-shaders/issues).

### Does it work on Mac?

<img width="431" height="498" alt="idkbro" src="images/idkbro.gif" />

In all seriousness, probably not. VulkanMod Reforged ships with [MoltenVK](https://github.com/KhronosGroup/MoltenVK) if you wanna give it a try, but your efforts might be better placed finding a mod that swaps Minecraft's OpenGL renderer for Metal.

### Is there a Fabric version, or one for another Minecraft version?

Not yet. If you'd like one for newer versions of Minecraft on Mojang's official Vulkan implementation, please go join the [Iris Shaders](https://irisshaders.dev/) Discord server to find a Vulkan build of Iris. 

### Is it faster than Iris?

On NVIDIA cards, yes. On my machine I see around a 10-15% FPS uplift in my testing scene, sometimes up to 20% (setup in the [README](https://github.com/shayangohar/chimera-shaders#status)). On AMD (from my very limited testing from friends with AMD cards) it appears to do nothing FPS-wise, but that could also be explained by older RDNA 2 or just a system bottleneck. In heavy modpacks, like [ATM10](https://www.curseforge.com/minecraft/modpacks/all-the-mods-10), FPS might even be lower than Iris due to a myriad of reasons. Future updates will aim to boost performance even more.

### Does Chimera support DLSS?

Yes, on NVIDIA RTX cards with a shader pack loaded. See [DLSS](DLSS).

### Does Chimera support Frame Generation?

Yes, on NVIDIA RTX 40 series cards and newer, on Windows. See [Frame Generation](Frame-Generation).

### How does Chimera work?

A shader pack is a set of [GLSL](https://en.wikipedia.org/wiki/OpenGL_Shading_Language) (OpenGL Shading Language) programs. Iris and OptiFine hand that to your GPU drivers (with some patching), and the driver runs them on your hardware. Evidently, though, Vulkan is not OpenGL. While GLSL can natively compile to [SPIR-V](https://www.khronos.org/spir/) for Vulkan, Vulkan is far stricter and will not be as forgiving on certain code conventions as OpenGL. Chimera's core, then, is a GLSL-to-Vulkan-GLSL [transpiler](https://en.wikipedia.org/wiki/Source-to-source_compiler) (good thing I paid attention in my Compiler Design course!). The code passes through a preprocessor, a lexer, a parser, rewriting passes on the syntax tree, then Google's [shaderc](https://github.com/google/shaderc) to ultimately compile into SPIR-V. A runtime inside VulkanMod then runs the pack's passes in the order Iris would.

### Does it work on AMD or Intel GPUs?

Yes. If you encounter bugs on these vendors, please [report](Reporting-bugs) them.

### Will my Iris pack settings carry over?

Yes. Chimera reads and writes the same `<pack>.txt` file Iris keeps next to each pack. 

### Do PBR resource packs work?

Yes. Chimera loads a resource pack's normal (`_n`) and specular (`_s`) textures for packs that use them.

### A chat message says part of a pack was skipped. What happened?

Chimera failed to load some portion of a pack. Please submit a [bug report](Reporting-bugs). 

### Does Distant Horizons work?

No. [Distant Horizons](https://modrinth.com/mod/distanthorizons) draws with OpenGL directly, so it doesn't run on VulkanMod, and Chimera skips a pack's `dh_*` programs. When Seedgen Vulkanite releases, I will be adding compatibility for that mod. 

### Does Create or Create Aeronautics work?

Yes. Chimera has its own [Flywheel](https://github.com/Engine-Room/Flywheel) backend, so Create's moving parts can draw as instances, which is much faster in big builds. It's on by default, though still experimental. Aeronautics works too, but purpose-built compatibility hasn't been made yet. See [Compatibility](Compatibility) and [Known issues](Known-issues). 

### Why is it called Chimera? 

> chimera /kaɪˈmɪərə/ noun
>
> 1. In Greek mythology, a fire-breathing monster with a lion’s head, a goat’s body and a serpent’s tail.
> 2. An illusion or fabrication of the mind; especially: an unrealizable dream
> 3. an individual, organ, or part consisting of tissues of diverse genetic constitution

Chimera was built from parts that aren't made for each other. The shader packs it runs were written in the OptiFine format and for OpenGL. Chimera stitches the two together with Vulkan.
Some of you who've taken biology classes may remember your professor lecturing about [non-Mendelian genetics](https://en.wikipedia.org/wiki/Non-Mendelian_inheritance) and demonstrating codominance with a picture of a white rose and red rose breeding to make a rose with red AND white petals. 
It's a poor example, but fine for intro biology. That flower, though, is an example of [chimerism](https://en.wikipedia.org/wiki/Chimera_(genetics)), and that's what the logo of the mod is.
