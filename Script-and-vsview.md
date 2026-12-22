# Script and vsview

## The script behind your settings

Everything the app does is a VapourSynth script. **</> Script** on the Filtering page shows it.

* While it says **from settings**, it follows every change you make.
* When you type in it, it becomes **edited** and is used as it is. **Rebuild from settings** throws your edits away.
* **Check** runs it and shows errors.
* **Save .vpy…** saves it. It is short: the video on one line, the settings you changed, one line per step.
* You can also load a `.vpy` you wrote yourself. It runs as written, with the sound and subtitles of the open source.

A saved script runs in any VapourSynth program:

```
vspipe -c y4m script.vpy - | ffmpeg -i - out.mkv
```

On a computer without EVA toolkit it needs the `eva` package: [[EVA in your own scripts]].

## vsview

**Open in vsview** opens the video in [vsview](https://github.com/Jaded-Encoding-Thaumaturgy/vs-view), a frame-accurate viewer with one tab for the
source, one for the result and more to compare. It reloads by itself when you change a setting.

vsview is optional (700 MB). Tick it in *Settings > Dependencies*.

## AviSynth

A code step can hold an AviSynth script instead of Python. The first line says so. `last` is the picture of the chain:

```
# AviSynth script
AssumeTFF()
src = last
clean = src.TComb(mode=0)
return clean.TDeint(mode=1, type=2, full=true, tryWeave=false)
```

* **AviSynth+ (64-bit)** is needed: your own, or tick it in *Settings > Dependencies* (19 MB).
* Put 64-bit plugins and `.avsi` files into `my_filters\avisynth`. AviSynth's own plugin folder works too.
* The picture is 8-bit, because most AviSynth plugins need that. `# AviSynth script - keep bit depth` in the first line keeps 10 or 16 bit.
* To deinterlace inside the script, put the step directly after *Telecine & interlacing* and switch on **Do the IVTC myself**. The script then gets the
  interlaced picture.
* Errors show AviSynth's own message with the line number.
