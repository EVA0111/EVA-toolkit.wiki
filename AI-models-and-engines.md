# AI models and engines

**+ Add > AI model** opens the **Models** page: your upscale and restore models in one list.

![The Models window](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g09-models.png)

## Add models

Drop files or a folder on the app, or use **Add files…** and **Add a folder…**. The app checks each file once by itself: it reads the file and
sends a small test picture through it. The row then says one of these:

| The row says | Meaning |
|---|---|
| Engine ready | works, and the engine for this video is built |
| Works, not built yet | works; the engine is built on first use |
| Works, no TensorRT | works through ONNX Runtime or PyTorch, slower |
| Can't be used here | the reason is written next to it |

**What works**

* Files: `.onnx`, `.pth`, `.safetensors`, `.pt` (TorchScript), `.ckpt`, and DUAL models (`.safetensors`, NVIDIA only).
* Colour and greyscale models (a greyscale model works on the brightness; your colours stay), models with a noise level, models that take a
  second picture, video models that look at several frames, and models with one fixed size.

**What doesn't**: frame interpolation (RIFE), recurrent, inpainting and face models, networks the app doesn't know, and finished `.engine`
files of other programs (except DUAL engines that come with their `.json`).

**Where to find models**: [OpenModelDB](https://openmodeldb.info) has hundreds. Six by [evana01](https://huggingface.co/evana01) come with the
app: 2xGTv6-cel, 2xGTv5-cel, 2xGTv5-digipaint, 2xGTv4-250k, 2xGTv4.5 and 1xGTv4.5s. They are for **non-commercial** use, and some forbid changed
versions (see `models\upscale\README.txt`).

## Set up a model

Press ▸ on a row. Everything about the model is in one panel:

* **Speed and precision**: up to eight options, measured on your own video. See [[Precision options]].
* **Picture values**: what the check found. Change it when the test picture comes out black, white or washed out.
* **Colour order**: change it when red and blue are swapped.
* **Large pictures**: for models with one fixed size. **Tiles** cuts the picture into overlapping parts, **Resize to fit** resizes it to the model.
* **Test on this frame**: before and after of the frame you see, without adding the model.
* **Build engine now**: builds it at once instead of at the first preview.

Then press **+ Add**.

## The model in the list

Every model is a step of its own, marked *AI model*. Drag it where it should run.

![Models as steps](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g11-nodes.png)

* **Strength**: 100 % is the model's full result.
* **Keep my colours**: takes only the detail from the model; colour and brightness stay as they were.
* **Runs on**: what really runs the model. When TensorRT can't build it, the line says what is used instead.
* The **⋯** menu changes the model, opens its engine settings, duplicates, renames or removes it.

An upscale model makes the picture bigger. The output size is still set in **Shape and size** ([[Crop and size]]).

## Engines

With **TensorRT** (NVIDIA), a model is translated once for your graphics card and picture size. The result is called an *engine*. Building takes
from some seconds to a few minutes, then it is reused. Another picture size needs another engine.

Engines are kept in `engines\`. You can delete that folder while the app is closed; they are built again when needed.

**TensorRT command…** in the panel opens the full build settings, for people who know `trtexec`.

If the graphics card runs out of memory, the picture is run in overlapping tiles, and the size that worked is remembered.
