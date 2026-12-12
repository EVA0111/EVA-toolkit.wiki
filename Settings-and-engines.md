# Settings and engines

Open **⚙ Settings** (bottom left).

## Neural models: Run on

| Choice | What it means |
|---|---|
| **PyTorch** | runs the networks directly. Starts immediately. |
| **DirectML** | for AMD and Intel graphics cards (and any DirectX 12 GPU). Pick the card in the same place. Each network is exported to ONNX once per picture size and kept in `engines\`. Slower than TensorRT. |
| **TensorRT** | NVIDIA only, faster: each network is compiled into an *engine* for your GPU and frame size. The first use of a model at a new size builds its engine (a minute or two, once); it's kept in `engines\` and reused. |

If a model can't be built as a TensorRT engine at a precision, that is remembered and the app falls back
automatically, so a failed build isn't retried on every start.

The badge in the top bar shows where the models run.

## Temporary files

Work files (per-source analyses, job files) go into `temp\` next to the app by default. **Change…** moves them
(e.g. to a fast SSD), **Default** goes back, **Open** shows the folder, **Clear…** deletes them.

It's safe to delete `temp\` and `engines\` while the app is closed. They're made again when needed: the first
preview of a source repeats its analysis, and TensorRT engines are rebuilt on first use.

## Dependencies

**Settings → Dependencies → Open Dependencies…** opens the window from [[Installation]] at any time: check the
components, repair one, add the optional vsview, or change the graphics card the packages are installed for.

## Updates

**Check now** (*Settings → Updates*), and a check a few seconds after every start (switch it off with *Check for updates when
EVA toolkit starts*), ask GitHub for the latest release: one plain request, nothing about you is sent.

* **No newer version:** a line says *You have the latest version*.
* **A newer version:** a dialog tells you the version, whether it is a small update or the full one (with the size), the
  release notes, and lets you choose: **Update now**, **Later** (the start-up check does not ask again for that version;
  **Check now** always does) or **What's new** (opens the release page).

**Update now** works like the update of any Windows app: EVA toolkit closes and a small window, **EVA updater**, shows a
progress bar while it waits for the app to close, downloads, unpacks and installs the new files over the folder, and then
starts EVA toolkit again by itself. **Cancel** (before the install step) or an error shows the reason and starts the old
version again. Your settings, `runtime\python`, `engines\`, `temp\` and your own filters stay. If an export or the queue is
running, the app asks you to finish it first.

When only the program changed, the download is a **small code update** (a few MB); when models, plugins, Electron or the runtime
changed it is the full zip. It only works in the portable copy (the zip), not when the app runs from the source folder.

For release makers: `tools\build_portable.py --zip` also writes `EVAtoolkit-<version>-code-b<BASE>.zip` (upload it next to the full
zip) and compiles `EVA updater.exe` from `tools\updater.cs`. Bump `BASE` in the script whenever models, plugins, Electron or the
runtime change; a copy with the same base takes the small zip, any other copy takes the full one.
