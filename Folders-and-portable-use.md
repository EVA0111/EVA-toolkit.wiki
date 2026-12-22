# Folders and portable use

```
EVA toolkit.exe      starts the app
Self-test.bat        checks that this PC can run every step
app\                 the window
core\                the engine
models\              the AI models that come with the app
my_filters\          your own filters and plugins
runtime\             Electron, Python with its packages, ffmpeg, MKVToolNix
engines\             built engines                 (can be deleted)
temp\                analyses, logs, work files     (can be deleted)
settings.json        your settings
```

* **Move it** whenever you want: to another folder, drive or PC. Everything is found next to `EVA toolkit.exe`. Another graphics card builds its own engines.
* **Free some space** while the app is closed: delete `engines\` or `temp\`. They are made again when needed, which costs time on the next start of a
  video.
* **Back up** `settings.json` and `my_filters\`.
* **Remove it** by deleting the folder.

Finished videos are never in these folders, unless you chose one as output folder.
