# Building from source

## Run it from the code

You need Windows, Python 3.12, Node.js, a *full* ffmpeg build (with the DVD reader) and MKVToolNix.

```powershell
git clone https://github.com/EVA0111/EVA-toolkit.git
cd EVA-toolkit\app
npm install
cd ..
python -m pip install -r core\requirements.txt
app\node_modules\electron\dist\electron.exe app
```

ffmpeg and `mkvmerge` are found on PATH, in `C:\ffmpeg\bin`, in the usual MKVToolNix folder, or in `runtime\ffmpeg\` and `runtime\mkvtoolnix\`.
`core\requirements.txt` has the exact versions a release is tested with.

## Test

```powershell
python tools\selftest.py
```

It makes its own short test videos and checks every step on them.

## The code

| Path | What it is |
|---|---|
| `app/main.js`, `app/deps.js`, `app/update.js` | the program around the window: engine start, Dependencies, updates |
| `app/renderer/` | the window. `app.js` is the main part, `modellib.js` the Models window, `nodes.js` the steps you add, `timeline.js` the Timeline |
| `core/server.py` | answers the window |
| `core/runner.py` | opening, import, export, sync checks |
| `core/vsgraph.py` | builds the VapourSynth chain from the settings |
| `core/ldtools.py` | the laserdisc and tape tools |
| `core/ustab.py` | the Universal stabilizer |
| `core/anymodel.py`, `core/aiupscale.py` | read, check and run your AI models |
| `core/mixes.py`, `core/enginetest.py` | the precision options and their measuring |
| `core/nnbackend.py`, `core/*net.py` | the app's own networks on PyTorch, TensorRT and DirectML |
| `core/eva/` | the `eva` package |
| `models/` | network weights |
| `tools/` | self-test, release build, starter and updater |

## Make a release

1. Set the version in `app/package.json`. It is written nowhere else.
2. Write what is new into `docs/releases/<tag>.md`. This becomes the text of the release page; the app's update window shows its first lines.
3. When models, plugins, Electron or packages changed, raise `BASE` in `tools/build_portable.py`. Copies with the same base get the small update, all
   others the full one.
4. Push, then push the tag:

   ```powershell
   git tag v1.2-alpha
   git push origin v1.2-alpha
   ```

GitHub builds the zip files and the `eva` package and publishes the release. Changing a file in `docs/releases/` later updates the text of its release.

To build it on your own PC:

```powershell
python tools\build_portable.py dist\EVAtoolkit-test --zip
python tools\build_package.py
```

## Licence

MIT, see [LICENSE](https://github.com/EVA0111/EVA-toolkit/blob/main/LICENSE). Plugins and some models have their own licences.
