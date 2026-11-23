# Settings and engines

Open **⚙ Settings** (bottom left).

## Neural models: Run on

| Choice | What it means |
|---|---|
| **PyTorch** | runs the networks directly. Starts immediately. |
| **TensorRT** | faster: each network is compiled into an *engine* for your GPU and frame size. The first use of a model at a new size builds its engine (a minute or two, once); it's kept in `engines\` and reused. |

If a model can't be built as a TensorRT engine at a precision, that is remembered and the app falls back
automatically, so a failed build isn't retried on every start.

The sidebar badge (above *Collect report*) shows where the models run.

## Temporary files

Work files (per-source analyses, job files) go into `temp\` next to the app by default. **Change…** moves them
(e.g. to a fast SSD), **Default** goes back, **Open** shows the folder, **Clear…** deletes them.

It's safe to delete `temp\` and `engines\` while the app is closed. They're made again when needed: the first
preview of a source repeats its analysis, and TensorRT engines are rebuilt on first use.

## Dependencies

The **Dependencies** button (bottom left) opens the window from [[Installation]] at any time: check the
components, repair one, or add the optional vsview.
