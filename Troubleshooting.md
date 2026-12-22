# Troubleshooting

## Starting and installing

**"EVA toolkit is running from inside the zip file"**
Unpack the whole zip first (right-click, *Extract All*).

**"Parts of EVA toolkit are missing next to this file"**
Unpack the download again and keep all folders together.

**The Dependencies window seems to hang**
The package row downloads up to 5.3 GB. While its clock and the line below change, it is working. If it fails, press **Download and install** again;
finished parts are kept.

**"Not enough free space on this drive"**
The first install needs about 9 GB on the drive the app is on. Move the folder to another drive if you like.

**"Your NVIDIA driver is too old"**
Update it to 580 or newer from [nvidia.com/drivers](https://www.nvidia.com/drivers), then start again.

**"… is too old for this choice"**
GeForce GTX 10 and older cards can't use the NVIDIA packages. Choose **DirectML** in the *Graphics card* row.

**The Dependencies window opened after an update**
The new version needs a package you don't have yet. Press **Download and install**; only that part is downloaded.

## Speed

**The first preview or export takes long**
With TensorRT, each model builds an engine once for each picture size. VFR videos are also analysed once. Both are kept.

**Everything is very slow**
Look at the badge at the top. If the models run on the processor, open *Settings*: choose TensorRT for NVIDIA, DirectML for AMD and Intel. Also check that
the *Graphics card* in *Settings > Dependencies* fits your card.

**An AI model is too slow**
Measure its [[Precision options]]. *Balanced* is often about twice as fast as *Exact*.

## Picture

**Film parts judder**
Set *Fine-tune > Video threshold* to 2 to 4 in *Telecine & interlacing*, or use *CFR 24p*.

**Combing is left**
Set *Combing repair* to **Thorough**. For single spots like mouths, switch on **Small combing**. For one broken frame press `X`. More in [[Laserdisc and tape]].

**Clean frames got softer**
Raise *Fine-tune > Combed pixels per block (MI)* to 100 to 160.

**A model gives a black, white or washed-out picture**
Open the model in the Models window and change **Picture values**. When red and blue are swapped, change **Colour order**. When it is black only with
TensorRT, choose *Exact* or *BF16* under **Speed and precision**.

**A model says "Can't be used here"**
The reason is next to it. The list of what works is in [[AI models and engines]].

## Discs and files

**"No titles found" on a disc**
The disc may be damaged or copy-protected. Copy it to an `.iso` or a `VIDEO_TS` folder with your usual program first.

**"This ffmpeg cannot read DVDs"**
Your own ffmpeg is used and lacks the disc reader. Let *Settings > Dependencies* install ffmpeg.

**The sound check says "inconclusive"**
The five points were silent or had a steady tone. That is not an error.

**A file ends with `.part.mkv`**
The export was stopped before it was complete. Delete it and export again.

## Still stuck?

**Help > Report a problem…** makes a small zip with the log, your settings and a screenshot. Open an
[issue](https://github.com/EVA0111/EVA-toolkit/issues), attach it, and write what you expected to see. Look inside the zip first: it can contain
frames of your video.
