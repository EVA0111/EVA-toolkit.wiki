# Temporal stabilizer

Part of the [[Repair]] step. A stabilizer steadies what changes from frame to frame without belonging to the
picture: flicker, "boiling" in still areas, wobbling lines and shimmering detail.

## Methods

| Method | Best for |
|---|---|
| **Universal** (recommended, chosen by Auto) | every kind of shot. Fades, cuts, flashes, zooms and credits are recognised, so the picture is never dragged into the next frame. Steadies held drawings and still backgrounds and leaves motion alone. Light / Normal / Strong. |
| Steady plus | the steadiest result for cartoons: motion-compensated averaging + fine detail + still smoothing + a motion-aware still lock |
| Steady chain | the same chain without the motion-aware lock; good for grainy film |
| TTempSmooth | crawl and flicker |
| Temporal fix (guided) | line wobble and shimmer |
| TemporalFix AI | line wobble (TensorRT model) |
| TemporalFix classic | the CPU version |
| MC degrain | motion-compensated denoise |

**Strength** is Light / Normal / Strong for most methods.

## How Universal works

Universal averages each frame with its motion-compensated neighbours, but only where they really show the same
thing. Two checks protect the picture:

* every neighbour has to match the current frame closely in its own area, or it isn't used there;
* still areas are smoothed over a longer stretch only when the shot truly holds still. Fades, flashes and cuts
  are detected, so a fade's changing brightness isn't averaged away.

Example: a held drawing on the *SCA* disc boiled at 2.81 (measure of frame-to-frame change in still areas) and
was steadied to 0.67 by Universal, while fades and moving shots kept their detail.

## When to leave it off

* **Still images**: there's nothing to steady (Auto switches it off).
* If you use another tool for temporal smoothing later in your workflow.
