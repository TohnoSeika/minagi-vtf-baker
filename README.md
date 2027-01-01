# Minagi VTF Baker ✦

> [中文](README.zh.md) · [日本語](README.ja.md)

Turn any image into a **Left 4 Dead 2 spray** — simple, beautiful, fast.

A Windows desktop tool that converts PNG / JPG / BMP / WEBP images into **L4D2-compatible VTF spray files**.  
Supports static, animated, and distance-blended sprays.  
Built with Tauri — lightweight and elegant.

20270101:
The cpui edition is now officially released — no longer depends on WebView2, with lower memory usage, higher efficiency, and faster conversion. Its features and interface are identical to the Tauri edition.

---

## ✨ Features

- 🖼️ **Three Spray Modes** — Static VTF / Animated Spray / Distance-Blended Spray
- 🔍 **VTF Viewer** — Open existing static, animated, and distance spray VTF files
- 🎞️ **GIF Frame Extraction** — Split a GIF into PNG frame images ready for building animated sprays
- 📦 **Batch Conversion** — Convert up to 99 images into static sprays at once, with drag-to-reorder
- 🎬 **Live Preview** — Animated and distance sprays show a live preview of the result in the left panel
- 🎨 **DXT Compression** — DXT1 / DXT5 / RGBA8888 with alpha channel support
- 🔄 **Sampling Methods** — Anisotropic / Bilinear / Nearest Neighbor
- ✏️ **Sharpening** — Optional unsharp mask filter
- 🌐 **Multi-language UI** — 简体中文 · 日本語 · English
- 🎨 **Custom Theme** — Freely change the accent color
- 🖼️ **Custom Background** — Set your own background image
- 🪟 **Window Opacity** — Independent control for UI and background opacity
- 🚀 **Performance** — ~6MB installer, instant startup

---

## 📖 Usage

### 1. Image Conversion

| Action | Description |
|:---|:---|
| 🖱️ **Drop an image** | Drag & drop onto the left panel, or click to select a file |
| 🔧 **Set parameters** | Choose compression format, output size, sampling method, etc. |
| ✨ **Convert** | Click "Convert", then choose where to save in the dialog (default: source folder) |
| 🎬 **Animated spray** | Switch to the "Animated" tab, add frame images, and build an animated spray |
| 🌄 **Distance spray** | Switch to the "Distance" tab, add layers by distance, and build a distance-blended spray |
| ⚙️ **Customize** | Go to Settings to change theme color, background image, and opacity |

> 🖱️ Frames and layers are sorted by file name when added (so `frame2` comes before `frame10`).  
> Drag any row in the list to adjust the order — both animated and distance sprays are order-sensitive.  
> Frames accept the same formats as static images: **PNG / JPG / BMP / WEBP**. GIF images are rejected (use "GIF Frame Extraction" below to split them into PNG first).

#### 📦 Batch Conversion (Static VTF)

1. Drag in or select **2 or more** images at once on the "Static" tab to enter batch conversion mode.
2. Keep dragging images into the list, or click the hint area below the list to add more — up to **99 images**.
3. Drag rows in the list to reorder them; the row number becomes the final output index.
4. Click "Convert" and choose a parent folder to output the batch conversion results.

### 2. VTF Viewer

- Drag an existing `.vtf` file anywhere into the window to view its contents.
- The right panel displays file information such as file name, type, size, format, frame count, file size, and alpha channel.

### 3. GIF Frame Extraction

- The app cannot convert a GIF directly into a VTF, but it can split a GIF into individual static PNG images for building animated sprays.
- Drop a GIF file into the window (one at a time); the "Extract GIF Frames" window opens automatically and shows how many frames the GIF contains.
- Click "Start" and wait for extraction to finish. When done, you can click "Open Folder" to view the results, or "Close" to return.
- Files are output to a `<GIF name>_frames` folder in the same directory as the GIF.
- A single GIF can have up to **500 frames** extracted.

---

## 🎮 How to Use the VTF File

### ⚠️ Important Notes
For L4D2 static spray VTF generation:
- **Output Format** must be set to **DXT1** and **1024**
- **Sampling** must be set to **Anisotropic**
- **Sharpening** is optional — how visible it is depends on the image

### 📍 File Location
Clicking "Convert" opens a save dialog. It defaults to the **source image's folder**, with these file names:
- `static_minagi.vtf` (Static spray)
- `animated_minagi.vtf` (Animated spray)
- `distance_minagi.vtf` (Distance spray)

### 🎯 In-Game Usage
Open Left 4 Dead 2, go to **Options** → **Multiplayer** → **Import custom spray**. Select your VTF file, click **Done**, and the new spray will appear starting from the next map.

---

## 🎥 Introduction Video

▶️ [Watch on Bilibili](https://www.bilibili.com/video/BV1Hv7564ERA) (The video is in Chinese — UI, audio, and subtitles)

---

## 🖼 Screenshots

![Static VTF conversion](screenshots/1.2.0/en/EN-01.png)

*Static VTF conversion*

![Static VTF batch conversion](screenshots/1.2.0/en/EN-02.png)

*Static VTF batch conversion*

![Animated VTF conversion](screenshots/1.2.0/en/EN-03.png)

*Animated VTF conversion*

![Distance VTF conversion](screenshots/1.2.0/en/EN-04.png)

*Distance VTF conversion*

![Settings](screenshots/1.2.0/en/EN-05.png)

*Settings*

![VTF viewer](screenshots/1.2.0/en/EN-06.png)

*VTF viewer*

![GIF frame extraction](screenshots/1.2.0/en/EN-07.png)

*GIF frame extraction*

---

## 📦 Download

Download the latest installer from the [Releases](https://github.com/TohnoSeika/minagi-vtf-baker/releases) page.

> 💡 Current version **v1.2.0**, ~6MB installer. A portable (no-install) version is also available.

---

## 📋 Changelog

### v1.2.0 cpui
- 🎉 The cpui edition is now officially released
- 🚀 No longer depends on WebView2; lower memory usage, higher efficiency, and faster conversion
- ✨ Features and interface are identical to the Tauri edition

### v1.2.0
- 🔍 Added a VTF viewer, supporting all three spray types: static, animated, and distance
- 🎞️ Added GIF frame extraction, supporting exporting GIFs as static PNG sequences
- 🎬 Added smooth drag-to-reorder to the Animated and Distance image lists
- 🖼️ Added a DXT1 (other uses) format on the Static tab
- 🔍 After rechecking <https://developer.valvesoftware.com/wiki/VTF_(Valve_Texture_Format)>, confirmed that Static VTF at 256×256 supports up to 15 frames
- 🖼️ Added output resolution options to Animated VTF (512×512 up to 3 frames / 256×256 up to 15 frames / 128×128 up to 63 frames)
- 📦 Added batch conversion to Static VTF: convert up to 99 images in one go, with drag-to-reorder, per-item removal, and clear-all
- 📂 Added an option to open the output folder after conversion
- 💾 Added auto-save to a custom output directory (optional)
- 🖼️ Added a checkerboard background to previews of images with transparency
- 🎨 Extensively optimized performance, UI, and user experience
- 🎉 v1.2.0 release

### v1.1.0
- 🎬 Added a live animated preview on the Animated tab (the preview may not exactly match the in-game animation)
- 🌄 The Distance tab now previews all five mip levels on the left, with a labeled slider to step between closest and farthest
- 📦 Reinstalling now overwrites the previous version automatically, without asking whether to uninstall first
- 🐛 Fixed the image loaded on the Static tab also appearing on the Animated and Distance tabs
- 💾 Conversion now opens a Save As dialog for all three spray types (defaults to the source folder)
- 🎬 Image lists on the Animated VTF and Distance VTF pages support drag-to-reorder
- 🎬 Animated/distance frames now accept PNG / JPG / BMP / WEBP; list thumbnails are small previews
- 🐛 Fixed a bug where GIF images could be imported
- 🖼️ EXIF orientation is applied, so portrait phone photos are no longer sideways
- 🐛 Fixed the UI freezing for seconds when dropping large images (e.g. 3000×5000): decoding now runs off the main thread and previews use fast downscaling
- 🐛 Fixed the default background never appearing
- 🐛 Fixed the output size and sampling method settings being ignored
- 🐛 Fixed RGBA8888 output actually being encoded as DXT1
- 🔒 Added a Content Security Policy, image size limits, and safer preview rendering
- 🧹 Cleaned up dead code and added unit tests
- 🎉 v1.1.0 release

### v1.0.2
- 🐛 Fixed conversion failure caused by missing file path when selecting images via file picker in some cases
- 🐛 Fixed error on subsequent conversion attempts after a successful first run in some cases
- 🐛 Fixed toast claiming "saved to source directory" when the file was saved elsewhere in some cases
- 🐛 Fixed build script copying the wrong (old) installer to the dist folder in some cases
- 🐛 Fixed frontend code changes not being embedded into the final binary in some cases
- 🐛 Fixed UI being completely unresponsive due to an extra brace causing a JS syntax error in some cases
- 🐛 Fixed animated tab silently accepting a single frame without proper feedback in some cases
- 🐛 Fixed animated/distant spray output not being saved to the original image folder in some cases
- 🐛 Fixed distant spray allowing more than 5 images despite the limit in some cases
- 🐛 Fixed drag-and-drop bypassing the frame count limit in some cases
- 💄 Animated/distant drop zones are now click-disabled; use the side buttons to add images
- 🌐 Updated hint text across languages to remove "click to select" references
- 🎉 v1.0.2 release

### v1.0.1
- 🎉 v1.0.1 release
- 🖼️ Fixed potentially misleading text in the software UI
- 🔧 Cleaned up output format dropdown labels (DXT1 / DXT5 / RGBA8888)

### v1.0
- 🎉 Initial release
- 🖼️ Static / Animated / Distance spray conversion
- 🌐 Chinese / Japanese / English UI
- 🎨 Custom theme color, background image, and opacity
- 🪟 Window transparency control

---

## 🤖 AI Assistance

Part of this project's code and UI design was created with AI assistance.

---

## 📜 License

This software is **freeware**, all rights reserved.  
See [LICENSE](./LICENSE) (English) · [LICENSE.zh](./LICENSE.zh) · [LICENSE.ja](./LICENSE.ja) for details.

---

> This software is free and will never charge any fees.  
> Developed by Tohno Seika
