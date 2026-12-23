# EVA in your own scripts

Every repair of EVA toolkit is a plain Python function you can use on **any clip, in any VapourSynth script, in any program**
(vspipe, vsview, VapourSynth Editor, StaxRip, Hybrid ...). The app does not have to be installed.

```python
import eva
clip = eva.source("episode.mkv")            # or any clip you already have
clip = eva.ivtc(clip)                       # telecined film -> 23.976 fps
clip = eva.deblock(clip)                    # MPEG blocks and mosquito noise
clip = eva.halos(clip, strength=0.8)        # halos, ringing, third lines
clip = eva.colour_bleed(clip)
clip = eva.resize(clip, 1440, 1080)
clip.set_output()
```

## Install

The package is one file, `eva_toolkit-….whl`, with the engine and the repair models inside. Download it from the
[latest release](https://github.com/EVA0111/EVA-toolkit/releases/latest):

```
python -m pip install eva_toolkit-0.2.0-py3-none-any.whl
```

It needs Python 3.12 or newer and brings VapourSynth and the plugins it uses. The AI repairs also need **PyTorch**; for an NVIDIA
card:

```
python -m pip install torch --index-url https://download.pytorch.org/whl/cu130
```

If EVA toolkit is on the computer, nothing has to be installed: add its `core` folder at the top of the script instead.

```python
import sys; sys.path.insert(0, r"D:\EVA toolkit\core")
import eva
```

## What goes in, what comes out

* Any **YUV** clip: 8 to 16 bit or float, 4:2:0 / 4:2:2 / 4:4:4, limited or full range, odd sizes too. Black-and-white (GRAY) clips work with
  everything that is not about colour. RGB has to be converted first; the message says how.
* You get back **the same format, size and length**. Only `ivtc`, `pal`, `deinterlace`, `resize` and `crop` change what their name says.
* What a step does not touch stays exactly as it was: `halos` never changes the colour, `colour_bleed` never changes the brightness.
* If something is missing (PyTorch, a model file) or a value makes no sense, you get a message, never an untouched picture.

## Functions

| | |
|---|---|
| **Loading and frame rate** | |
| `source(path, start=0, end=None, order=None)` | opens a file: pulldown flags applied, damaged frames replaced, missing colour tags filled in |
| `ivtc(clip, mode="cfr")` | NTSC film back to 23.976 fps, leftover combing repaired. `mode="vfr"` keeps 29.97 fps parts; `timecodes="tc.txt"` writes the frame times |
| `pal(clip, mode="auto")` | 25 fps material: looks at the clip and picks field matching, 50 fps or nothing |
| `deinterlace(clip, double_rate=True)` | interlaced video, every field a frame (QTGMC) |
| **Repairs** | |
| `deblock(clip, strength=1.0, model="detail")` | MPEG blocks, mosquito noise. `model="smooth"`: softer and cleaner |
| `dots(clip, strength=1.0)` | dot crawl and rainbows |
| `halos(clip, strength=1.0, model="detail")` | halos, ringing, echoes, third lines |
| `colour_bleed(clip, strength=1.0)` | colour smeared over the outlines |
| `repair(clip, halos=1.0, bleed=1.0, model="detail")` | both of the above in one pass, faster |
| `colour_shift(clip, x=0, y=0)` | moves the colour against the picture (pixels, parts allowed) |
| `anti_alias(clip, strength=1.0, lines="all")` | stair-steps on lines; `lines="sloped"` only on thin sloped lines |
| `stabilize(clip, method="ustab", level="normal")` | shimmer, line wobble, flicker |
| **Finish** | |
| `sharpen(clip, luma=0.3, colour=0, lines=0)` | sharpening that cannot make halos |
| `grain(clip, strength=1.0, model="soft", seed=0)` | film grain, as the last step at the final size; `model="harsh"` is stronger |
| `resize(clip, width, height, kernel="spline36")`, `crop(clip, left, right, top, bottom)` | size; the colour space follows |
| `grade(clip, gamma=1.1, sat=1.05, ...)` | colour correction with the app's values |
| **Laserdisc and tape** (the first two before `ivtc`) | |
| `field_align(clip)`, `dropouts(clip)` | sideways field jitter, dropouts on single lines |
| `steady_colour(clip)`, `credit_text(clip)` | colour flicker, scrolling credits |

`help(eva.halos)` shows the details of a function. `eva.backend("tensorrt")`, `"directml"` or `"pytorch"` chooses where the AI models
run; without it the best one on the computer is used.

## Scripts saved by the app

**Save .vpy…** ([[Script and vsview]]) writes a short script: the video on one line, then only the settings that differ from the defaults, then one line per step.

```python
EPISODE = {'source': r"D:\discs\episode.mkv",
           'start': 0, 'end': 34000, 'fps_num': 30000, 'fps_den': 1001, 'src_w': 720, 'src_h': 480}
```

* It gives **the same frames as the app** (with the same `eva.backend`).
* On another computer it uses the installed `eva` package by itself. Change `source` to where the video is.
* For **another video** keep only `source`; the frame rate, size and length are then read from the file.
* **VFR** works outside the app too: the episode is analysed once, on first use, and the result is kept.
  `vspipe --timecodes tc.txt -c y4m script.vpy -` gives the frame times for the muxer.
