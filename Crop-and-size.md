# Crop and size

## Crop

**Auto** finds black borders and the dark edge lines of analog masters. You can also type left, right, top and bottom.

The shape of the picture stays right: the display size and all square-pixel sizes are calculated from the cropped picture.

## Shape and size

| Setting | What it does |
|---|---|
| Aspect ratio | **From the disc**, 4:3, 16:9 or your own (1.85, 2.35, 16/10 …) |
| Size | **Keep 720x480 / 720x576** leaves the size as it is on the disc; the player stretches it. Or square pixels: SD, 540p, 720p, 1080p, or your own |
| Resizer | how the picture is scaled. Used only when the size changes, or after an AI upscale |

**Which resizer?** *Spline36* is a good default. *NNEDI3 + Spline36* is best for enlarging drawings without an AI model. *Spline64*, *Lanczos* and
*Bicubic Catmull-Rom* are sharper, *Bicubic Mitchell* and *Hermite* softer. The *EWA* ones run on the graphics card and draw smooth
diagonals.

## Sharpen & lines

Sharpening for brightness and colour, and **line darkening** for pale outlines. It runs after resizing. Use a little; the repairs already keep
the sharpness of the disc.
