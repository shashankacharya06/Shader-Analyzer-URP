# Shader Analyzer (URP)

**Find out which materials are too expensive for your target platform, and see it painted right in the Scene view.**

Shader Analyzer scores every material from 0 to 100 for the platform you build for (PC, Mobile, WebGL, VR, iOS), colors your Scene view with a cost heatmap, explains what to fix, and exports reports you can run in CI. It is editor-only: nothing is added to your build.

![Unity 6+](https://img.shields.io/badge/Unity-6000.0%2B-black?logo=unity)
![URP 17](https://img.shields.io/badge/URP-17.0-blue)
![License: MIT](https://img.shields.io/badge/License-MIT-green)
![Version](https://img.shields.io/badge/version-3.2.0-orange)

## Features

- **Per-platform cost score (0-100)** for PC / Console, Mobile, WebGL, VR and iOS. Switching platform re-scores instantly, no rescan needed.
- **Scene heatmap**: objects are painted by material cost. Click an object to jump to its material and see why it costs what it does.
- **"What to fix"** panel with plain-language advice, biggest problems first.
- **Texture memory estimate** that follows each platform's real import settings (format, Max Size, mips, Read/Write) without switching your Build Target.
- **Texture view** that counts every texture once and shows which materials use it, plus a texture audit log.
- **Deep check**: compiles the selected material's shader for your platform and reports whether it compiles, how many textures it reads, and compiled code size.
- **SRP Batcher verification** that reports Unity's own verdict (Not verified / Compatible / Incompatible / Unavailable) along with diagnostics.
- **One-click fixes**: halve texture Max Size or enable compression, per texture or for all textures on a material.
- **Export** to Materials CSV, Textures CSV and a full JSON report.
- **Command line / CI mode** with budget thresholds and exit codes.
- **Colorblind-friendly palette** and a per-project budgets asset.

## Requirements

- Unity **6000.0** (Unity 6) or newer
- Universal Render Pipeline **17.0.0** or newer, with a URP asset assigned in *Project Settings > Graphics*

## Installation

Download the package and import it into your project:

1. Download `Shader_Analyzer_URP_v3_2_0.unitypackage` from the [Releases](../../releases) page. Download this file, not the "Source code" zip.
2. In Unity, choose **Assets > Import Package > Custom Package...** and select the file (or just double-click it).
3. Click **Import**.

## Quick start

Open the tool with **Tools > Shader Analyzer**, then:

1. **Building for**: choose your target platform.
2. **Scan**: choose *Open scene*, *Whole project* or *Selection*, then press **Scan**.
3. **Look at the Scene view.** Objects are colored by material cost:

| Color | Meaning |
|---|---|
| Blue / green | Cheap |
| Yellow | Heavy |
| Red | Too heavy |
| White | Extremely heavy |

Your scene is never modified. Turn the colors off with **Scene heatmap** in the toolbar.

## Reading the results

| Column | What it tells you |
|---|---|
| **OK / Heavy / Too heavy** | How many materials fall in each group. Click one to filter the list. |
| **Cost** | 0-100 for the chosen platform. Under 30 is OK, 30-59 Heavy, 60+ Too heavy, 100 Broken (pink / not URP). |
| **Main problem** | The single biggest thing to fix on that material. |

### Default budgets

| | PC / Console | Mobile | WebGL | VR (standalone) |
|---|---|---|---|---|
| Texture memory | 128 MB | 24 MB | 16 MB | 32 MB |
| Textures per material | 12 | 8 | 8 | 6 |
| Large texture from | 8192 px | 2048 px | 1024 px | 2048 px |
| Features switched on | 16 | 10 | 8 | 8 |
| Times drawn | 2 | 1 | 1 | 1 |

Budgets can be tuned in `PlatformProfile.cs` or through the per-project budgets asset (*Options > Budgets*).

## What is checked

Non-URP shaders (these render pink), texture count / memory / size / compression, shader features switched on, extra draw passes (shadow and depth passes are not counted), transparency, alpha clipping, parallax mapping, and SRP Batcher compatibility.

## Command line (CI)

```bash
Unity -batchmode -nographics -quit -projectPath . \
  -executeMethod ShaderAnalyzer.ShaderAnalyzerCli.Run \
  -saPlatform Mobile -saSource Project -saMaxCost 60 -saMaxTextureMB 512 \
  -saOut Reports/shaders.json
```

Optional arguments: `-saTextureLimit 0-3`, `-saIncludePackages`.

| Exit code | Meaning |
|---|---|
| 0 | Pass |
| 1 | Budget exceeded |
| 2 | Not URP |
| 3 | Error (for example a bad argument value) |

## Tests

Open **Window > General > Test Runner > EditMode** and run `ShaderAnalyzer.Tests`.

## Limitations

- The cost is a **budget score** (textures, features, passes), not GPU time. Confirm with the Profiler, Frame Debugger or a GPU vendor tool such as Mali Offline Compiler.
- Unity does not expose instruction counts or GPU time to editor scripts.
- Mobile and VR use the Android import settings; iOS can differ slightly.
- Texture memory counts only the textures in a material's own slots, so it will not match the Memory Profiler's "Total Impact".
- Scene-wide URP options (lights, shadows, fog) are not included in Deep check.
- Skinned meshes are painted in their bind pose.
- Texture fix buttons change importer settings, which **Ctrl+Z cannot undo**. Use version control.

## License

Released under the [MIT License](LICENSE.md).
