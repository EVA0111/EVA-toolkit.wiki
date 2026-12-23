# Repair

The **Filtering** page is one list of steps. They run from top to bottom. Each step has a name, a line that says how it is set, and an
**Auto** button (*Telecine & interlacing* has **Analyze**). Click a step to open it. A green edge means it is on.

![The step list](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g02-opened.png)

## Working with the list

* **Auto** measures your video, sets the step and writes in green what it found. You can change everything afterwards.
* **Move** a step by its ⠿ handle. *Telecine & interlacing* and *Composite artifacts* always run first.
* **Delete** a step with the ✕ that appears when the mouse is on it. **Restore** brings it back.
* **+ Add** puts in a filter, an AI model or your own code ([[Filter library]], [[AI models and engines]]). Each one is a step of its own: drag
  it where it should run, switch it off, or open its **⋯** menu to change, duplicate, rename or remove it.
* **Applies to: Ranges** runs a step on parts of the video only. You can also drag it onto the Timeline ([[Timeline and ranges]]).
* **Find a setting** searches all three pages and the Settings.

A new video starts with every AI step off.

## Telecine & interlacing

Film on an NTSC disc is stored as interlaced video at 29.97 frames a second. This step gives the 24 film frames back.

| Setting | What it does |
|---|---|
| Picture | *Progressive* leaves the frames alone. *Interlaced / telecined* matches the fields. **Analyze** decides by looking at the picture |
| Frame rate | **CFR 24p**: film at a constant 23.976. **VFR 24/30p**: film parts at 24, true video parts (credits, effects) at 30. **60p**: for shows shot on video |
| Field order | top or bottom field first |
| Combing repair | for frames that stay combed after matching. **NNEDI3** is recommended. **Thorough** also finds faint combing at cuts, in pans and in credits, and is slower. **Bwdif** is softer, **Strong** more sensitive |
| Unmatched frames | frames where the second field doesn't exist, often at cuts. **AI (CombNet)** or **NNEDI3 + Bwdif** rebuild only the combed areas |
| ICP fix | for discs with colour ghosts behind moving things. **Analyze** switches it on when it finds them |
| Anti-aliasing | smooths stair-steps: on rebuilt areas only, on the whole picture, or on thin sloped lines only |
| Blend removal | for sources with double pictures, made by a bad standards conversion: a nearby clean frame, or a new one made from its neighbours |

*Small combing*, *Field jitter*, *Analog dropouts*, *Video overlays* and *Replaced frames* are explained in [[Laserdisc and tape]]. **Replaced
frames** helps with DVDs too: press `X` on a broken frame.

**Fine-tune** has the limits of the field matching. The two most useful:

* **Video threshold**: raise it to 2 to 4 when film parts are kept at 30p and judder.
* **Combed pixels per block (MI)**: raise it (100 to 160) when clean frames get softer, lower it (40 to 60) when combing stays.

**PAL (25 fps)** has its own choices: *Progressive* (nothing to do), *Field-shifted* (fields matched, common on anime), *Interlaced to 50p*
and *Interlaced to 25p*. The field order is measured, because the flags on PAL discs are often wrong.

## Composite artifacts

Dots that crawl along edges and rainbow colours on fine patterns come from composite video, where brightness and colour shared one cable.

| Setting | What it does |
|---|---|
| Dot crawl, Rainbows | Off, Light, Normal, Strong |
| AI cleanup | **Precise temporal** looks at 5 frames. **Precise single-frame** looks at one; use it if the other leaves ghosts. **Off** uses the classic filters only |
| Composite decode | makes the composite signal again and separates it better. *Off* is recommended: on most discs it shifts colour or adds light halos |

Jagged lines that are part of the master are something else; try *Anti-aliasing*. Dot crawl cleaning is for NTSC only.

## Compression

Repairs 8-pixel blocks, noise around lines and blocky colour. **Auto** switches it on only where the block grid can really be seen. It also
softens film grain, so leave it off when you don't need it.

* **Model**: **Detail** keeps grain and fine lines. **Smooth** gives a softer, cleaner picture and takes more grain away.

## Halos

Bright or dark rims beside outlines, ringing, and the dark third line that some discs have outside the halo.

* **Method**: **AI**, or **Classic**, a filter without AI.
* **Model** (for AI, one choice for *Halos* and *Colour alignment*):
  * **RepairNet Detail** keeps grain and fine lines. It removes halos and colour bleed in the same pass.
  * **RepairNet Smooth** does the same, and also smooths blocks and noise, with some grain and fine detail.
  * **HaloNet + ChromaNet** are two separate models. Slower when both are on.

  ![The Model menu in the Halos step](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g13-model-choice.png)

* **Strength** 1 is normal.

## Colour alignment

A DVD stores colour at half size, and it often sits beside the lines.

| Setting | What it does |
|---|---|
| Shift → right, Shift ↓ down | moves the colour, in pixels. **Auto** measures it |
| Bleed fix | takes back colour that runs over the lines. **AI RepairNet** is best; the *Rebuild* filter and *AWarp* work without AI. **Model** is the same choice as under *Halos* |
| Clean white / black | takes the pink or green tint out of text, eye whites and outlines |
| Colour steadying | see [[Laserdisc and tape]] |

## The other steps

* [[Temporal stabilizer]]: flicker, boiling and wobbling lines
* [[Crop and size]]: black borders, aspect ratio, output size, sharpening
* **Film grain**: a filter you add, see [[Filter library]]
