# Filter library

**+ Add a filter** (Filtering tab) opens the library: 450+ filters in one searchable window.

**The window (also the model library):** it is a floating panel. Drag it by its title bar, resize it from any edge or
corner (place and size are remembered), or press **⧉** to **pop it out into a window of its own** that you can move
anywhere, also outside the app or onto another monitor (**⇲** brings it back). It stays open while you work and closes
only with its **✕**, so you can add several filters in a row.

**Replace:** click the **name** of a filter or model in the chain. The library opens on that item; pick another and press
**Use this instead**. It takes the old one's place (same position, on / off and group). A model keeps its strength and
colour fix; a filter starts with the new filter's own settings. The arrow on the card opens its settings.

| Part | What it is |
|---|---|
| Left | categories with counts: *EVA stages*, *Code templates*, *Your own filters*, Denoise & grain, Deband, Deblock, Analog & composite, Dehalo, Sharpen, Anti-aliasing, Deinterlace & IVTC, Motion & frame rate, Blur, Resize, Colour, Crop, Frames, Masks, Measure, Text, Distortion, Tiling, Advanced |
| Middle | search and chips (*Runs on the GPU*, *Temporal*, *Fast*, *Needs setup*, *Favorites*, *Recent*); cards with what each filter does |
| Right | the selected filter: its settings, a before / after of the frame you are looking at (move the mouse over the picture to compare) and **Add** |

Enter or a double-click adds the filter. It becomes a **group** in the list: drag its ⠿ handle to where it should run,
duplicate it, switch its filters on and off, or drag it onto the [[Timeline and ranges]] to run it on a part only.
Every filter shows its script text; **Custom / new filter** gives you a few lines of your own VapourSynth Python.

## Where the filters come from

* the app's own stages (AI cleanup, halo removal, colour alignment, stabilizer…) as extra steps anywhere;
* **vs-jetpack** (vsdenoise, vsdehalo, vsaa, vsdeinterlace, vsscale, vsmasktools, vsrgtools…);
* every **VapourSynth plugin** loaded by the engine. The release zip adds **75 more**, each load-tested: for example
  bm3d, cas, dedot, dotkill, fmtconv, RemoveGrain (rgvs), EEDI3, descale, chromanr, TTempSmooth, zboxblur, FFT3DFilter,
  Hysteresis, vs-placebo, TCanny, EqualizeHist. Only plugins built for VapourSynth's current API load (R81 refuses old
  API 3 builds), and ones that need CUDA / NVRTC or Vulkan runtimes were left out. Their sources and hashes are in
  `my_filters\plugins\_sources.json`;
* **your own filters**: Python files in `my_filters\` (every function whose first argument is the clip becomes a
  filter, with its other arguments as settings and its docstring as help) and `.dll` plugins in `my_filters\plugins\`.
  Three stabilizers come this way (`my_filters\stabilizers.py`): **Stab** (small jitter and gate weave), **Steady camera**
  (handheld shake, DepanStabilise) and **Stab, repeated**.

Filters that are untested or need a partner clip are hidden behind a "Show untested" link. Names and groups of the
library live in `core\eva_toolbox\names.json`; edit it freely.
