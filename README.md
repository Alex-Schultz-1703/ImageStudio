# Image Studio Desktop

Image Studio Desktop is a modern, high-performance desktop workstation designed for batch image conversion, deep neural background matting, and interactive visual compression inspired by Google Squoosh. Built specifically for digital creators, e-commerce managers, photographers, and web developers, it brings professional-grade image processing locally to your machine with complete data privacy and zero cloud dependencies.

The desktop environment is powered by **PySide6 (Qt for Python)**, **ONNX Runtime**, and **Pillow**, delivering fluid 60 FPS UI transitions, multithreaded CPU/GPU acceleration, and a bespoke frameless dark interface.

---

## Key Capabilities

### 1. High-Throughput Batch Processing
- Convert hundreds of images simultaneously from JPEG, PNG, BMP, TIFF, and WebP into ultra-compact, modern WebP images.
- Smart auto-orientation using EXIF metadata (`exif_transpose`) ensuring photos never flip during export.
- Automatic channel preservation with seamless conversion between RGBA, LA, palette-based (P), and RGB color spaces.
- Independent, non-blocking file queues with live task-by-task and overall percentage progress tracking.

### 2. State-of-the-Art Neural Background Removal
Integrated ONNX Runtime inference using `rembg` session pipelines. Choose between specialized vision architectures depending on your workload:
- `bria-rmbg`: High-resolution commercial-grade edge preservation for e-commerce, portraits, and product catalogs.
- `isnet-general-use`: Balanced, fast general-purpose segmentation model (~170 MB).
- `birefnet-general`: Ultra-precise edge separation tailored for complex overlapping contours (~268 MB).
- `birefnet-massive`: Heavyweight model trained on massive multi-domain datasets for maximal boundary fidelity (~320 MB).
- `birefnet-general-lite`: Lightweight variant optimized for rapid iteration and lower RAM overhead (~140 MB).
- `birefnet-hrsod`: High-resolution salient object detection specialized in fine micro-details and hair strands (~228 MB).
- `birefnet-dis`: Extreme precision model for intricate shapes and semi-transparent objects (~980 MB).
- `u2net`: Classic, battle-tested general salient object segmentation (~176 MB).

*All weights are automatically downloaded on first use directly from Hugging Face / model hubs into `Documents/Image_Studio/Models` and loaded into persistent runtime sessions.*

### 3. Interactive Quality Studio
- **Split-Screen Compare Canvas**: Real-time sliding curtain separator comparing the uncompressed original with the compressed WebP output side-by-side.
- **Micro-detail Inspection**: Hardware-accelerated smooth canvas pan (drag-to-pan) and deep zoom scaling from 0.2x up to 8.0x.
- **Transparency Checkerboard**: Dynamic alpha grid background supporting both dark and light UI themes to spot edge artifacts instantly.
- **Advanced Resampling Algorithms**: Resize images on the fly using Lanczos3 (high-frequency sharpness), Mitchell / Bicubic (smooth balance), Bilinear, or Nearest Neighbor filters, with aspect-ratio locking and rapid percentage presets (100%, 75%, 50%, 25%).
- **Dual-Parameter WebP Encoder**:
  - `Quality` slider (1 - 100): Direct perceptual visual fidelity.
  - `Effort` slider (0 - 6): Compression algorithm search depth. Higher effort minimizes byte count without altering pixel quality.
  - `Lossless` toggle: Bit-for-bit exact reconstruction mode for icons, UI graphics, and illustrations.
- **Asynchronous Live Size Estimation**: Background worker threads calculate exact byte savings and percentage diffs in real time without locking the UI.

### 4. Modern Desktop UI & Ergonomics
- Custom frameless window geometry with rounded corners and styled macOS window controls (minimize, maximize/restore, close).
- Two parallel primary workspaces: **File Queue** (`in`) and **Finished Files** (`out`) with clean file-name labels (clutter-free, no long absolute paths).
- Native system explorer integration: Open local `in` and `out` folders in Windows File Explorer or macOS Finder with one click.
- High-resolution thumbnail cards with full-screen interactive preview viewer.
- Three built-in color themes:
  - **Dark Slate**: Rich deep navy (#0b0f17) with sky blue accents.
  - **OLED Black**: True black (#000000) for OLED displays and high-contrast workflows.
  - **Clean Light**: Crisp minimalist white (#f8fafc) designed for daytime office environments.
- Comprehensive localization system (English default, Russian available via Settings).
- Full audit log in the **History** tab: Inspect past conversions, compare initial vs final byte sizes, or re-open any past file directly in the Squoosh Studio.

---

## System Requirements

- **Operating System**: Windows 10/11 (64-bit), macOS 11+, or Linux (Ubuntu 20.04+ / Debian / Fedora).
- **Python**: 3.10, 3.11, or 3.12.
- **RAM**: 4 GB minimum (8 GB+ recommended for larger ONNX models like `bria-rmbg` or `birefnet-dis`).
- **Disk Space**: ~2 GB free space for runtime libraries and downloaded neural weights.

---

## Installation & Developer Setup

### 1. Clone Repository
```bash
git clone https://github.com/your-username/image-studio.git
cd image-studio
```

### 2. Configure Virtual Environment
```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Required Dependencies
```bash
pip install --upgrade pip
pip install PySide6 Pillow onnxruntime rembg
```

### 4. Run Application
```bash
python main.py
```

---

## Standalone Executable Compilation (PyInstaller)

To deploy Image Studio as a standalone Windows executable (`.exe`), ensure you have `pyinstaller` installed inside your active `.venv`:
```bash
pip install pyinstaller
```

### Recommended: Folder Build (`--onedir`)
This is the recommended distribution method. It avoids cold-start extraction delays and launches in under a second:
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
*Output directory: `dist/ImageStudio/`. Zip this folder and distribute it as a portable release.*

### Single Executable Build (`--onefile`)
If you require a single portable `.exe` binary, exclude unused database drivers to prevent decompression errors (`LIBPQ.dll`):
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

---

## Directory Architecture

```
image_studio/
├── core/
│   ├── config.py         # System paths, color palette dictionaries, i18n localization maps
│   ├── converter.py      # Pillow WebP batch transformation logic
│   └── remover.py        # ONNX Runtime model downloader & rembg execution engine
├── gui/
│   ├── main_window.py    # Main window UI, parallel queues, dock navigation, settings panel
│   ├── viewer.py         # Squoosh split-canvas dialog, modern inputs, macOS titlebar, zoom engine
│   └── worker.py         # Asynchronous QThread task worker pipelines
├── main.py               # Application entrypoint & animated splash screen loader
├── icon.ico              # Multi-resolution application icon (16x16 to 256x256)
└── README.md
```

---

## Local Data & Storage Paths

Image Studio strictly isolates user settings, cached neural models, and output images to standard user profile folders:
- **Input Images**: `Pictures/Image_Studio/in`
- **Processed Images**: `Pictures/Image_Studio/out`
- **Neural Model Cache**: `Documents/Image_Studio/Models`
- **Application Settings & History**: `Documents/Image_Studio/Data/` (`history.json`, `theme.json`, `lang.json`)

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for more details.
