# Troubleshooting

### "EVA toolkit is running from inside the zip file"
Unpack the whole zip first (right-click → *Extract All*), then start `EVA toolkit.exe` in the unpacked folder.

### "Parts of EVA toolkit are missing next to this file"
The folder is incomplete. Unpack the whole download again, keeping all folders together.

### The Dependencies window seems stuck
The PyTorch / TensorRT step downloads about 5.3 GB. Watch the row's clock and the line under the progress bar:
while they change, it's working. On a slow connection this step can take a long time. If it really fails,
press **Download and install** again; finished parts are kept.

### "Not enough free space on this drive"
The first install needs about 9 GB on the drive where the app folder is. Free some space, or move the folder to
another drive (it's portable).

### "No playable titles on this disc" / "This ffmpeg cannot read DVDs"
The disc reader is part of ffmpeg's *full* build. Open **Dependencies**: if ffmpeg shows *update needed*, press
**Download and install**. If the disc still shows no titles, it may be damaged or copy-protected in a way ffmpeg
can't read. Copy it to an `.iso` or `VIDEO_TS` folder with your usual tool first.

### The first preview or export is slow
With **TensorRT**, the first use of each model at a new frame size builds an engine (a minute or two, once).
VFR sources also run an analysis pass the first time. Both are cached.

### Everything is very slow
Check that a GPU is used: the self-test line *"CUDA GPU"* must show your card. Without CUDA the networks
run on the CPU. Update the NVIDIA driver if CUDA isn't found. On an AMD or Intel card choose **DirectML** in Settings and
the matching *Graphics card* in the Dependencies window.

### The audio sync check says "inconclusive"
Those check points were silent or a steady tone. It isn't an error. An offset of *0.0 ms* means exact sync.

### Film parts judder (VFR)
Some film sections were kept at 30p. Raise **Fine-tune IVTC ▾ → Video threshold** to 2–4 (see [[Repair]]).

### Clean frames get softened / combing slips through
**Fine-tune IVTC ▾ → Combed pixels per block (MI)**: raise it (100–160) if clean frames get softened, lower it
(40–60) if combing slips through.

### Still stuck?
Use **Help → Report a problem** (it writes one small zip: the log, your settings and a screenshot) and open an [issue](https://github.com/EVA0111/EVA-toolkit/issues) with the zip (look inside
first: it contains frames of your video), the log, and what you expected to see.

### A filter from the library says it cannot run
Some plugins need a partner clip, a specific format or a GPU runtime. The library hides untested ones behind
"Show untested"; plugins built for the old VapourSynth API 3 do not load at all. A **✕** on a step never breaks the
chain: a deleted step just does nothing (press **Restore** to bring it back).

### The Dependencies window stops with "tar.exe: LZMA codec is unsupported"
Fixed in v0.43. On some Windows 10 builds the built-in `tar` cannot open `.7z` archives (ffmpeg, MKVToolNix). v0.43 uses an installed
7-Zip, or downloads 7-Zip's small official extractor, and continues. On v0.42: install [7-Zip](https://www.7-zip.org) and press
*Download and install* again, or update to v0.43.

### The self-test says fft3dfilter.dll or composite.dll does not load
They need FFTW (`libfftw3f-3.dll`). v0.43 ships it in `my_filters\plugins\_libs`.

