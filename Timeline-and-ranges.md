# Timeline and ranges

The **Timeline** under the preview shows the episode as a filmstrip with a timecode ruler.

| Tool | Key | Does |
|---|---|---|
| Selection | V | click a part, drag its edges |
| Razor | C | cut at the click |
| Ripple | R | cut and close the gap |
| Hand / Zoom | H / Z | move / zoom the view |

* **Del** cuts the selected part out (again: brings it back); **Q / W** cut from the edit before to the playhead /
  from the playhead to the next edit; **Ctrl+K** makes an edit at the playhead; **↑ / ↓** jump between edits.
* Export joins the kept parts exactly (each part is checked for sync, then appended).
* **TC / FR** (click the big timecode) switches between timecode and frames.

## Run a step or filter on a part only

Drag a step, a filter or a model from the Filtering list onto the Timeline: it runs only on that **range**, which you
can move and stretch. A new range is 1/30 of the episode long. Each range keeps its own settings.

## Adjustment layers

**+ Colour adjustment layer** adds a layer on the Timeline (and LUT layers for `.cube` files): a colour correction for
that part only, with its own opacity. See [[Colour]].
