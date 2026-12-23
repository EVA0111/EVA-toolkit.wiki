# Settings and engines

Open the settings with **⚙** at the top right.

![Settings](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g12-settings.png)

## Neural models: Run on

| Choice | For | Good to know |
|---|---|---|
| **TensorRT** | NVIDIA | about twice as fast. Builds an *engine* for each model and picture size the first time, from some seconds to a few minutes. Then it is reused |
| **PyTorch** | NVIDIA, and AMD with ROCm | starts at once |
| **DirectML** | AMD, Intel, older NVIDIA | works on any DirectX 12 card. You can choose which card to use |

The badge at the top of the window shows what is used. If a model can't run on your choice, the app takes the next best one and says so in the log.

Which repair model runs is chosen in the steps themselves: *Model* in *Compression*, *Halos* and *Colour alignment* ([[Repair]]).

How exact a model is calculated is set for each model: [[Precision options]].

## Dependencies

**Open Dependencies…** shows what is installed: Python, the packages, ffmpeg, MKVToolNix, vsview and AviSynth+. Use it to repair a part, to add an
optional one, or to change the **graphics card** the packages are for, for example after buying a new card.

## Temporary files

Analyses, logs and scripts of each video are kept in `temp\` in the app folder. **Change…** moves them to another drive, **Clear…** deletes them. They are
made again when needed.

## Updates

The app asks GitHub for the newest version when it starts (you can switch that off) and when you press **Check now**. Nothing about you or your files is
sent.

* **Update now** closes the app. A small window downloads and installs the update and starts the app again.
* **Later** doesn't ask again for this version. **What's new** opens its release page.
* If something fails, the old version starts again.

Most updates are a few MB. When models or packages changed, the whole app is downloaded (about 0.5 GB). Your settings, engines, installed packages and own
filters stay.
