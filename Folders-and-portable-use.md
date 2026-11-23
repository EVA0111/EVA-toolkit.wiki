# Folders and portable use

```
DVD Restore.exe      starts the app
Self-test.bat        checks this PC can run every stage
portable.json        marks the copy as portable (it uses only its own runtime\ folder)
app\                 the window (Electron) and the Dependencies window
core\                the engine (Python + VapourSynth); requirements.txt = exact package versions
models\              the trained networks
runtime\electron\    Electron (comes with the zip)
runtime\python\      Python + PyTorch, TensorRT, VapourSynth   } installed by the
runtime\ffmpeg\      ffmpeg, ffprobe                            } Dependencies window
runtime\mkvtoolnix\  mkvmerge                                   } on first start
engines\             TensorRT engines (cache, made on first use)
temp\                work files (cache)
settings.json        your settings
```

## Portable

Everything is found relative to `DVD Restore.exe`, so you can move or copy the folder to another place, drive or
PC at any time. On every start the app:

* makes `engines\`, `temp\` and `runtime\` again if they were deleted;
* checks Python, the package list, ffmpeg and MKVToolNix;
* opens the Dependencies window if something is missing or outdated.

## Safe to delete (while the app is closed)

* `temp\`: costs a re-analysis the next time a source is opened
* `engines\`: TensorRT engines are rebuilt on first use (a minute or two per model and size)

Your finished videos are never in these folders.

## Not portable on purpose

`portable.json` tells the app to use only its own `runtime\`. Without it (e.g. running from the source code) the
app uses the Python, ffmpeg and MKVToolNix installed on the PC.
