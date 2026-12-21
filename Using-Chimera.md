## Choosing a pack

Press O, or click Shader Packs... in VulkanMod's video settings. If you know how [Iris](https://irisshaders.dev/) works, you know how Chimera works.

Packs go in the `shaderpacks` folder in your game directory, as zip files or folders.

## Keys

| Key | Action |
|---|---|
| O | Open the shader pack screen |
| K | Turn shaders on or off |
| R | Reload the current pack |

You can rebind them under Controls, in the Chimera category.

## Pack settings

Select a pack and click Shader Pack Settings... to change its options. Chimera saves them in the `<pack>.txt` file Iris keeps next to the pack, so Iris and Chimera share the same settings.

## Chimera's settings

VulkanMod's options screen has a Chimera page. Its Shaders tab has two settings:

- Max Shadow Distance: how far shadows reach, in chunks, for packs that don't set their own distance.
- Color Space: converts the image for a wide-gamut display. sRGB leaves it unchanged.

The Performance tab has:

- Upscaling and the DLSS settings. See [DLSS](DLSS).
- Frame Generation and Reflex Low Latency. See [Frame Generation](Frame-Generation).
- Terrain Face Culling: skips terrain faces that point away from you. On by default.
- Fast Chunk Loading: builds and uploads as many chunks as each frame has time for, like Sodium does. On by default.
- Shader Cache: keeps compiled shaders on disk (256 MB by default), so a pack you've loaded before loads faster after a restart. Clear it from here too.
- Create, only with Create installed: Instanced Rendering, Instanced Chains and Off-Screen Culling. Instanced Rendering is experimental and off by default, see [Known issues](Known-issues).

The Advanced tab has DLSS's finer settings and Frame Generation's Interface Mask.

## Commands

| Command | Action |
|---|---|
| `/chimera pack list` | List the packs in your `shaderpacks` folder |
| `/chimera pack load <name>` | Load a pack |
| `/chimera pack reload` | Reload the current pack |
| `/chimera pack off` | Turn shaders off |
| `/chimera pack status` | Show the active pack |
