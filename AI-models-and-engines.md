# AI models and engines

**+ Add a model** (Filtering tab) opens the **model library**. It lists **ONNX** models (`.onnx`, from VapourKit,
chaiNNer, OpenModelDB…). The files of one model (a dynamic ONNX and static sizes) are **one row**.

* **Left column:** *All models*, *Favorites*, *Recently used*, your **groups** (click one to show only its models, drop
  rows on it to add them), a **1x / 2x** scale filter, and **Model folders** (add a folder or single files).
* **Table:** a row per model with its scale, its file formats and an **engine badge**: green = an engine is built for this
  video (precision and size shown), amber = built for other sizes, grey = built the first time it is used. Sort by name,
  scale, recently used or engine ready, or switch on **Engine ready**. Tick rows to **Add to group** or **Remove from
  library** several at once; **✕** on a row removes one (the file stays; **Show N hidden** brings it back).
* **Details pane:** tabs **Overview**, **Files** (the **Source** choice: *Automatic* or one specific file; remove from the
  library or delete the file), **Engines** and **Groups**, and an **Add** button that is always visible. Double-clicking a
  row adds it too.

The model shows in the chain as a compact node with a **Strength** slider and a **Colour fix** switch: drag it by its
whole header to place it, or onto the Timeline to run it on a range.

## Shipped models

The zip contains upscale models by [evana01](https://huggingface.co/evana01) in `models\upscale` (listed
automatically) as dynamic-size ONNX: **2xGTv6-cel**, **2xGTv5-cel**, **2xGTv5-digipaint**, **2xGTv4-250k**, **2xGTv4.5**
and **1xGTv4.5s**. They are for **non-commercial** use; the v4 and v6-cel models also forbid derivatives (see
`models\upscale\README.txt`). Static-size ONNX and `.safetensors` versions are on the model pages. Your own model
folders are added in the model window.

## Engines (TensorRT)

With **Settings → Run on → TensorRT** a model is compiled into an *engine* for your GPU and frame size. The
**model library** of each model lists the engines already built, so you do not build them again:

* every engine's size, precision, build time and shape, and which one the node uses (a fixed-size ONNX shows the
  model's own size);
* **Pick** an engine, **Edit…** the build settings, **Build** a new one (a progress bar shows the phases and the
  time; **Stop** cancels), **Delete** old ones, **Open engine folder** to see where they are kept;
* in the build command, `--shapes=input:1x3x540x720` with numbers builds exactly that input size (rounded up to
  multiples of 8; the picture is resized to it first); with letters (`1x3xHxW`) the size follows the picture;
* **BF16 cannot be built for these models.** The app then builds FP16 and, next to it, an FP32 engine to check the FP16
  one (FP32 is used if FP16 changes the picture too much). The status line says which precision was used.

Engines live in `engines\`; deleting that folder only means they are rebuilt on first use.
