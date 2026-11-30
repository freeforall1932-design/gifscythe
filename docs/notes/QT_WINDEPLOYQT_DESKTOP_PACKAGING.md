# Note: Packaging a Native Desktop App with Qt & `windeployqt` (vs. Web UI)

If you want a standalone Windows `.exe` instead of a browser/web UI, **Qt 6 (C++/CMake)** gives you a native desktop window and a built-in deployment tool (`windeployqt`) that bundles everything needed to run on a clean Windows machine.

## 1. What `windeployqt` does

A compiled Qt `.exe` depends on Qt DLLs (`Qt6Core.dll`, `Qt6Gui.dll`, `Qt6Widgets.dll`, etc.), platform plugins (`platforms/qwindows.dll`), image-format plugins, and MinGW/MSVC runtime libraries.  
Running `windeployqt` on your built `.exe` automatically scans its dependencies and copies all required DLLs and plugins into the output folder so the folder can be zipped and run on any Windows PC without installing Qt.

## 2. Typical Windows Build + Deploy Flow (CMake + MinGW or MSVC)

```powershell
# 1. Configure & build Release
cmake -S . -B build -G "Ninja" -DCMAKE_BUILD_TYPE=Release
cmake --build build

# 2. Bundle Qt runtime dependencies next to the .exe
windeployqt --release --no-translations build/your_app.exe
```

*(In GitHub Actions, `jurplel/install-qt-action` installs Qt6 + `windeployqt` on `windows-latest` so CI can build and upload the zipped `.exe` bundle as a downloadable artifact.)*

## 3. Bridging a Web UI into a Qt App (Two Options)

- **Option A — Native Qt Widgets / QML:** Replace HTML/CSS/JS with Qt UI (`QWidget` / `QMainWindow` or QML). Smallest bundle, fastest startup, no browser engine overhead.
- **Option B — Qt WebEngine (`QWebEngineView`):** Keep your existing HTML/JS/CSS web UI and embed it inside a native Qt window. `windeployqt` will also bundle the Chromium/WebEngine runtime, giving you a desktop `.exe` without rewriting the frontend (at the cost of a larger ~100+ MB bundle).

## 4. Key Caveats

- **External binaries (e.g. CLI engines like `gifsicle` or `ffmpeg`):** `windeployqt` only copies Qt/compiler DLLs — any external `.exe` sidecar must be copied into the bundle folder by your build script.
- **Clean-machine testing:** Always test the zipped `windeployqt` folder on a Windows machine (or VM) that does **not** have Qt or your compiler in `PATH`, to catch any missing non-Qt DLLs.
