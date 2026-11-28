# Repair

Repair is the **Filtering** tab. It is one list of steps: Telecine & interlacing, Composite artifacts, Compression,
Halos, Colour alignment, Crop, Temporal stabilizer, Shape and size, Sharpen & lines. Each shows its name, a one-line
summary and an **Auto** button (Telecine has **Analyze**). Click a header to open the step. Nothing runs by itself when
a file opens: press **Analyze** first, then the Autos you want, and change any value afterwards.

## Your steps, your order

* **Analyze** (Telecine & interlacing) looks at the picture (not only the flags): progressive, telecined or
  interlaced, then frame rate, field order, ICP fix and repairs, and for VFR the VFR analysis.
* **Move a step:** drag its ⠿ handle. Telecine and Composite artifacts always run first; the rest can be reordered.
* **Delete a step:** hover its header and press **✕**. A deleted step does nothing (its settings are ignored) until you
  press **Restore**; the **Analyze** button stays. **Delete all steps** (next to **+ Add a filter**) empties the list so
  you can build your own; **Restore deleted steps** puts them all back. Deleting Telecine treats the source as
  progressive (frames exactly as the disc has them); deleting Shape and size keeps the disc's own size.
* **Add your own:** **+ Add a filter** ([[Filter library]]) and **+ Add a model** ([[AI models and engines]]) make
  groups. Drag a group between the steps: it runs there, even instead of the IVTC. Filters placed after a deleted
  step still run.
* **Run on a part only:** drag a step or group onto the [[Timeline and ranges]].

The usual order is: crawl and rainbow cancellation → IVTC / PAL handling → comb safety net → MPEG repair → crawl and
rainbow averaging → halo removal → colour shift and bleed → crop → stabilizer → resize → sharpen, then the Colour tab's
correction, then encode → mux → sync checks.

## Telecine & interlacing

**NTSC (29.97)**, most film and anime DVDs are telecined 24p:

| Setting | Choices |
|---|---|
| Frame rate | **VFR**: 24p film stays 24p, true 30p parts (credits, CG, video effects) stay 30p (two passes). **CFR**: constant 23.976 fps (one pass); 30p parts lose 1 in 5 frames. Auto picks VFR only when it finds real video-rate sections. |
| Field order | TFF / BFF, read from the file (NTSC DVDs are almost always TFF) |
| Combing repair | what happens to frames that stay combed after field matching: **NNEDI3** (recommended), **Bwdif** (softer), **Strong** (more sensitive + Vinverse), Off |
| Unmatched frames | frames field matching can't clean (video titles over film, orphan fields at cuts): **AI (CombNet), only the combed areas** (best), NNEDI3 + Bwdif in the combed areas, or the whole frame |
| ICP fix | for discs whose colour was subsampled as if progressive: colour ghosts trail moving objects in the frames IVTC assembles. Auto switches it on when it finds this. |
| Anti-aliasing | AANet smooths stair-stepped outlines: Off, on rebuilt areas only, or the whole picture |
| Blend removal | for sources with blended frames (ghost images): Off, replace by the nearer clean frame, or by a motion-interpolated frame |

**Fine-tune IVTC ▾** opens the field-matching thresholds: comb threshold (cthresh), combed pixels per block
(MI), combed-frame repair (PP), duplicate threshold and video threshold. Raise the **video threshold** (2–4) if
film parts are wrongly kept at 30p (judder).

**PAL (25)**: **PAL type** Auto-detect checks moving frames and picks *Progressive* (unchanged),
*Field-shifted → field match 25p* (common on PAL anime), *Interlaced → 50p* (QTGMC, smooth) or
*Interlaced → 25p*. The field order is detected from the picture itself, since file flags are often wrong.
Dot crawl cleaning is NTSC-only.

## Composite artifacts

Dot crawl (a crawling checkerboard on edges) and rainbows (colour fringes) come from composite-video crosstalk in
the master. They flip sign every frame.

| Setting | Meaning |
|---|---|
| Dot crawl, Rainbows | Off / Light / Normal / Strong. **Normal** = motion-compensated cancellation before IVTC + averaging after it (recommended). Light works on still areas only; Strong is for very heavy discs. |
| AI cleanup | **Precise temporal** (5 frames, default) or **Precise** (single frame) removes dots and rainbows with a neural network; **Off** uses the classic filters only |
| Composite decode | re-encodes the picture as a composite signal and decodes it again with a 3D comb filter. **Off is recommended**: it can shift colour and add halos on most masters. |

Auto measures how strongly the picture flips from frame to frame and sets the levels. About 1.0 = clean,
1.5+ = visible, 2.5+ = heavy.

Jaggies baked into a field-based master (stair-stepped edges, e.g. Shin Hakkenden) are a different artifact and
aren't removed here.

## Compression

**MPEG repair** (BlockNet): Off / Light / Normal. Repairs the 8-px block grid, mosquito noise around lines and
blocky, smeared colour. It undoes compression and isn't a denoiser: film grain stays. Auto measures the block grid;
nearly every DVD lands on Light or Normal.

## Halos

Bright or dark rims next to outlines from analog edge enhancement, ringing and echoes.

* **Method**: **AI (HaloNet v3)** handles rims beside, above and below edges, one-sided rims, ringing and short
  echoes. **Classic** (DeHalo_alpha style) clamps the overshoot.
* **Strength**: 1.0 is the default; above 1 adds part of a second pass.

Halo-free discs are left as they are; edge widths stay at the disc's own (no softening).

## Colour alignment

DVD colour has half the resolution of the picture and is often shifted.

| Setting | Meaning |
|---|---|
| Shift → right, Shift ↓ down | moves the colour onto the outlines, in luma pixels (+ = right / down). Auto measures it. |
| Bleed fix | **AI ChromaNet** (best), strong (2 passes), light (60 %), the classic *Rebuild* filter, or *AWarp* (fast, mild) |
| Clean white / black | removes the pink / green cast that thin white and black detail (lyrics, eye whites, outlines) picks up from neighbouring colours. On by default; saturated colours and pale surfaces aren't touched. |

## Temporal stabilizer

See [[Temporal stabilizer]].
