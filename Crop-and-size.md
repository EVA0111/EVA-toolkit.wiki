# Crop and size

## Crop

**Auto** finds black bars (letterbox, pillarbox, the 8-px side bars of most DVDs) and up to 4 more lines of dim
analog edge, rounded to even values. A typical DVD result is 12–18 px in total horizontally. You can set Left /
Right / Top / Bottom by hand.

The output keeps the correct shape: anamorphic files get the exact display size of the cropped picture, and
square-pixel sizes are computed from it (e.g. 1440×1080 becomes 1418×1080).

## Shape and size

| Setting | Meaning |
|---|---|
| Aspect ratio | **From the disc**, 4:3, 16:9 or Custom (1.85, 2.35, 16/10 …): the shape of the whole uncropped frame when shown |
| Size | **Keep** 720×480 / 720×576 (anamorphic), square pixels SD, 540p, 720p, 1080p, or **Custom** width × height. With *Keep shape* on the width follows the aspect ratio; off, any width is allowed and a note shows the stretch. |
| Resizer | see below |

### Resizers

| Resizer | Character |
|---|---|
| **Spline36** (default) | balanced |
| Spline64 / Spline16 | sharper / softer |
| Lanczos2 / 3 / 4 | sharp, slight ringing |
| Bicubic Catmull-Rom, Bicubic sharp | sharp |
| Bicubic Mitchell, B-spline, Hermite | soft, no ringing |
| Bicubic with your own b / c | b 0 / c 0.5 = Catmull-Rom |
| Robidoux (normal / sharp / soft) | balanced, low ringing |
| Magic Kernel Sharp 2021 / 2013 | sharp, clean |
| **NNEDI3 + Spline36** | edge-directed doubling first: best for upscaling line art |
| **EWA Lanczos / EWA Lanczos sharp / EWA Robidoux sharp** | circular (2D) filters on the GPU: smooth diagonals |
| Bilinear, Point | for special cases |

## Sharpen & lines

Luma and chroma sharpening (method, radius) and **Line darkening** for thin, faded outlines. Use them sparingly:
the repairs already keep the disc's own sharpness.

## Order of Colour and Crop & size

The two steps can be **dragged** in the left rail to swap their processing order.
