# Export

The **Deliver** page.

![The Deliver page](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g08-deliver.png)

## Video

| Encoder | Good for |
|---|---|
| **x264** | the default. Plays everywhere |
| x265 | smaller files, slower |
| SVT-AV1 | the smallest files, for new players |
| NVENC H.264 / HEVC / AV1 | fast, on an NVIDIA card |
| ProRes | editing programs |
| FFV1, Ut Video | without any loss, for more processing later. Big files |

For a DVD with x264, **quality (CRF) 14 to 18** can hardly be told from the original; lower is better and bigger. Use tune *animation* for cartoons and
**10-bit** for smoother gradients.

## Sound and file

* All sound tracks are **copied untouched**, with their languages. You can also convert them to FLAC, AAC or Opus.
* Subtitles, chapters and fonts are copied.
* **Folder** is `restored` next to the source, unless you change it.
* **Name pattern** (with several episodes): `{name}` is the file's name, `{n}` the episode number.

## The queue

* **Add to the queue** only adds the ticked episodes. Nothing runs until you press **Start queue** in the **Queue** tab. So you can set up several
  videos one after the other and start them all in the evening.
* **Add and start** adds them and starts the queue at once.

![Three videos wait in the queue](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g14-queue.png)

The app checks first: does the file already exist, do two episodes have the same name, is the drive nearly full? You choose *Keep both*,
*Replace* or *Cancel*.

Every job keeps the settings it was added with. What you change afterwards is not in it: remove the job and add the episode again.

**While the queue runs** you can open other files and discs, import a title and set up the next video. *Add to the queue* then puts it behind
the other jobs. *Auto*, *Analyze* and *Play* wait until the export is done. *Stop* ends the job that runs, and the queue pauses.

**When the queue is finished** the PC can sleep, hibernate or shut down. Choose it above the jobs; you have 60 seconds to cancel.

A waiting queue is kept when you close the app, and never starts by itself.

While it is written, a file is called `….part.mkv`. It gets its real name when it is complete, so a file without `.part` is always whole.

## The checks at the end

The app compares the sound of the finished file with the source at five points, and writes the result into the log. *0.0 ms* is exactly in sync.
*Inconclusive* means those points were silent; that is not an error.

## Variable frame rate

With **VFR 24/30p** ([[Repair]]), film parts have 24 and video parts 30 frames a second in one file, with exact times. Modern players handle
that. If you want to process the frames in another program, export **FFV1** and put the times back afterwards with the `timecodes.txt` from the episode's work
folder:

```
mkvmerge -o out.mkv --timestamps 0:timecodes.txt -A processed.mkv -D Episode_01.mkv
```

## Pictures

A still image is saved as a 16-bit PNG, never over the original.
