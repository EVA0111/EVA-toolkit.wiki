# Building from source

## Run from the code

You need Python 3.12, Node.js (for Electron), a *full* ffmpeg build (with the DVD-Video reader) and MKVToolNix.

```powershell
git clone https://github.com/EVA0111/EVA-toolkit.git
cd DVDRestore\app
npm install
cd ..
python -m pip install -r core\requirements.txt
app\node_modules\electron\dist\electron.exe app
```

ffmpeg / ffprobe and `mkvmerge` are found on PATH, in `C:\ffmpeg\bin`, in the usual MKVToolNix folder, or in
`runtime\ffmpeg\` and `runtime\mkvtoolnix\`.

`core\requirements.txt` pins the exact versions the release was tested with. PyTorch comes from the PyTorch
index (CUDA 13) and TensorRT from NVIDIA's index; the file sets both.

## Self-test

```powershell
python tools\selftest.py
```

## Make the release

```powershell
python tools\build_portable.py dist\DVDRestore-v0.1-alpha --zip
```

This writes the release folder and `EVAtoolkit-v0.42-alpha.zip`:

* `EVA toolkit.exe`: compiled from `tools\launcher.cs` with the C# compiler that comes with Windows
* `app\`, `core\`, `models\`, `runtime\electron\`, `portable.json`, `README.md`, `Self-test.bat`

At the end it scans the copy for personal paths, user names and e-mail addresses.

`--full` also copies this PC's Python, ffmpeg and MKVToolNix into `runtime\`, for an offline copy (about 8 GB).

## Layout of the code

| Path | What |
|---|---|
| `app/main.js` | Electron main process: starts the backend, dialogs, the Dependencies window |
| `app/deps.js` | the Dependencies installer (what is needed, where it comes from, checks) |
| `app/renderer/` | the window (`index.html`, `app.js`, `styles.css`) and `deps.html` |
| `core/server.py` | backend: JSON-line RPC with the window |
| `core/runner.py` | probing, disc titles, import, export, mux, sync check |
| `core/vsgraph.py` | the processing chain (builds the VapourSynth graph) |
| `core/ustab.py` | the Universal temporal stabilizer |
| `core/*net.py` | the neural network wrappers (HaloNet, ChromaNet, BlockNet, CombNet, AANet, ClipNet …) |
| `core/nnbackend.py` | PyTorch / TensorRT backend |
| `models/` | weights (+ network code some of them need) |
| `tools/` | `selftest.py`, `build_portable.py`, `launcher.cs`, `make_icon.py` |

## Licence

GPL-3.0. See [`LICENSE`](https://github.com/EVA0111/EVA-toolkit/blob/main/LICENSE).
