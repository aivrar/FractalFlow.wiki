# FractalFlow usage manual

This is the full A-to-Z usage manual for the FractalFlow Windows app. It is written from the shipped window titles, tab headers, button labels, and section names in the current build.

FractalFlow is a fractal video studio. You generate and heart **seeds** on **Explore**, combine them into a timed **composition** on **Compose**, render frames and video on **Render**, then review, retime, and restyle the result on **Videos**. **Auto** can generate that pipeline for you. **Resources** controls GPUs, CPU workers, and the global final-output policy.

Typical path:

```text
Welcome / first-run setup
        ↓
Explore  →  Seed fine tune  →  heart a seed
        ↓
Compose  →  Save composition
        ↓
Render   →  Render queue / Render selected
        ↓
Videos   →  Clip Studio (trim, effects, export)
        ↘  Live FX (Psychedelia Live) / Generator Lab (Animation Lab) / Shader Lab
           (procedural clips that also land in the Video library)
```

You can also drive the same saved objects from the command line or the HTTP **api** server. See [CLI and API](15-cli-and-api).

Read the Markdown pages below on GitHub. For an offline browser edition with chapter navigation and full-size screenshots, download the manual ZIP from [Releases](https://github.com/aivrar/FractalFlow/releases), extract it, and open `index.html`.

<p><img src="https://raw.githubusercontent.com/wiki/aivrar/FractalFlow/images/fractal-animation.gif" width="420" alt="Native fractal animation"> <img src="https://raw.githubusercontent.com/wiki/aivrar/FractalFlow/images/generator-lab.gif" width="420" alt="Generator Lab animation"></p>

## Start here

New users: follow [First-video workflows](17-first-video-workflows). For a saved composition that renders differently, start with [Matching Compose to Render](06-render#match-the-saved-compose-view) and [Troubleshooting](18-troubleshooting).

The manual includes real screenshots captured from the portable app on September 8, 2026. Click an image to open the original resolution. The [screenshot index](https://github.com/aivrar/FractalFlow/blob/main/manual/screenshots/README.md) includes every captured view. Demonstration work used an isolated library and output folder; examples show this machine's available hardware.


## Pages


| Page | What it covers |
|---|---|
| [Welcome and launch](01-welcome-and-launch) | Starting `Fractalflow.exe`, the **Welcome to FractalFlow** / **First-run setup** window, **WebView2 Evergreen**, ffmpeg |
| [Main window](02-main-window) | Title bar, the six main tabs, how work moves between them |
| [Explore](03-explore) | **Generate seeds**, **Formula family**, **Guided starter renders**, seed cards |
| [Seed fine tune](04-seed-fine-tune) | The **Seed fine tune** window: parameters, color, lighting, saved seed animation |
| [Compose](05-compose) | Hearted seeds, formula mix vs composite layers, camera, parameter animation, **Save composition** |
| [Render](06-render) | **Render setup**, **Render queue**, progress, Auto activity |
| [Videos](07-videos) | **Video library** and the four workspaces |
| [Clip Studio](08-clip-studio) | Playback, trim, speed, ping-pong, post effects, **Save export** |
| [Psychedelia Live](09-psychedelia-live) | Live FX catalog, generate/mutate, **Exact output**, **Render final output** |
| [Animation Lab / Generator Lab](10-animation-lab) | The Videos workspace whose switcher reads **Generator Lab** (engine name **Animation Lab**) |
| [Shader Lab](11-shader-lab) | **Twigl Lab**, **Shadertoy Lab**, import, compile, **Render final output** |
| [Resources](12-resources) | **CPU workers**, **GPU concurrency**, **Final output**, **Keep PNG frame sequence** |
| [Auto Builder](13-auto-builder) | **Create automatic video**, **Generate one**, **Queue batch**, **Build queue** |
| [API Lab](14-api-lab) | In-app HTTP workbench that mirrors the external **api** contract |
| [CLI and API](15-cli-and-api) | Runnable `catalog`, `render`, `clips`, `automation`, `procedural`, and `api` recipes |
| [First-video workflows](17-first-video-workflows) | Guided native, recipe, procedural, and Auto workflows; animation clocks |
| [Troubleshooting](18-troubleshooting) | Preview/render differences, missing assets, animation, performance, and recovery |
| [Files and recovery](16-files-and-recovery) | `data/`, `output/`, logs, stuck processes, resetting caches |

![Explore: formula selection, guided starters, and seed cards.](https://raw.githubusercontent.com/wiki/aivrar/FractalFlow/images/03-explore.png)

*Explore: formula selection, guided starters, and seed cards.*
