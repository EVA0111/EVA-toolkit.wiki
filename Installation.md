# Installation

EVA toolkit runs from its own folder. It installs nothing into Windows and needs no admin rights.

## What you need

| | |
|---|---|
| Windows | 10 or 11, 64-bit |
| NVIDIA | GeForce GTX 16 / RTX 20 or newer, with driver **580 or newer**. Fastest: the models run through TensorRT |
| AMD, Intel, older NVIDIA | through **DirectML**. Slower |
| No graphics card | works, but the AI steps are very slow |
| Disk | about 10 GB, and room for the work files of long episodes |
| Internet | for the first start |

## First start

1. Download the big **`EVAtoolkit-….zip`** from the [latest release](https://github.com/EVA0111/EVA-toolkit/releases/latest) (about 0.5 GB).
   The small `-code-b…` zip is only for the app's own updater.
2. **Unpack the whole zip** (right-click, *Extract All*) into any folder. Another drive or a USB disk is fine.
3. Start **`EVA toolkit.exe`**. The **Dependencies** window opens and lists what is missing.
4. Check **Graphics card**. The app picks the right choice for your PC:

   | Choice | For | Download |
   |---|---|---|
   | NVIDIA GeForce / RTX | GTX 16, RTX 20 and newer | about 5.5 GB |
   | Other AMD, Intel or older NVIDIA graphics (DirectML) | everything else | about 1 GB |
   | AMD (ROCm) | Radeon RX 7000 / 9000. **Not tested on a real card yet**; choose DirectML if it doesn't work | about 3 GB |

5. Press **Download and install**. Each row shows its progress and a running clock. The package row takes longest.
6. When every row says **installed**, press **Start EVA toolkit**.

What is downloaded, always from the official sites: Python 3.12, PyTorch, VapourSynth with its plugins, TensorRT (NVIDIA) or ONNX Runtime
(DirectML), ffmpeg and MKVToolNix. Two parts are optional: **vsview** (a frame-accurate preview window, 700 MB) and **AviSynth+**
(for AviSynth scripts, 19 MB).

If a download fails or you press **Cancel**, press **Download and install** again. Finished parts are kept.

## Windows warns about the program

`EVA toolkit.exe` is a small starter without a paid signature, so Windows may show *"Windows protected your PC"*. Choose *More info*, then
*Run anyway*, if you trust the download. Its source is
[`tools/launcher.cs`](https://github.com/EVA0111/EVA-toolkit/blob/main/tools/launcher.cs).

## Check this PC (optional)

`Self-test.bat` in the app folder makes its own short test videos and runs every step on them. It ends with *"… of … checks passed"*.
It takes some minutes, the first time longer.

## Updates

The app asks when there is a new version. **Update now** downloads it, installs it over the folder and starts the app again. Your settings,
engines, own filters and the installed packages stay. After a bigger update the Dependencies window can open once to add something new.
More in [[Settings and engines]].

## Remove it

Delete the folder.
