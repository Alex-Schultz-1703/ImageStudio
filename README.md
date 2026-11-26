
<div align="center">

<img src="https://github.com/user-attachments/assets/adaba18f-81ee-4792-86bb-8832ec27bada" width="200" height="200" alt="Image Studio logo" />

<h1>Image Studio Desktop</h1>

<b>Batch convert. Cut out backgrounds with AI. Compress with precision.</b>

A fast, private desktop workstation for creators, photographers, e-commerce teams, and web developers.
Everything runs locally on your machine, with no cloud and no uploads.

![Python](https://img.shields.io/badge/Python-3.10%20to%203.12-3776AB?logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/UI-PySide6-41CD52?logo=qt&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/Inference-ONNX%20Runtime-005CED)
![Platforms](https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)
![License](https://img.shields.io/badge/License-MIT-blue)

[Features](#features) · [Models](#background-removal-models) · [Install](#installation) · [Build an .exe](#building-a-standalone-executable) · [Storage](#local-data-and-storage)

</div>

<!-- HERO IMAGE: main window screenshot or a short GIF.
     Put the file in docs/ and uncomment the block below. -->
<!--
<p align="center">
  <img src="docs/hero.png" width="900" alt="Image Studio main window">
</p>
-->

---

## Overview

Image Studio Desktop brings professional image processing to your own computer, with full data privacy and zero cloud dependencies. It is built on **PySide6 (Qt for Python)**, **ONNX Runtime**, and **Pillow**, and offers smooth UI transitions, multithreaded processing, and a custom frameless dark interface.

| | |
| --- | --- |
| **Batch conversion** | Hundreds of images to compact WebP in one run |
| **AI background removal** | Eight local segmentation models, switchable on the fly |
| **Quality Studio** | Squoosh-style before/after editor with live size estimation |
| **Polished desktop UI** | Frameless window, three themes, English and Russian |

---

## Screenshots

## Screenshots

<table>
  <tr>
    <td rowspan="2" width="66%" valign="top">
      <img src="https://github.com/user-attachments/assets/47546bb6-50e3-4453-95cb-8459b63b506a" width="100%" alt="Main window">
    </td>
    <td width="34%" valign="top">
      <img src="https://github.com/user-attachments/assets/b01f468c-e0fb-4ebc-bea3-7fb5f8d9f4df" width="100%" alt="History">

  </tr>
  <tr>
    <td width="34%" valign="top">
      <img src="https://github.com/user-attachments/assets/591fb2fc-3e35-48da-9e62-07e4704bfec5" width="100%" alt="Settings">
    </td>
  </tr>
</table>


<!-- Put your images in docs/ with these names, then uncomment the table below.
     Suggested size: 1200 px wide, PNG or WebP. -->
<!--
<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/queue.png" alt="File Queue and Finished Files"><br>
      <sub><b>File Queue and Finished Files</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/studio.png" alt="Quality Studio"><br>
      <sub><b>Quality Studio with before/after curtain</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/background-removal.png" alt="Background removal"><br>
      <sub><b>AI background removal</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/history.png" alt="History tab"><br>
      <sub><b>History tab</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="docs/themes.png" alt="Dark Slate, OLED Black and Clean Light themes"><br>
      <sub><b>Dark Slate, OLED Black, and Clean Light themes</b></sub>
    </td>
  </tr>
</table>
-->

---

## Features

### High-throughput batch processing

- Convert hundreds of **JPEG, PNG, BMP, TIFF, and WebP** files into modern, compact **WebP** at once.
- **Smart auto-orientation** from EXIF metadata (`exif_transpose`), so photos never flip on export.
- **Automatic channel handling** with seamless conversion between RGBA, LA, palette (P), and RGB.
- **Independent, non-blocking queues** with live per-task and overall percentage progress.

### Neural background removal

Inference runs through ONNX Runtime using `rembg` session pipelines. Pick the model that fits your workload, from lightweight to maximum precision.

### Interactive Quality Studio

- **Split-screen compare canvas** with a sliding curtain between the original and the compressed WebP result.
- **Micro-detail inspection** with smooth drag-to-pan and deep zoom from **0.2x to 8.0x**.
- **Transparency checkerboard** that adapts to dark and light themes, so edge artifacts are easy to spot.
- **Resampling algorithms**: Lanczos3, Mitchell / Bicubic, Bilinear, and Nearest Neighbor, with aspect ratio lock and presets of 100%, 75%, 50%, and 25%.
- **Dual-parameter WebP encoder**:
  - `Quality` (1 to 100): perceptual visual fidelity.
  - `Effort` (0 to 6): compression search depth. Higher effort lowers the byte count without changing pixel quality.
  - `Lossless`: bit-for-bit exact output, ideal for icons, UI graphics, and illustrations.
- **Asynchronous live size estimation** that calculates exact byte savings and percentage differences in background threads, without locking the UI.

### Modern desktop experience

- **Custom frameless window** with rounded corners and macOS-style controls (minimize, maximize/restore, close).
- **Two parallel workspaces**: *File Queue* (`in`) and *Finished Files* (`out`), with clean file-name labels and no long absolute paths.
- **One-click folder access**: open the `in` and `out` folders in Windows File Explorer or macOS Finder.
- **Thumbnail cards** with a full-screen interactive preview.
- **Full history log**: inspect past conversions, compare original and final byte sizes, or reopen any file in the Quality Studio.
- **Localization**: English by default, Russian available in Settings.

### Themes

| Theme | Look | Base color |
| --- | --- | --- |
| **Dark Slate** | Deep navy with sky blue accents | `#0b0f17` |
| **OLED Black** | True black for OLED screens and high contrast | `#000000` |
| **Clean Light** | Crisp, minimalist white for daytime work | `#f8fafc` |

---

## Background Removal Models

| Model | Best for | Size |
| --- | --- | --- |
| `bria-rmbg` | High-resolution edge preservation and maximum fidelity on portraits, products, and catalogs | n/a |
| `isnet-general-use` | Balanced, fast, general-purpose segmentation | ~170 MB |
| `u2net` | Classic, battle-tested salient object segmentation | ~176 MB |
| `birefnet-general-lite` | Rapid iteration and lower RAM usage | ~140 MB |
| `birefnet-general` | Ultra-precise edges on complex, overlapping contours | ~268 MB |
| `birefnet-massive` | Maximum boundary fidelity, trained on massive multi-domain data | ~320 MB |
| `birefnet-hrsod` | Fine micro-details and hair strands in high-resolution images | ~228 MB |
| `birefnet-dis` | Intricate shapes and semi-transparent objects | ~980 MB |

> **Good to know:** weights are downloaded automatically on first use from Hugging Face and other model hubs into `Documents/Image_Studio/Models`, then loaded into persistent runtime sessions. Each model is downloaded only once.

---

## System Requirements

| Component | Requirement |
| --- | --- |
| **OS** | Windows 10/11 (64-bit), macOS 11+, or Linux (Ubuntu 20.04+, Debian, Fedora) |
| **Python** | 3.10, 3.11, or 3.12 |
| **RAM** | 4 GB minimum, 8 GB or more recommended for large models such as `bria-rmbg` or `birefnet-dis` |
| **Disk** | About 2 GB free for runtime libraries and downloaded model weights |

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Alex-Schultz-1703/ImageStudio.git
cd ImageStudio
```

### 2. Create a virtual environment

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install --upgrade pip
pip install PySide6 Pillow onnxruntime rembg
```

### 4. Run the app

```bash
python main.py
```

---

## Building a Standalone Executable

You can package Image Studio as a standalone Windows `.exe` with PyInstaller. First install it inside your active `.venv`:

```bash
pip install pyinstaller
```

### Recommended: folder build (`--onedir`)

The best distribution method. It avoids cold-start extraction delays and launches in under a second.

```bash
pyinstaller --clean --noconfirm --onedir --windowed \
    --name "ImageStudio" \
    --icon="icon.ico" \
    --add-data="icon.ico;." \
    --collect-all PySide6 \
    --collect-all onnxruntime \
    --collect-all rembg \
    main.py
```

Output: `dist/ImageStudio/`. Zip this folder and share it as a portable release.

### Alternative: single file (`--onefile`)

If you need one portable `.exe`, exclude unused database drivers to prevent decompression errors (`LIBPQ.dll`):

<details>
<summary>Show the <code>--onefile</code> command</summary>

```bash
pyinstaller --clean --noconfirm --onefile --windowed \
    --name "ImageStudio" \
    --icon="icon.ico" \
    --add-data="icon.ico;." \
    --collect-all onnxruntime \
    --collect-all rembg \
    --collect-submodules PySide6.QtCore \
    --collect-submodules PySide6.QtGui \
    --collect-submodules PySide6.QtWidgets \
    --exclude-module psycopg2 \
    --exclude-module PySide6.QtSql \
    --exclude-module PySide6.QtNetwork \
    --exclude-module PySide6.QtWebEngineCore \
    main.py
```

</details>

> The commands above use the Windows path separator (`;`) in `--add-data`. On macOS and Linux, use `:` instead.

---

## Project Structure

```
ImageStudio/
├── core/
│   ├── config.py         # System paths, color palettes, i18n localization maps
│   ├── converter.py      # Pillow WebP batch transformation logic
│   └── remover.py        # ONNX Runtime model downloader and rembg execution engine
├── gui/
│   ├── main_window.py    # Main window, parallel queues, dock navigation, settings panel
│   ├── viewer.py         # Split-canvas dialog, custom inputs, macOS title bar, zoom engine
│   └── worker.py         # Asynchronous QThread worker pipelines
├── main.py               # Entry point and animated splash screen loader
├── icon.ico              # Multi-resolution app icon (16x16 to 256x256)
└── README.md
```

---

## Local Data and Storage

Image Studio keeps your settings, cached models, and images in standard user profile folders:

| Data | Location |
| --- | --- |
| Input images | `Pictures/Image_Studio/in` |
| Processed images | `Pictures/Image_Studio/out` |
| Neural model cache | `Documents/Image_Studio/Models` |
| Settings and history | `Documents/Image_Studio/Data/` (`history.json`, `theme.json`, `lang.json`) |

---

## Contributing

Issues and pull requests are welcome. Fork the repo, create a feature branch, and open a PR with a short description of your change.

---

## License

Released under the **MIT License**. See the [`LICENSE`]([LICENSE](https://github.com/Alex-Schultz-1703/ImageStudio/blob/main/LICENSE.md)) file for details.
