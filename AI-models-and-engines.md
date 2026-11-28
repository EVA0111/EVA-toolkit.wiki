# AI models and engines

**+ Add a model** (Filtering tab) adds an AI upscale / restore model: `.onnx`, `.pth` or `.safetensors` (anything
spandrel can load: ESRGAN, Compact, SPAN, FDAT, DAT…). The model shows as a compact node: drag it by its whole header
to place it, or onto the Timeline to run it on a range.

## Shipped models

The zip contains upscale models by [evana01](https://huggingface.co/evana01) in `models\upscale` (listed
automatically): **2xGTv6-cel**, **2xGTv5-cel**, **2xGTv5-digipaint**, **2xGTv4-250k**, **2xGTv4.5** and
**1xGTv4.5s**. They are for **non-commercial** use; the v4 and v6-cel models also forbid derivatives (see
`models\upscale\README.txt`). Static and dynamic ONNX versions are on the model pages. Your own model folders are
added in the model window.

## Engines (TensorRT)

With **Settings → Run on → TensorRT** a model is compiled into an *engine* for your GPU and frame size. The
**model library** of each model lists the engines already built, so you do not build them again:

* every engine's size, precision, build time and shape, and which one the node uses;
* **Pick** an engine, **Edit…** the build settings, **Build** a new one (a progress bar shows the phases and the
  time; **Stop** cancels), **Delete** old ones;
* a model that cannot be built at a precision is remembered, and the app falls back.

Engines live in `engines\`; deleting that folder only means they are rebuilt on first use.
