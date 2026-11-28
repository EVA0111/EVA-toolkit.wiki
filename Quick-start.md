# Quick start

From a DVD to a finished `.mkv`. The same thing with pictures: [[Guide]].

## 1. Open a source

Drop it on the window, or **Open file…** (`.iso`, `.mkv`, `.vob`, `.mpg`, `.ts`, `.mp4`, `.mov`, `.avi`, `.webm`, images) or
**Open DVD / Blu-ray folder…**. For a disc pick a title (the longest is selected) and import it: it is copied
losslessly to an `.mkv` with every audio and subtitle track and the chapters. Episodes are suggested from the
chapters; **One episode** takes the whole title. See [[Source and episodes]].

## 2. Filtering

Press **Analyze** in *Telecine & interlacing*: it decides progressive / telecined / interlaced, VFR / CFR / 60p, field
order and the repairs. Then press **Auto** on the other groups you want (Composite artifacts, Compression, Halos,
Colour alignment, Crop, Stabilizer). Look at the preview (**Before / After / Split**) and adjust by hand. See [[Repair]].

Want to decide yourself? Press **✕** on a step to delete it, or **Delete all steps**, and build your own chain with
**+ Add a filter** (the [[Filter library]]) or **+ Add a model** ([[AI models and engines]]).

## 3. Colour *(optional)*

**Auto colour** and **Auto white balance**, then wheels, curves, LUTs and adjustment layers. See [[Colour]].

## 4. Deliver

Choose an encoder (x264 by default), quality, audio and the output folder, press **Add episode to the queue**, and
start the **Queue**. The log ends with the sound and picture sync checks. See [[Export]].

> **Tip:** with *auto-save* on (View menu) your settings come back when you open the same file again. **Presets**
> save one episode's settings for the whole series; **Copy settings to all** applies them to every episode.
