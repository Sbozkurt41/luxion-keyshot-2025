<h1 align="center">Luxion Keyshot 2025 - Real-Time 3D Rendering Studio on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-e11d48?style=flat" alt="Release v1.0"></p>
​
<p align="center"><i>Luxion Keyshot 2025 - real-time ray tracing, GPU rendering, procedural materials, studio lighting presets</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Luxion Keyshot 2025 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Setup Assistant</h2>

<p align="center">
  <a href="https://sbozkurt41.github.io/luxion-keyshot-2025/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added hardware-accelerated denoising to the GPU render mode, cutting final-frame noise cleanup time on high-sample stills.
* Fixed a crash when loading .bip scene files that reference missing HDRI environment maps from a relocated library folder.
* Improved the Material Graph editor so node thumbnails refresh without recompiling the entire shader tree on each parameter change.
* Removed the legacy CPU-only preview mode from Render Options; the real-time viewport now always uses the active GPU device.
* Updated the bundled USD exporter to handle animated camera paths and per-frame material overrides.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2025.3 | 2025-11-18 | GPU denoiser, Material Graph refresh fix, USD export update |
| 2025.2 | 2025-09-30 | Studio lighting preset browser, .ksp project recovery |
| 2025.1.2 | 2025-08-12 | Viewport flicker fix on multi-monitor setups, color management patch |
| 2025.1.1 | 2025-07-24 | Scene tree drag-and-drop fix, HDRI rotation snapping |
| 2025.1 | 2025-06-05 | First 2025 release, new render queue, procedural material library |

## Core features

* Render stills and animations in real time with GPU ray tracing on supported Windows graphics hardware.
* Build layered procedural materials in the Material Graph, including noise, gradient, and curvature nodes.
* Apply studio lighting presets from the Environment Library and rotate HDRI maps with snapping controls.
* Import CAD and mesh formats including .step, .iges, .obj, .fbx, and .stl, with tessellation controls.
* Queue multiple cameras and configurations in the Render Queue for batch output to PNG, EXR, and TIFF.
* Adjust tone mapping, depth of field, and camera lenses interactively in the real-time viewport.
* Export scenes and animations to USD and glTF for downstream pipelines.

## Migration from previous versions

Scenes saved in KeyShot 2024 open in 2025 with materials and lighting intact, but projects that used the legacy CPU preview setting will fall back to GPU rendering on first open. Custom environment maps stored in the old Documents folder location are not migrated automatically, and the legacy render queue preset format (.kq) is no longer read; queue entries must be rebuilt. The default workspace layout also changed, so custom toolbars from 2024 are discarded.

Before upgrading, back up your KeyShot resource folder and export any custom material or environment libraries to a separate drive. After installing 2025, use File > Import Settings to pull over preferences from the 2024 profile, then relink your resource folders under Edit > Preferences > Folders. Rebuild render queue presets manually and re-save projects once so they use the current .bip format.

## FAQ

### Can I run KeyShot 2025 on a machine without a dedicated GPU?
The real-time viewport requires a GPU with current drivers; integrated graphics on recent Intel and AMD chips work but render slower. CPU fallback is limited to offline batch jobs started from the Render Queue.

### Do older KeyShot materials and environments still load?
Yes, .mtl material files and .hdr or .exr environments from 2024 open without conversion. Materials built with the legacy shader node set are flagged in the Material Graph but still render.

### How does the 2025 render queue differ from the 2024 one?
Queue jobs now store per-camera output paths and can run across multiple GPU devices in parallel. Old .kq presets are not readable, so queue entries need to be recreated.

### Where are my preferences stored after the update?
Preferences live under %APPDATA%\Luxion\KeyShot2025 on Windows. The 2024 folder remains untouched so you can compare settings or re-import them at any time.

## Notes

KeyShot is a trademark of Luxion ApS. This page describes the Windows release of Luxion KeyShot 2025 and is not affiliated with or endorsed by Luxion. Feature availability can differ between license tiers and graphics hardware.

<!-- m:b84b61b150 -->

