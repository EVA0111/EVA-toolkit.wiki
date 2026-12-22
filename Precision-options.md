# Precision options

With **TensorRT** (NVIDIA), one AI model can be calculated in several ways. Some are faster, some are closer to the original. The Models window
lists up to eight, measures them **on your own video**, and you choose.

![Measured options](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g09-models.png)

## The short version

1. **+ Add > AI model**, press ▸ on the model.
2. Press **Measure all options**. This builds an engine for each one and takes some minutes, once per model and picture size.
3. Take the one marked **Suggested**: the fastest one that stays within 0.1 of 255 levels of the original on average.
4. Not sure? **Compare on this frame** shows all of them side by side, where they differ most. **Show the differences** makes them stronger.

![Compare on this frame](https://raw.githubusercontent.com/EVA0111/EVA-toolkit/main/docs/guide/g10-compare.png)

If you choose nothing, **Automatic** does it for you: *Fastest* when its picture is close enough to the original, else *Balanced*, else *Exact*.

## The options

| Option | How it calculates | Use it for |
|---|---|---|
| **Fastest** | FP16 everywhere | models that don't mind; often it is all you need |
| **Balanced** | FP16, the sensitive maths in FP32 | models that *Fastest* changes. Nearly as fast |
| **Fine** | Balanced, and the last layers in FP32 | a little closer to the original |
| **Extra fine** | Fine, and the running sums in FP32 | closest of the mixes |
| **High** | FP32, calculated the fast way (TF32) | full precision, faster than *Exact* |
| **Exact** | full FP32 | the original; the others are compared with it |
| **BF16** | wider number range, coarser steps | models that turn black or broken in FP16 |
| **BF16 fine** | BF16, the last layers in FP32 | the same, a little closer |

An option that is slower *and* less exact than another one is hidden. **Show all mixes** brings it back. Some options don't exist for every model;
the list says why.

## Reading the numbers

* **Speed** is the model alone, in frames per second. The whole chain is slower.
* **Off the original** is the average difference to *Exact*, in steps of an 8-bit picture (0 to 255). **Worst 1 %** is where the largest
  differences begin.
* Below about **0.5 levels** you won't see a difference. **1 to 3 levels** can be visible in flat areas.

## Examples

Measured on an RTX 5070 Ti, 640×512, three frames of a real video, the model alone:

| Option | 2xGTv6-cel | Cellhell | AniSD (SPAN) |
|---|---|---|---|
| Fastest | 24 fps, 1.87 off | 101 fps, 0.36 off | 202 fps, 0.09 off |
| Balanced | **22 fps, 0.08 off** | **90 fps, 0.06 off** | not needed |
| Fine | 21 fps, 0.05 off | 85 fps, 0.04 off | 175 fps, 0.03 off |
| Extra fine | 20 fps, 0.04 off | 84 fps, 0.03 off | 166 fps, 0.02 off |
| High | 11 fps, 0.03 off | 64 fps, 0.02 off | 80 fps, 0.02 off |
| Exact | 8 fps | 54 fps | 67 fps |
| BF16 | 20 fps, 0.37 off | 84 fps, 0.28 off | 139 fps, 0.27 off |
| BF16 fine | 19 fps, 0.26 off | 79 fps, 0.14 off | 137 fps, 0.18 off |

Every model is different. That is why the app measures instead of guessing.

## Without TensorRT

DirectML (AMD, Intel) has only half (FP16) and full (FP32) precision. PyTorch chooses by itself.

## What the words mean

* **FP32** stores every number with about 7 digits. **FP16** has 3 to 4, needs half the memory and is much faster. Most layers are fine with it; long
  sums and some special maths are not.
* **BF16** has the range of FP32 but only 2 to 3 digits.
* **TF32** calculates FP32 numbers with shortened factors.
* The *mixes* keep FP32 only where a model needs it. The app finds those layers by itself.
