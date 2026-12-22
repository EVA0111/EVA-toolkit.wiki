# Temporal stabilizer

A step on the Filtering page ([[Repair]]). It steadies what changes from frame to frame without belonging to the picture: flicker, "boiling"
in still areas, wobbling lines.

**Auto** chooses *Universal* and its strength. That is right for nearly every video.

## Methods

| Method | Best for |
|---|---|
| **Universal** | every kind of shot. Fades, cuts, flashes, zooms and credits are never dragged into the next frame |
| Steady plus | the steadiest result for cartoons |
| Steady chain | grainy film |
| TTempSmooth | leftover dot crawl and flicker |
| Temporal fix (guided) | line wobble and shimmer |
| TemporalFix AI | line wobble, with an AI model |
| TemporalFix classic | the same idea on the processor |
| MC degrain | noise, along the motion |

**Strength**: *Light* keeps the most fine detail, *Strong* is for heavy boiling.

*Pan shimmer*, *Video noise pattern*, *Moving credits* and *Credit rolls* in this step are explained in [[Laserdisc and tape]].

---

# How Universal works

For the curious; you don't need this to use it.

The code is [`core/ustab.py`](https://github.com/EVA0111/EVA-toolkit/blob/main/core/ustab.py).

## 1. The problem it solves

Between two frames of the *same* scene, only real changes should differ: something moving, the light changing.
On DVDs a lot more differs from frame to frame:

| What you see | Where it comes from |
|---|---|
| **Flicker**: brightness pumping slightly | MPEG encoding (I/P/B frames differ in quality), telecine |
| **Boiling**: still areas or lines "crawling" | noise, grain, and frame-by-frame filters (the AI clean-up too) redrawing each frame slightly differently |
| **Line wobble**: outlines shifting by a fraction of a pixel | analog jitter, deinterlacing, telecine |
| **Leftover dot crawl / rainbows** | the parts the composite clean-up didn't fully remove |

All of these are small, fast, back-and-forth changes. Averaging a frame with its neighbours cancels them. The hard
part is doing that **without** averaging the things that are supposed to change.

## 2. Why the older stabilizers fail

They average a pixel whenever the neighbouring frame "looks similar enough". That breaks on effects:

* **A fade or dissolve** changes each frame by only a little, so it passes the test: the picture lags behind and
  the fade is smeared.
* **A cut, flash or glow** sometimes passes too: a ghost of the old picture appears in the new one.

Measured on 13 kinds of shots, the Steady chain was **worse than no stabilizer** on cuts, crossfades, light ramps
and glows.

Universal follows one rule: **average only what is noise; never average a real change, however small.** It
works in two stages.

## 3. Stage 1: motion-compensated, two-band averaging (±4 frames)

### Motion compensation

For every frame, the 4 frames before and the 4 after are **warped onto it** with motion vectors (MVTools:
16×16 blocks, 32×32 for HD, quarter-pixel accuracy, refined at half the block size). A pan or a moving character
then lines up and can be compared pixel by pixel.

If the motion search finds a **scene cut**, that neighbour is replaced by the frame itself, so nothing from across
a cut can get in.

### Two bands

Every frame and every warped neighbour is split into:

* **Smooth band**: brightness, colour, gradients (a strong blur of the frame)
* **Detail band**: lines, texture, noise (the frame minus its smooth band)

Flicker lives in the smooth band, wobble and boil in the detail band. Each band gets its own rule.

### Smooth band: stop flicker, never touch fades

A neighbour's smooth band is used only where it is within **3 levels** (of 255) of the frame: a local average of
luma plus half of each colour plane. The weight falls smoothly from 1 to 0 towards 3 levels.

* Flicker is under 1 level per frame, so it's averaged out.
* A fade, flash or glow changes faster, so it's left alone.
* The window is **symmetric** (4 before, 4 after). A slow, steady change such as a light ramp averages to
  exactly the frame's own value, so it doesn't lag.

### Detail band: stop wobble, never mix in wrong pictures

A neighbour's detail is used only where it **lines up** with the frame. The allowance is:

* **Noise allowance**: 5 × the clip's own noise level. The noise is **measured from the clip itself** (8 sampled
  frames, flat areas only; at least 1.5 levels), so the same settings fit a clean digital anime master and a grainy
  film transfer.
* **Edge allowance**: 0.25 × the local edge steepness. On a steep outline a sub-pixel wobble makes a large
  brightness difference, and that's exactly what should be averaged.

On top of that there's a **per-pixel guard**. A local average can hide one badly misaligned thin line (a crossfade
test had 1,241 pixels more than 25 levels off). So any pixel whose detail differs by more than about 6 × the noise
plus **0.35 px** worth of its edge drops out:

* Line wobble is about ±0.35 px per frame, so it passes.
* A failed motion search is wrong by whole pixels, so it's rejected.
* A different picture (crossfade, credits over motion) is rejected.

The two bands are averaged under their own rules and added back together. The work is done in 4:4:4, 16-bit.

## 4. Stage 2: still-area smoothing (±10 frames)

Four frames each way aren't enough to calm a held drawing or a boiling still background. Stage 2 reaches
**10 frames each way**, but only where the picture truly stands still. It runs on the GPU.

### Chained gates: stop at the first real change

From the frame outwards it checks each step (n→n+1, n+1→n+2, …). The **chain stops at the first real change**:
movement, a cut, one step of a fade, a flash. Nothing beyond it is used.

The gate is **flat-topped**: differences up to **2 levels** (noise or boil size) keep full weight, then the
weight falls to zero at **6 levels**. With a smooth curve instead, the multiplied gates faded out even on a
perfectly still picture, and a still title logo kept shimmering at 0.72 levels.

### Symmetric pairs: no lag

Frames are used in pairs, **n−k together with n+k**, and only where **the pair's average equals the frame**
(within 1–2.5 levels). Any *linear* change (ramp, slow zoom, fade) is symmetric and averages to the frame itself,
so it passes without lag. A real change on one side breaks the balance and is rejected.

### Holds: animation drawn "on twos"

Animation often shows each drawing for 2 or 3 frames. Then the pair (n−1, n+1) already shows *another* drawing,
and the two copies of the *same* drawing were never averaged. Moving petals boiled 1.12 levels from copy to copy.

A **hold** lets a neighbour that shows **the same drawing** count from one side only. Two tests protect it, both
made **against the frame itself**, not step by step:

1. **Size of the difference.** Slow motion adds up over frames, boil doesn't. Chained steps had let slow rotation
   and light ramps through (rotation test: 49.6 → 43.6 dB).
2. **Direction of the difference.** Its signed local average must stay near 0: a fade or ramp moves a whole area
   one way, while boil goes both ways at random.

It compares against the frame, not a median of the neighbours. Next to a flash the median is the *un-flashed*
picture, and the flash was averaged away (22 dB in the test).

## 5. Light / Normal / Strong

The level sets **how much difference still counts as "the same drawing"** in the hold test. Stage 1 and the
chained gates are the same at every level.

| Level | Full weight up to → zero at | Signed-mean limit |
|---|---|---|
| Light | 1.5 → 3.5 levels | 0.3 → 0.9 |
| **Normal** | 2.0 → 5.0 levels | 0.4 → 1.2 |
| Strong | 3.0 → 7.0 levels | 0.6 → 1.8 |

**Strong** suits heavy boil (rough sources, strong AI redraw); **Light** keeps the most fine detail.

## 6. Measured results

**13 kinds of shots** with known ground truth (`bench/bench_cases.py`): still, pans, zooms, rotation, cuts,
crossfades, fades to black, flashes, light ramps, glows, credits scrolling over motion, fast objects.

| | Picture quality (luma) | Line wobble | Error on effect frames |
|---|---|---|---|
| Input (no stabilizer) | 41.27 dB | 2.59 | 1.55 |
| Steady chain | 42.64 dB | 0.37 | 1.35 |
| MC degrain | 44.09 dB | 0.92 | 1.11 |
| **Universal (Normal)** | **44.65 dB** | **0.41** | **1.01** |

Higher dB is better; lower wobble and error are better. Universal is **better than the input on every one of the
13 cases**.

**A real disc** (Precise clean-up model; title logo; petals drawn on twos):

* boil between the two copies of a held drawing: **2.81 → 0.65 levels**
* still lines: **2.16 → 0.07**
* real drawing changes kept: **98 %** (Steady chain: 93 %)

## 7. Limits

* **Problems identical in every frame** (a static rainbow pattern, jaggies baked into the master): there's nothing
  to average away. The other [[Repair]] groups handle those.
* **Motion too fast or complex for the motion search**: those areas aren't averaged. You get no stabilizing there,
  but no damage either.
* **Still images**: one picture has no neighbours, so Auto turns the stabilizer off.
* It's slower than the simple stabilizers: 8 motion searches per frame plus a 21-frame GPU stage.

## 8. Using it elsewhere

* **In your own VapourSynth script**: `eva.stabilize(clip)` ([[EVA in your own scripts]]), any format in and out. The bare engine function (with
  `core/` on the Python path):

  ```python
  import ustab
  clip = ustab.stabilize(clip, "normal")   # "light", "normal" or "strong"; returns YUV444P16
  ```
