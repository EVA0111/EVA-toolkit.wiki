# Quick start

From a DVD to a finished `.mkv`, using the steps down the left side of the window.

## 1. Source

* **Open file…**: an `.iso` image, a video file (`.mkv`, `.m2v`, `.vob`, `.mpg`, `.ts`, `.mp4`, `.mov`, `.avi`,
  `.webm`) or a still image (`.png`, `.jpg`, `.tif`, `.bmp`, `.webp`). You can also drag a file onto the window.
* **Open DVD folder…**: a `VIDEO_TS` folder or the folder that contains it.

For a disc, pick a title (the longest one is selected for you) and press **Import title**. The title is copied
losslessly to an `.mkv`, keeping every audio and subtitle track and the chapters.

Episodes are suggested from the chapters. Check their start and end times, or use **One episode** for the
whole title. See [[Source and episodes]].

## 2. Repair

Each group has its own **Auto** button, which measures the source and sets that group for you:

* **Telecine & interlacing**: frame rate (VFR or CFR), combing repair
* **Composite artifacts**: dot crawl, rainbows
* **Compression**: MPEG repair
* **Halos**
* **Colour alignment**: colour shift and bleed
* **Temporal stabilizer**

Run the Autos, then look at the preview (**Before / After / Split**) and adjust by hand where you like.
See [[Repair]] and [[Temporal stabilizer]].

## 3. Colour *(optional)*

**Auto colour** fixes black and white points and clipped colour; **Auto white balance** removes a colour cast.
Everything else (wheels, curves, LUTs) is up to you. See [[Colour]].

## 4. Crop & size

**Auto** finds black borders. Choose the output size: *Keep* (anamorphic 720×480 / 720×576) or a square-pixel
size up to 1080p, and a resizer. See [[Crop and size]].

## 5. Script *(optional)*

Shows the VapourSynth script built from your settings. You can check it, change it or save it. See
[[Script and vsview]].

## 6. Export

Pick an encoder (x264 by default), the quality and the output folder, then press **Export**. Selected episodes
go into the queue. When an episode is done, the log shows the audio sync check. See [[Export]].

> **Tip:** settings stay for the next file from the same folder, so a whole series needs setting up only once.
> **Copy settings to all** (Source step) applies one episode's settings to every episode.
