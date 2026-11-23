# DVD Restore

**DVD Restore** is a Windows app that restores NTSC and PAL DVDs, other video files and still images: anime,
cartoons and live action. It undoes what the DVD's mastering and the MPEG encoder did to the picture, then
encodes and muxes the result with all audio and subtitle tracks.

> **Version 0.1 alpha.** It works on the discs it was tuned on and passes its own self-test, but expect rough
> edges. Reports with a short sample are welcome in [Issues](https://github.com/EVA0111/DVDRestore/issues).

## Start here

* **[[Installation]]**: download, first start and the Dependencies window
* **[[Quick start]]**: from a disc to a finished file in six steps

## The steps of the window

| Step | What you do there |
|---|---|
| [[Source and episodes]] | open an ISO, a `VIDEO_TS` folder, a video file or an image; pick the title; cut episodes |
| [[Repair]] | telecine and interlacing, dot crawl and rainbows, MPEG blocking, halos, colour shift and bleed |
| [[Temporal stabilizer]] | steady flicker, boil and line wobble (part of Repair) |
| [[Colour]] | levels, colour wheels, curves, LUTs, adjustment layers, scopes |
| [[Crop and size]] | crop, aspect ratio, output size, resizer, sharpening |
| [[Script and vsview]] | the VapourSynth script behind your settings; frame-accurate preview |
| [[Export]] | encoder, quality, audio, file names, the queue and the sync check |

## Reference

* [[Settings and engines]]: PyTorch or TensorRT, engine builds, the temporary folder
* [[Troubleshooting]]: common problems and what to do
* [[Folders and portable use]]: what is where, moving the app, updating, removing it
* [[Building from source]]: running from the code and making the release zip

## What makes a DVD look bad (and what fixes it)

| You see | Cause | Fixed in |
|---|---|---|
| Juddering pans, combing on moving edges | 3:2 pulldown / interlacing | Repair → Telecine & interlacing |
| Crawling checkerboard on edges, colour fringes ("rainbows") | composite-video crosstalk in the master | Repair → Composite artifacts |
| 8-px blocks, mosquito noise around lines | MPEG-2 compression | Repair → Compression |
| Bright or dark rims beside outlines, echoes | analog edge enhancement / ringing | Repair → Halos |
| Colour sitting off the lines, smeared colour | chroma delay and low colour resolution | Repair → Colour alignment |
| Flicker, boiling still areas, wobbling lines | per-frame noise and filtering | [[Temporal stabilizer]] |
| Washed-out or crushed blacks, colour cast | mastering | [[Colour]] |
