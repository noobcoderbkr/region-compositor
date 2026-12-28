# RegionCompositor

<img src="docs/images/region-compositor-wordmark.png" alt="RegionCompositor" width="360">

[![Latest Release](https://img.shields.io/github/v/release/noobcoderbkr/region-compositor?style=flat-square)](https://github.com/noobcoderbkr/region-compositor/releases/latest)
[![Flutter Windows CI](https://img.shields.io/github/actions/workflow/status/noobcoderbkr/region-compositor/flutter-windows.yml?branch=main&label=Windows%20CI&style=flat-square)](https://github.com/noobcoderbkr/region-compositor/actions/workflows/flutter-windows.yml)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4?style=flat-square)
![Stack](https://img.shields.io/badge/stack-Flutter%20%7C%20Python%2FPillow-02569B?style=flat-square)

[한국어](README.ko.md)

A Flutter Windows desktop app **designed for creating game sprite images with Stable Diffusion**, letting you composite selected regions of two generated images.
The app itself runs its bundled Python/Pillow engine locally — no Python installation, server, bundled AI model, or API key is needed for the installed version.

## Download

[Download the Windows installer from the latest release](https://github.com/noobcoderbkr/region-compositor/releases/latest).
Run the Setup EXE to install the app and its engine. A portable ZIP and `SHA256SUMS.txt` checksums are also provided.

## Architecture

```mermaid
flowchart LR
    UI["Flutter Desktop UI (Dart)"] -->|JSON over stdio| W["Local Python/Pillow Worker"]
    W --> C["128 MiB Decoded Pixel Cache"]
    C -->|Preview PNG| UI
    W -->|Bypass cache · Direct read| E["Full-Resolution PNG Export"]
```

## Engineering Highlights

- **Repeated 4K Preview Optimization (`v0.2.2`)**: Reusing decoded preview inputs within a 128 MiB pixel budget, using lighter lossless preview PNG compression, and removing a redundant base-image copy cut median worker handling time on two **3840 × 2160** PNGs from **609.3 ms to 221.1 ms (~2.76× faster)** across 10 post-warmup requests. *(Preview PNG size: 1.56 MB → 3.13 MB; excludes Flutter display time.)*
- **Pixel-Exact Regression Safety**: Kept all **27 existing pixel-output baselines**, verified all 11 preview frames decode to identical pixels, and added coverage for cache eviction, file-replacement reload, and export cache bypass.
- **Reproducible Offline Packaging**: Bundles the Python runtime and DLLs inside a single Windows Setup EXE plus portable ZIP with `SHA256SUMS.txt`.

## Features

- Open PNG, JPEG, WebP, BMP and TIFF images.
- Draw, move and resize the selection or adjust X/Y/width/height sliders.
- Preview opacity, feathering and edge color matching.
- Save a full-resolution PNG while preserving both input files.
- Switch Korean/English without losing edits; language preference persists.
- All image processing stays on the computer.

## Develop and build

Requirements: Windows x64, Flutter 3.47.8, Python 3.13 and Visual Studio C++ tools.

```powershell
.\run.bat
.\build.ps1
```

The launcher prepares a project-local Python environment and starts Flutter.
The build script runs tests and bundles Python with the Windows app.
See [build/install instructions](docs/FLUTTER_WINDOWS.md),
[validation](docs/FLUTTER_VALIDATION.md), [changelog](CHANGELOG.md) and [branding](docs/BRANDING.md).

## Layout

- `flutter_app/`: main application and Windows runner.
- `backend/`: headless Python/Pillow worker and compositing engine.
- `tests/`: engine baselines and worker integration tests.
- `scripts/`, `packaging/`: run, build and single-EXE installer packaging.

## License

Project-author code is under the [non-commercial, no-redistribution license](LICENSE).
[Third-party licenses](docs/THIRD_PARTY_NOTICES.md) remain independent.
