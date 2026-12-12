# Installation

EVA toolkit is **portable**: it runs from its own folder, installs nothing into Windows, and needs no admin rights.

## What you need

* Windows 10 or 11, 64-bit.
* An **NVIDIA GPU** with a current driver (RTX 20-series or newer recommended): fastest, with TensorRT.
  **AMD and Intel GPUs** work through DirectML, which is slower than TensorRT (DUAL models need NVIDIA). The Dependencies window has a
  *Graphics card* choice and installs the matching package set. Without a GPU the neural stages fall back to the CPU and are very slow.
* About **10 GB** of free disk space for the app and its components, plus room for work files of long episodes.
* An internet connection for the first start.

## Download and first start

1. Download **`EVAtoolkit-v0.46-alpha.zip`** from the
   [Releases page](https://github.com/EVA0111/EVA-toolkit/releases) (about 0.5 GB).
2. **Unpack the whole zip** (right-click → *Extract All*) to any folder: another drive or a USB disk is fine.
   A path without unusual characters is safest. Don't start it from inside the zip: the launcher will tell you
   to unpack it first.
3. Start **`EVA toolkit.exe`**.
4. The **Dependencies** window opens and lists what the engine still needs:

   | Part | What it's for | Download |
   |---|---|---|
   | Python 3.12 | runs the engine | ~15 MB |
   | PyTorch, TensorRT, VapourSynth + plugins | the neural networks (CUDA 13), GPU engines, video filters | ~5.3 GB |
   | ffmpeg (full build) | reads discs and files, encodes the result | ~76 MB |
   | MKVToolNix | puts video, audio and subtitles together | ~31 MB |
   | vsview *(optional)* | frame-accurate preview window | ~700 MB |

5. Press **Download and install**. Each row shows its progress and a running clock. The big package step takes a
   while (PyTorch and TensorRT are most of the 5.5 GB). Everything goes into the `runtime\` folder next to the app.
6. When everything shows **installed**, press **Start EVA toolkit**.

Everything is downloaded from its official source: python.org's package on NuGet, download.pytorch.org,
NVIDIA's package index, PyPI, gyan.dev (ffmpeg) and mkvtoolnix.download.

If a download fails or you press **Cancel**, press **Download and install** again: finished parts are kept.

## Optional: check this PC

Run **`Self-test.bat`** in the app folder. It makes its own short test videos and runs every stage on them:
packages and tools, every model, every cleanup and stabilizer method, and three exports. A healthy install ends
with *"65 of 65 checks passed"*. It takes a few minutes, longer the first time a neural model is used.

## Updating

Download the new zip and unpack it over the old folder, or into a new folder and move `runtime\` across.
On the next start the app compares what is installed with what the new version needs. Anything outdated shows
**update needed** in the Dependencies window, and only that part is downloaded again.

## Removing it

Delete the folder. Nothing else was installed.

## Windows SmartScreen / antivirus

`EVA toolkit.exe` is a small launcher compiled from [`tools/launcher.cs`](https://github.com/EVA0111/EVA-toolkit/blob/main/tools/launcher.cs).
It isn't code-signed, so Windows may show *"Windows protected your PC"* on the first start. Choose
*More info* → *Run anyway* if you trust the download.
