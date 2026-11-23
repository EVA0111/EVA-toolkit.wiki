# Source and episodes

## What you can open

| Source | How it's handled |
|---|---|
| `.iso` image, `VIDEO_TS` folder | the disc's titles are listed (length, chapters, audio and subtitle languages). **Import title** copies the chosen title losslessly to `<disc name>_import\title_NN.mkv`: video with its pulldown flags, all audio and subtitle tracks, exact chapters. No ripping software is needed. |
| `.mkv`, `.m2v`, `.vob`, `.mpg`, `.ts` | opened directly. NTSC or PAL is detected automatically. |
| `.mp4`, `.mov`, `.avi`, `.webm`, HD files | opened directly. Progressive video (23.976p, 24p, 25p, 50p, 60p) is recognised: no IVTC, its own frame rate is kept. |
| still images | `.png`, `.jpg`, `.tif`, `.bmp`, `.webp`; processed like a short clip and saved as a **16-bit PNG** |

Output goes to a `restored\` folder next to the source unless you choose another folder in [[Export]].

### "No titles found" on a disc

The disc reader is part of ffmpeg's *full* build. If your copy has a different ffmpeg, the app says
*"This ffmpeg cannot read DVDs"*: open **Dependencies** and let it install ffmpeg again. See [[Troubleshooting]].

## Episodes

A title often holds several episodes. They're suggested from the chapter layout (openings, endings + previews,
cold opens):

* **Detect from chapters**: suggest again
* **One episode**: the whole title as one episode
* **Duplicate** / **Remove**: edit the list
* Start and end are `h:mm:ss.sss`. Select the episodes you want to process.

Every episode keeps its own settings. **Copy settings to all** copies the current episode's settings to the
others.

## Trimming

Below the preview, the **trim** controls set an in and out point (**Set**), and **Undo trim** removes them.
This is handy for test exports of a short part.

## Collect report

**Collect report** (bottom left) measures the current source and saves a zip with the measurements, sample frames,
short clips, your settings and the log. Attach it to an [issue](https://github.com/EVA0111/DVDRestore/issues)
when something looks wrong. It contains frames of your video, so look inside before sharing it publicly.
