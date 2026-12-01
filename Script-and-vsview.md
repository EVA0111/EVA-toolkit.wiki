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

## AviSynth scripts

The **AviSynth code** node (*Add a filter*, library group *Your own filters*) holds a plain AviSynth script. The first line `# AviSynth script`
tells EVA it is AviSynth, not Python. `last` is the picture of the chain; end with `return clip`, or just let the last line be the result.

```
# AviSynth script
AssumeTFF()
src = last
clean = src.TComb(mode=0)
work = clean.TDeint(mode=1, type=2, full=true, tryWeave=false)
return work
```

* **AviSynth+ (64-bit)** must be available: installed on the PC, or downloaded in the **Dependencies** window (*Also download AviSynth+*, 19 MB, portable).
* **Plugins and functions:** AviSynth+'s own plugin folders work as usual. More 64-bit plugins (`.dll`) and `.avsi` files go in
  `my_filters\avisynth` (a whole collection can be copied in; 32-bit DLLs, runtime DLLs and other files are ignored).
* **Bit depth:** the picture is 8-bit by default, because most AviSynth plugins (TComb, TDeint ...) need that. Write
  `# AviSynth script - keep bit depth` as the first line to keep 10/16-bit.
* **Deinterlacing or IVTC inside the script:** put the node in the *Telecine & interlacing* group and switch on **do the IVTC myself**: the script
  then gets the raw interlaced picture and its frame rate is the export's rate.
* **Errors** show AviSynth's own message and the line of your script.
* **Memory:** at most three AviSynth environments stay open; each frame cache is limited to 1200 MB (`SetMemoryMax` in the script changes it).

