Chimera can upscale shader packs with NVIDIA DLSS Super Resolution. The pack renders at a lower resolution, and DLSS rebuilds a sharp image at your window's resolution. DLSS handles anti-aliasing too, so Chimera turns off the pack's own TAA where it knows how.

## What you need

- An NVIDIA RTX graphics card (RTX 20 series or newer) and a recent driver.
- Windows. Linux should work, but I haven't been able to test it (see [Linux](#linux)).
- A shader pack. DLSS doesn't run without one.
- NVIDIA's DLSS library, `nvngx_dlss.dll`. Chimera can download it for you.

## Turning it on

1. Open Video Settings, then Chimera, then the Performance tab.
2. If you see DLSS Library with a Download button, click it and accept NVIDIA's licence. It's a 59 MB file, and you don't need to restart afterwards.
3. Set Upscaling to NVIDIA DLSS and click Apply.

The pack reloads once so DLSS can adjust its anti-aliasing.

### Getting the library yourself

If the download fails, or you'd rather do it by hand, grab `nvngx_dlss.dll` from [NVIDIA's DLSS repository](https://github.com/NVIDIA/DLSS/tree/v310.9.16/lib/Windows_x86_64/rel) and put it in the `chimera/dlss` folder in your game directory, then reopen the settings screen. I test Chimera with version 310.9.16, the same one the button downloads.

Either way, the file is NVIDIA's and comes under [NVIDIA's licence](https://github.com/NVIDIA/DLSS/blob/v310.9.16/LICENSE.txt). To accept it, you must be an adult or have a parent's or guardian's consent.

### What goes online

Chimera goes online only when you click Download, and then only to NVIDIA's GitHub. It checks the file's size and SHA-256 hash before using it. Separately, NGX (the part of NVIDIA's driver that runs DLSS) may check NVIDIA's servers for DLSS updates, as it does in any game with DLSS.

## Settings

### Performance tab

| Setting | What it does |
|---|---|
| Upscaling | Off renders at full resolution. NVIDIA DLSS renders lower and upscales. |
| Super Resolution | How low the pack renders. Auto picks by resolution: DLAA below 1080p, Quality up to 1440p, Performance up to 4K, Ultra Performance above that. |
| Model | Which DLSS model runs. Auto picks for your card and mode. |
| Sharpness | Sharpens the image after DLSS. Off by default. |

Each mode renders at a fixed scale:

| Mode | Render scale |
|---|---|
| DLAA | 100%, anti-aliasing only |
| Quality | 67% |
| Balanced | 58% |
| Performance | 50% |
| Ultra Performance | 33% |

Model has three presets besides Auto:

- Preset K (DLSS 4) is the fastest, and the best from DLAA to Balanced.
- Preset M (DLSS 4.5) shows more detail at Performance.
- Preset L (DLSS 4.5) shows the most detail at Ultra Performance.

M and L are much slower on RTX 20 and 30 series cards, so Auto sticks to K on those. On RTX 40 and 50 series, Auto follows NVIDIA's picks: K up to Balanced, M for Performance and L for Ultra Performance.

While DLSS runs, VulkanMod's Render Scale reads "Set by DLSS".

### Advanced tab

| Setting | Default | What it does |
|---|---|---|
| Object Motion | Everything | Tells DLSS how things move, so they stay sharp. Mobs and Items skips swaying plants and water. Off tracks camera motion only, so moving things may smear. |
| Mip Bias Offset | Default | Shifts NVIDIA's texture detail level. Lower is sharper but may shimmer. |
| Adjust Pack TAA | On | Turns off the pack's own anti-aliasing. Turn it off only if a pack breaks with DLSS. |
| Full-Res Post Effects | Off | Runs the pack's effects after its anti-aliasing, such as bloom and grain, at full resolution. Sharper, but slower. |

Full-Res Post Effects can cost a lot in packs with long post chains. On my machine (RTX 5080, 1440p, Performance), Kappa went from 200 to 170 FPS with it on, while Complementary Reimagined went from 370 to 350.

## Shader packs and anti-aliasing

Running a pack's own TAA on top of DLSS blurs and ghosts the image. Chimera knows the anti-aliasing settings of about 25 pack families, including Complementary, BSL, Kappa, Bliss, Photon, Noble, MakeUp, AstraLex, Mellow and Solas. When one of those loads, Chimera turns its TAA off and greys out the pack settings it changed.

Some packs lean on their TAA to smooth out noise, so there Chimera leaves the setting on and patches out only the parts that fight DLSS. A few keep part of their TAA and look a little softer for it.

Hover over Upscaling to see what DLSS did to the loaded pack. If Chimera doesn't recognise a pack's TAA, the tooltip names the setting to turn off yourself in case the image smears.

## F3

With DLSS on, F3 shows two lines on the right:

```
[Chimera] DLSS: Performance 1280x720
[Chimera] DLSS: pack TAA off (Complementary)
```

The first line has the mode and the resolution the pack renders at. The second says what happened to the pack's TAA, and with Full-Res Post Effects on, which pass DLSS runs after.

## Performance

Heavy packs gain the most, since DLSS cuts the number of pixels they render. DLSS itself costs a fixed slice of GPU time (about 0.75 ms on my RTX 5080) plus a little CPU time for object motion. So if your CPU is the bottleneck, as it often is with light packs at high frame rates, DLSS can lower your FPS.

On my machine (RTX 5080, 1440p, Performance), Complementary Reimagined went from 293 to 360 FPS. BSL, which was already CPU-limited, dropped from 352 to 332.

## Known issues

### Linux

The Download button is Windows only. Put NVIDIA's `libnvidia-ngx-dlss.so.310.9.16` from the [Linux folder](https://github.com/NVIDIA/DLSS/tree/v310.9.16/lib/Linux_x86_64/rel) in `chimera/dlss` instead. I haven't been able to test DLSS on Linux, so please [report](Reporting-bugs) how it goes.

### GTX cards

Chimera can't check whether your card runs DLSS until the library is there. A GTX card will happily download it, and only then does the page tell you DLSS needs an RTX card.

### RenderDoc

DLSS can't run while RenderDoc's Vulkan layer is on, for example with `ENABLE_VULKAN_RENDERDOC_CAPTURE=1` set.

### DLSS failed

If DLSS fails mid-game, Chimera turns it off and the settings page says "DLSS failed. Restart the game to retry." Please [report](Reporting-bugs) it with your logs.

### Mods that draw their own things

Chimera only tells DLSS how vanilla mobs, items, particles, plants and water move. Anything another mod draws, like Create contraptions, may smear when it moves.

---

NVIDIA, DLSS and RTX are trademarks and/or registered trademarks of NVIDIA Corporation in the U.S. and other countries.
