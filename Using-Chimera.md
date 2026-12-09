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

The Performance and Advanced tabs hold the upscaling settings. See [DLSS](DLSS).

## Commands

| Command | Action |
|---|---|
| `/chimera pack list` | List the packs in your `shaderpacks` folder |
| `/chimera pack load <name>` | Load a pack |
| `/chimera pack reload` | Reload the current pack |
| `/chimera pack off` | Turn shaders off |
| `/chimera pack status` | Show the active pack |
