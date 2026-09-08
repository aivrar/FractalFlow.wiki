# Files and recovery

This page is the map of on-disk state, plus the few recovery steps that are safe.


## Layout beside the exe

| Path | What |
|---|---|
| `Fractalflow.exe` | Self-contained GUI + CLI. Share this file by itself. |
| `ffmpeg.exe` | Optional offline encoder companion. Video encoding can also install ffmpeg on demand. |
| `data\fractalflow.db` | SQLite library: params, hearts, compositions, render history. |
| `data\config.json` | Settings from **Resources** (CPU workers, GPU enablement, **Keep PNG frame sequence**, preview profiles, …). |
| `data\logs\fractalflow-YYYYMMDD.log` | Daily logs. |
| `data\thumbs\` | Thumbnail cache. Reproducible; still protected portable state. |
| `data\composition-assets\` | LUT files captured at **Save composition**. |
| `data\clip-studio-edits.json` | Per-clip Clip Studio drafts. |
| `data\shader-lab\library-v1.json` | Saved Shader Lab project library; include it in backups. |
| `data\video-module-drafts\` | Procedural workspace drafts (`psychedelia-live.json`, `animation-lab.json`, `shader-lab.json`). |
| `data\procedural-creation-jobs.ui.json` | Durable Auto/procedural UI jobs (recovered after restart). |
| `output\` | User-created render and export artifacts. Never treat as a disposable test cache. |
| `output\<name>_id<NNNN>\` | One job: `frame_*.png` (if kept), video file, snapshots. |

Overrides:

- `FRACTALFLOW_DATA_DIR`
- `FRACTALFLOW_OUTPUT_DIR`

A portable test build under `portable-test\` uses `portable-test\data` and `portable-test\output` next to that exe.

## Back up and restore a complete project

1. Cancel or finish active jobs, close the GUI, and stop any API server using the same library. This avoids copying a SQLite database while it is changing.
2. Copy the **entire data folder** and the output folders you want to keep to a separate backup location. If environment overrides are set, back up those actual paths. Include any SQLite `-wal`/`-shm` companion files if present; do not copy only `fractalflow.db` from a live session.
3. Preserve `composition-assets`, Clip Studio and procedural drafts, shader libraries, and job registries with that data folder. A composition's name alone is not its complete saved state.
4. Keep external clips, audio, imported shader dependencies, and original assets referenced outside these folders. Some drafts and jobs retain absolute paths; moving folders does not guarantee those references are rewritten.
5. To restore, close FractalFlow and preserve the current installation's data before replacing it with the backup. Restore the matching assets and media, then open a saved composition, check its layers and motion, and make a short test render before a long export.

Copying only `Fractalflow.exe` creates a fresh installation; it does not transfer your library. Retaining PNG frames provides a lossless source for comparison and re-export, but can require much more disk space than the encoded video.

## Known limits (usage)

- 2D formulas do not fuse inside Formula mix; they composite as layers.
- Dedicated / path-traced / offline 3D formulas are not Formula mix slots even though they are 3D.
- KIFS IDs `300–316` are all available as formulas; only `300–310` participate in Formula mix. Heavier KIFS/DIFS `311–316` use the dedicated tier-2 renderer.
- Some simulation/grid formulas are bounds-fit and can look static under camera motion; animate their own parameters.
- First render on a fresh shader/driver cache can be slower than later runs.
- **GPU concurrency** is user-controlled. If another app is using a GPU, disable that GPU on **Resources** before rendering.
- Live WebView2 previews may use the system-selected GPU. Eligible exact exports use verified enabled-GPU workers; temporal/history-dependent output stays ordered. NVENC adapter selection controls encoding separately.

## Recovery

**Inspect processes**

```powershell
Get-Process -Name FractalFlow,testhost -ErrorAction SilentlyContinue
```

Stop only a confirmed stuck Fractalflow/test process. Do not kill every `dotnet` process on the machine.

**Build an updated portable executable from source**

```powershell
.\scripts\publish-release.ps1
```

The release script writes a fresh folder under `dist`. To upgrade an existing portable installation, close the app and replace only its executable. Keep the existing `data`, `output`, and optional `ffmpeg.exe`.

**Reset thumbnail cache**

Close Fractalflow. `data\thumbs` is reproducible. Remove it only when diagnosing a confirmed cache problem.

**Reset settings**

Back up `data\config.json` before removing it. Next launch recreates defaults and will show **Welcome to FractalFlow** / **First-run setup** again if first-run was stored there.

**Never** delete the whole `data` tree as a generic recovery step. That wipes hearts, compositions, drafts, and job registries.

**Stuck procedural job**

Cancel from **Auto** → **Build queue** (**Cancel selected** / **Cancel all**) or from the workspace **Cancel render**. Failed/cancelled procedural jobs remove incomplete video and PNG transactions. Classic **Render** tab jobs keep resume behavior (retry reuses existing frames).

**Invalid Shader Lab library file**

Quarantined automatically; Videos still opens. Delete or fix the quarantined file under the shader library path if you want it gone.

**WebView2 missing after an OS change**

Launch Fractalflow. If first-run is already complete but procedural tabs fail, install **WebView2 Evergreen** from Microsoft, then restart. The Welcome window’s **Get from Microsoft** / **Re-check** path is the same installer.

## Logs

When something fails, start with today’s log:

`data\logs\fractalflow-YYYYMMDD.log`

Clip Studio **Activity** and Render **Render activity** also name the GPU route and the error line; copy those into a bug report along with the log.

## Where to go next

- New machine: [Welcome and launch](01-welcome-and-launch)
- First clip: [Explore](03-explore) → [Compose](05-compose) → [Render](06-render) → [Clip Studio](08-clip-studio)
- Hardware: [Resources](12-resources)
- Batch / remote: [Auto Builder](13-auto-builder), [API Lab](14-api-lab), [CLI and API](15-cli-and-api)
