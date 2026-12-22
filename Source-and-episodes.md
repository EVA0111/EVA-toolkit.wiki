# Source and episodes

## What you can open

| Source | What happens |
|---|---|
| `.iso`, `VIDEO_TS` folder, Blu-ray `BDMV` folder | the titles are listed with length, chapters and languages. **Import title** copies the one you choose without loss to an `.mkv`: video with its flags, all sound and subtitle tracks, exact chapters |
| `.mkv`, `.m2v`, `.vob`, `.mpg`, `.ts` | opened directly; NTSC or PAL is recognised |
| `.mp4`, `.mov`, `.avi`, `.webm`, HD files | opened directly. Progressive video keeps its own frame rate |
| `.png`, `.jpg`, `.tif`, `.bmp`, `.webp` | treated like a short clip and saved as a **16-bit PNG** |

Copy-protected discs can't be read. Damaged frames are found while opening and replaced by a neighbour, so one bad spot doesn't stop
the export.

Finished files go into a `restored` folder next to the source, unless you choose another one on the [[Export]] page.

## Episodes

A title often holds several episodes. The app suggests them from the chapters.

* **Detect from chapters**: suggest again
* **One episode**: the whole title
* **Duplicate**, **Remove**: change the list
* **Start / End**: type a time (`h:mm:ss.sss`), or the chapters it runs *from* and *to* in the line below
* In the **Chapters** list, **Start**, **End** and **Split** change the selected episode at that chapter

Tick the episodes you want to export. Every episode has its own Filtering and Colour settings; **Copy settings to all** gives them all
the settings of the episode shown.

To shorten an episode, set **IN** and **OUT** under the picture. **Undo trim** brings the old ends back.

## Settings that come back

With *View > Auto-save settings* on, the settings of a file return when you open it again. *View > Forget the saved settings of this
source* starts it fresh. **Presets** (left side) keep settings for other files, *File > Save workflow…* writes them to a file.
