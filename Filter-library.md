# Filter library

**+ Add > Filter** opens the library: more than 450 filters in one list you can search.

![The filter window](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g05-library.png)

* **Left:** *Suggested* (what is often used at this place), *Favorites*, *Recent*, then groups by what a filter does.
* **▸** on a row opens its description, its settings and a before / after of the frame you see.
* **+ Add** puts it into the list. The window stays open, so you can add several.
* **⧉** makes it a window of its own, for example for a second monitor.
* Tags show where a filter comes from (*EVA*, *vs-jetpack*, a plugin) and whether it runs on the *GPU*.

Each filter becomes a step of its own. Drag it where it should run, or onto the Timeline to run it on one part. Its **⋯** menu has *Change
filter…*, *Duplicate*, *Rename* and *Remove*.

## Where the filters come from

* **EVA**: the app's own steps, for example a second halo removal after an upscale.
* **vs-jetpack**: denoise, dehalo, anti-aliasing, scaling, masks and more.
* **VapourSynth plugins**: 75 come with the app, each one tested.
* **Your own**: see below.

**Show untested filters** also lists filters that need a second clip or something else the app can't give by itself.

## Film grain

**Film grain (GrainSynth)** adds grain measured from real film scans, by [bendel](https://github.com/bendelmusic/misc/releases/tag/filter).

* **Grain**: *Soft*, or *Strong, harsh*. **Strength** 1 is as strong as the film it was measured from.
* **Pattern**: another number gives another random pattern. The same number always gives the same grain.
* It always runs last, at the final size. The picture under it is not changed.
* Grain needs a higher bitrate: expect files about twice as big.

## Your own filters

**New custom filter > Open editor** takes a few lines of VapourSynth Python. `clip` comes in, `clip` goes out:

```python
clip = core.std.BoxBlur(clip, hradius=1, vradius=1)
```

*Save as my filter* in the step's **⋯** menu keeps it in the library.

You can also put files into `my_filters\` in the app folder:

* a `.py` file: every function whose first argument is the clip becomes a filter, its other arguments become settings;
* VapourSynth plugins (`.dll`) into `my_filters\plugins\`;
* AviSynth plugins and `.avsi` files into `my_filters\avisynth\` ([[Script and vsview]] explains AviSynth code).

Three stabilizers for shaking pictures come this way: **Stab**, **Steady camera** and **Stab, repeated**.

An update keeps the files you put into `my_filters\`.
