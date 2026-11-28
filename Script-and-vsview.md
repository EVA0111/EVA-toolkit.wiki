# Script and vsview

## Script step

Everything EVA toolkit does is a **VapourSynth** script built from your settings. The Script step shows it:

* **Check**: runs the script and reports errors
* **Rebuild from settings**: throws away hand edits and builds it again
* **Save .vpy…**: saves it to run outside the app

A saved script runs on its own:

```
vspipe -c y4m script.vpy - | ffmpeg -i - ...
```

## Preview

The built-in preview has **Before / After / Split** (drag the divider), zoom **Fit / 1:1 / 2x–4x** (click the
picture to zoom there), a frame slider, ◀ ▶ and playback. **VFR preview** shows the real VFR frames and timing.

## vsview (optional)

**Preview in vsview** opens the script in [vsview](https://github.com/Jaded-Encoding-Thaumaturgy/vs-view), a
frame-accurate viewer with tabs to compare the stages frame by frame. It follows your changes live.

vsview isn't installed by default (it's about 700 MB). Add it in the **Dependencies** window: tick *Also install
vsview* and press **Install vsview**.
