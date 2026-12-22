# EVA toolkit

EVA toolkit is a Windows app that restores DVDs, laserdisc and tape captures, other video files and still images: anime, cartoons and
live action. It repairs what the disc's mastering and the MPEG encoder did to the picture, runs any VapourSynth filter or AI model you
add, and saves the result with all sound and subtitle tracks.

![The window with a DVD open](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g02-opened.png)

## Start here

1. [[Installation]]: download and first start
2. [[Guide]]: from a disc to a finished file, with pictures
3. [[Troubleshooting]]: when something doesn't work

## What is wrong with your picture?

![Before and after, enlarged](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/before-after.png)

| You see | Where it comes from | Step |
|---|---|---|
| Combing on moving edges, juddering pans | film stored as interlaced video | Telecine & interlacing: press **Analyze** ([[Repair]]) |
| Dots crawling along edges, rainbow colours on fine lines | composite video | Composite artifacts ([[Repair]]) |
| 8-pixel blocks, noise around lines | MPEG-2 compression | Compression ([[Repair]]) |
| Bright or dark rims beside outlines | sharpening on analog machines | Halos ([[Repair]]) |
| Colour beside the lines, smeared colour | half-size, shifted colour | Colour alignment ([[Repair]]) |
| Flicker, boiling still areas, wobbling lines | noise that changes every frame | [[Temporal stabilizer]] |
| Sideways jitter, short streaks, line patterns | laserdisc or tape | [[Laserdisc and tape]] |
| Grey blacks, colour cast | the transfer | [[Colour]] |
| Shaking picture | old film transfers | **Stab** or **Steady camera** in the [[Filter library]] |

## All pages

**The window:** [[Source and episodes]] · [[Repair]] · [[Temporal stabilizer]] · [[Laserdisc and tape]] · [[Crop and size]] · [[Colour]] ·
[[Timeline and ranges]] · [[Export]]

**Filters and models:** [[Filter library]] · [[AI models and engines]] · [[Precision options]]

**Scripts:** [[Script and vsview]] · [[EVA in your own scripts]]

**Reference:** [[Settings and engines]] · [[Folders and portable use]] · [[Building from source]]

What changed in each version is on the [Releases page](https://github.com/EVA0111/EVA-toolkit/releases).
