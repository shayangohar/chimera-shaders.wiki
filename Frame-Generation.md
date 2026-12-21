Chimera can run NVIDIA DLSS Frame Generation. Between the frames the game draws, your GPU generates extra ones, so motion looks smoother. It doesn't make the game respond faster: it adds a bit of input delay, which Reflex Low Latency then cuts back down.

## What you need

- An NVIDIA RTX 40 series card or newer, and a recent driver. RTX 40 cards generate one extra frame (2x), RTX 50 cards up to three (4x).
- Windows, with Hardware-accelerated GPU Scheduling turned on in Windows' graphics settings.
- A shader pack.
- NVIDIA's Streamline libraries (5 MB). Chimera can download them for you.

You don't need DLSS upscaling on for Frame Generation, but the two work together.

## Turning it on

1. Open Video Settings, then Chimera, then the Performance tab.
2. Under Frame Generation, click Download next to Streamline Libraries and accept NVIDIA's licence.
3. Set Frame Generation to 2x and click Apply.
4. Restart the game. Frame Generation has to start with the game, so the first time needs a restart. On an RTX 50 card, 3x and 4x show up after that restart.

Frame Generation turns VSync off, and VulkanMod's VSync setting stays greyed out while it's on.

### Getting the libraries yourself

If the download fails, grab `streamline-sdk-v2.14.16.zip` from [NVIDIA's Streamline releases](https://github.com/NVIDIA-RTX/Streamline/releases), copy the files in its `bin/x64` folder to the `chimera/dlss` folder in your game directory, then reopen the settings screen.

Like the DLSS download, Chimera only goes online when you click Download, only to NVIDIA's GitHub, and checks the files by size and hash before using them.

## Settings

| Setting | Tab | What it does |
|---|---|---|
| Frame Generation | Performance | Off, or how many frames you see for each one drawn: 2x, up to 4x on RTX 50 cards. |
| Reflex Low Latency | Performance | Lowers input delay. On + Boost also keeps the GPU clocked up, at some power cost. Frame Generation keeps it on, and it works without Frame Generation too. |
| Interface Mask | Advanced | Keeps the HUD steady in generated frames. On by default. Turn it off if a mod's HUD looks wrong. |
| Object Motion | Advanced | Shared with DLSS: tells Frame Generation how things move. See [DLSS](DLSS#advanced-tab). |

Turning Frame Generation or Reflex on in a game that started with both off takes effect after a restart.

## When to use it

It works best when you already get 60 FPS or more. Below that, the extra delay is easier to feel and generated frames show more artefacts. If your CPU is the bottleneck, Frame Generation can lower the number of frames the game actually draws.

## F3

With Frame Generation on, F3 shows how many frames reach your screen, and in brackets how many the game drew:

```
[Chimera] Frame Generation: 4x, 240 fps (60)
```

If it isn't generating, the line says why instead, like `restart needed` or `VSync on`.

## Known issues

### Only tested on my machine

I've only been able to test Frame Generation on my RTX 5080. If you try it on another RTX 40 or 50 card, please [report](Reporting-bugs) how it goes.

### Packs that don't draw the hand

Some packs leave the hand to the game. In those, a held item may smear in generated frames. The Frame Generation tooltip tells you when a pack does this.

### NVIDIA's overlay shows no latency

NVIDIA's performance overlay shows N/A for latency, because Chimera doesn't send it the markers it needs yet. Reflex still runs.

### Linux

Frame Generation needs Windows.

### RenderDoc

Like DLSS, Frame Generation can't run while RenderDoc's Vulkan layer is on.

### It turned itself off

If the game closes unexpectedly while Frame Generation is starting, Chimera turns it off at the next launch, and the tooltip says "Turned off: the game closed unexpectedly while it started." Please [report](Reporting-bugs) it with your logs.

---

NVIDIA, DLSS, Reflex and RTX are trademarks and/or registered trademarks of NVIDIA Corporation in the U.S. and other countries.
