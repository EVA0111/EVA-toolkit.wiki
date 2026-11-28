# EVA toolkit

**EVA toolkit** (formerly DVD Restore) is a Windows app that restores NTSC and PAL DVDs, other video files and still
images: anime, cartoons and live action. It undoes what the DVD's mastering and the MPEG encoder did to the picture,
lets you add any VapourSynth filter or AI model, then encodes and muxes the result with all audio and subtitle tracks.

> **Version 0.3 alpha.** It works on the discs it was tuned on and passes its own self-test, but expect rough
> edges. Reports are welcome in [Issues](https://github.com/EVA0111/EVA-toolkit/issues); **Help → Report a problem**
> in the app builds the report.

## Start here

* **[[Guide]]**: the easy guide, with pictures
* **[[Installation]]**: download, first start and the Dependencies window
* **[[Quick start]]**: from a disc to a finished file

## The window

The three tabs at the top are the steps: **Filtering → Colour → Deliver**. The preview is in the middle, the
Timeline under it, Media and Presets on the left.

| Where | What you do there |
|---|---|
| [[Source and episodes]] | open an ISO, a `VIDEO_TS` folder, a video file or an image; pick the title; cut episodes |
| [[Repair]] (Filtering) | the steps: telecine and interlacing, dot crawl and rainbows, MPEG blocks, halos, colour alignment, crop, stabilizer, size, sharpen; delete them or add your own |
| [[Filter library]] | 450+ filters: VapourSynth plugins, vs-jetpack, the app's stages, your own code |
| [[AI models and engines]] | your upscale / restore models, their TensorRT engines, the shipped evana01 models |
| [[Timeline and ranges]] | razor, cuts, run a step on a part of the video, adjustment layers |
| [[Temporal stabilizer]] | steady flicker, boil and line wobble |
| [[Colour]] (Colour tab) | levels, wheels, curves, LUTs, adjustment layers, scopes |
| [[Crop and size]] | crop, aspect ratio, output size, resizer, sharpening |
| [[Script and vsview]] | the VapourSynth script behind your settings; frame-accurate preview |
| [[Export]] (Deliver tab) | encoder, quality, audio, the queue and the sync checks |

## Reference

* [[Settings and engines]]: PyTorch or TensorRT, engine builds, updates, the temporary folder
* [[Troubleshooting]]: common problems and what to do
* [[Folders and portable use]]: what is where, moving the app, updating, removing it
* [[Building from source]]: running from the code and making the release zip

## What makes a DVD look bad (and what fixes it)

| You see | Cause | Fixed in |
|---|---|---|
| Juddering pans, combing on moving edges | 3:2 pulldown / interlacing | Telecine & interlacing (press **Analyze**) |
| Crawling checkerboard on edges, colour fringes ("rainbows") | composite-video crosstalk in the master | Composite artifacts |
| 8-px blocks, mosquito noise around lines | MPEG-2 compression | Compression |
| Bright or dark rims beside outlines, echoes | analog edge enhancement / ringing | Halos |
| Colour sitting off the lines, smeared colour | chroma delay and low colour resolution | Colour alignment |
| Flicker, boiling still areas, wobbling lines | per-frame noise and filtering | [[Temporal stabilizer]] |
| Camera shake, film-gate weave | old transfers | **Stab** / **Steady camera** in the [[Filter library]] |
| Washed-out or crushed blacks, colour cast | mastering | [[Colour]] |
