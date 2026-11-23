# Export

## Video

| Encoder | Use |
|---|---|
| **x264 (H.264)** | default; plays everywhere |
| x265 (HEVC) | smaller files at the same quality, slower |
| SVT-AV1 | smallest files, modern players |
| NVENC H.264 / HEVC / AV1 | encoded on the NVIDIA GPU: fast |
| ProRes | for editing |
| FFV1 lossless, Ut Video lossless | for further processing (e.g. an AI upscale), large files |

Depending on the encoder: **Preset**, **Tune**, **Rate control** (quality / CRF or bitrate), **Bit depth**
(8 / 10 bit), **Chroma** (4:2:0 …), **Keyframe interval** and **Extra arguments** passed to the encoder.

## Audio & file

* **Audio**: by default every audio track is **copied bit-exact** (no re-encode), with its language. You can
  re-encode it instead (codec and bitrate).
* Subtitle tracks, chapters and font attachments are copied too.
* **Folder**: where finished files go (`restored\` next to the source by default). **Open folder** shows it.
* **Name pattern** (with several episodes): `{n}` = episode number, `{name}` = source name, e.g. `{name} - {n}`.

## Queue

**Export** adds the selected episodes to the queue and works through them. **Stop** cancels the current one. The
log (**Log ▴**) shows progress and each step.

## Variable frame rate (VFR)

With *Frame rate: VFR* (see [[Repair]]), film parts are 23.976 fps and video parts 29.97 fps in one file. The
`.mkv` carries the exact timestamps; every modern player handles it.

For a later frame-by-frame process (AI upscaling): export **FFV1**, process the frames, then remux with the
`timecodes.txt` from the episode's work folder:

```
mkvmerge -o out.mkv --timestamps 0:timecodes.txt -A upscaled.mkv -D Episode_01.mkv
```

## Audio sync check

After muxing, the first audio track is compared with the source at five points. The log shows the offsets
(*0.0 ms* = exact). *"Inconclusive"* only means those spots were silent or a steady tone, so it isn't an error.

## Images

A still image is exported as a **16-bit PNG**.
