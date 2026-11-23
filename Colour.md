# Colour

Colour correction runs **after** every repair and the stabilizer, and **before** resizing. With every control at
its default the stage is skipped and the picture is bit-identical. *Before* in the preview is never corrected.

## Automatic

* **Auto colour** measures the darkest and brightest tones and moves the black point only when it's clear:
  nothing darker than 20 anywhere (a washed-out master), or a real part of the picture below legal black. It also
  switches on *Clipped colour → Compress* when 1 % or more of the pixels are out of the screen's range.
* **Auto white balance** removes a colour cast.
* **Reset all** puts every control back.

## Controls

| Group | Controls |
|---|---|
| Levels & tone | Black point, White point, Contrast, Midtones (gamma), **Shadow lift** (brightens only the dark tones) |
| Colour wheels | Shadows (lift) / Midtones (gamma) / Highlights (gain): drag the dot to tint that range; the slider under each wheel makes it brighter or darker |
| Colour | Saturation, **Vibrance** (boosts weak colours more than strong ones), Hue, Temperature (blue ↔ amber), Tint (green ↔ magenta), Shadow colour, **Clipped colour** |
| Curves | Master, Red, Green, Blue. Click to add a point, drag it, double-click to remove it. |
| LUTs | **+ Add LUT…** loads `.cube` files (3D or 1D) with a strength (mix) slider; applied last |

Every slider has a value box; double-click a slider to reset it.

### Clipped colour

A DVD can store colours stronger than a screen can show (deep reds and blues). On screen they're cut off at the
limit and their detail goes flat.

* **Compress** keeps brightness and hue and squeezes only the excess saturation smoothly into the last part of
  the range. Colours inside the limit aren't touched.
* **AI rebuild** (ClipNet) is for colour that was already cut off *before* the disc or capture was made. It
  estimates the lost gradation from the channels that didn't clip. Auto never selects it.

## Adjustment layers

**+ Adjustment layer** adds a correction that applies to part of the timeline only. Use **Split at playhead** to
cut it, and **+ Track** to stack several. Useful for a scene that needs its own correction.

## Scopes

Waveform, RGB parade, vectorscope (with 75 % targets and the skin-tone line) and histogram of the frame shown.
They refresh with every change.
