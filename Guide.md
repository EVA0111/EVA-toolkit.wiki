# Guide

From a disc to a restored file. The pictures show a drawn test clip with typical DVD faults, not a film.

> You don't have to know every setting. Press **Analyze** and the **Auto** buttons, compare before and after, and change only what you
> don't like.

## 1. Open a video

Drop a file on the window, or press **Open file…** or **Open DVD / Blu-ray folder…**. DVDs (`.iso`, `VIDEO_TS`), Blu-ray folders, video files
and pictures work.

![The start page](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g01-start.png)

A disc shows its titles first. The longest one is selected; press **Import title**. The app copies it without any loss to an `.mkv`.
Long titles are split into **episodes** by their chapters. **One episode** takes the whole title. More: [[Source and episodes]].

## 2. The window

* **Top:** the three pages, in order: **Filtering**, **Colour**, **Deliver** (keys `1` `2` `3`).
* **Left:** *Media* (the file and its episodes) and *Presets*.
* **Middle:** the picture, and the **Timeline**, **Queue** and **Log** under it.
* **Right:** the settings of the page you are on.

A new video starts with every AI step off. Nothing is changed and no engine is built until you say so.

**NVIDIA card?** Open **⚙ Settings** and set *Run on* to **TensorRT**. It is about twice as fast as PyTorch, which is set at the start.

## 3. Press Analyze

On **Filtering**, press **Analyze** at *Telecine & interlacing*. It looks at the picture and finds out whether the video is progressive,
telecined film or real interlaced video. It sets the frame rate, the field order and the repairs.

## 4. Press Auto on the other steps

Press **Auto** on the steps you want: *Composite artifacts*, *Compression*, *Halos*, *Colour alignment*, *Crop* and *Temporal stabilizer*.
Each one measures your video, sets itself and writes in green what it found. A step your video doesn't need stays off.

![After Analyze and Auto](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g02-opened.png)

Click a step to open its settings. The steps run from top to bottom. What each setting does: [[Repair]].

![One step open](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g03-step.png)

## 5. Compare

**Before**, **After**, **Split** and **Side by side** are above the picture. Click the picture to zoom in there. The arrow keys go one frame
back or forward, `Space` plays.

![Split view](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g06-split.png)

To compare two settings, press **+ Snapshot**, change something, then choose **A / B**.

## 6. Add more (optional)

**+ Add** opens a list with a filter, an AI model or your own code. What you add becomes a step of its own that you can drag to another place.

![The filter window](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g05-library.png)

To run a step on only one scene, drag it onto the Timeline. More: [[Filter library]], [[AI models and engines]], [[Timeline and ranges]].

## 7. Colour (optional)

**Auto colour** repairs black and white levels and colour casts of the transfer. Wheels, curves, LUTs and layers are for your own look.
More: [[Colour]].

![The Colour page](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g07-colour.png)

## 8. Deliver

Choose an encoder (x264 is a good start), the quality and the folder, and press **Add and start**. With **Add to the queue** the video only
waits: add more videos, then press **Start queue** in the **Queue** tab. The app checks first whether a file would be overwritten or the drive
is nearly full.

![The Deliver page](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g08-deliver.png)

At the end the log shows the sound check: *0.0 ms* means exactly in sync. More: [[Export]].

## A whole series

Set up one episode, then **Copy settings to all**, or save them as a **Preset** for the next disc. Settings are also kept for each file and
come back when you open it again.

## Something looks wrong?

**Help > Report a problem…** writes one small zip with the log, your settings and a screenshot for an
[issue](https://github.com/EVA0111/EVA-toolkit/issues). Look inside before you share it: it can contain frames of your video.
See also [[Troubleshooting]].
