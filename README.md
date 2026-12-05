# Desktop Doodle 0.7.2 🎨🖌️

Desktop Doodle 0.7.2 is a massive update, combining the huge features introduced in 0.7 (Slide Tables, Generative Art, L-System Trees, and Video/GIF Clips) with brand-new canvas rotation tools, EXIF image support, and deep stability fixes. The app is now more robust than ever, with perfect high-DPI scaling and zero memory leaks.

If you have an older version of the app, update it to the latest version 0.7.2.

Desktop Doodle is a lightweight, offline, always-on-top sketchpad for Windows — it floats above your work and stays out of your way.

Draw with pen or eraser. Type rich text in any language, including RTL. Insert tables, generate fractal art, or grow L-System trees. Drop in shapes, curves, and polygons. Work on two independent layers, each with its own opacity and visibility. Insert animated GIFs or video clips. Record your presentations with optional audio. Then export as a flattened image, a multi-size .ico, or a .doodle project you can revisit later.

Made for quick notes, live annotations, mockups, or just doodling over your desktop. Offline by design — no accounts, no cloud, no telemetry.

Two drawing modes:
- Freehand — click and drag, as always.
- Straight line — hold Shift while dragging. A dashed preview follows the cursor; on release, a solid straight line is drawn from the start point to the end point. Works with both Pen and Eraser.

---

<table>
  <tr>
<td><img src="Media/ver-0-0.jpg" alt="A snapshot of the app: Desktop Doodle, version 0.0" width="400"/>
Figure 1: A snapshot of the app: Desktop Doodle, version 0.0, while painting.</td>
    
<td><img src="Media/ver-0-1.jpg" alt="A snapshot of the new version of the app: Desktop Doodle, version 0.1" width="400"/>
Figure 2: A snapshot of the new version of the app: Desktop Doodle, version 0.1, while defining data pipeline.</td>
  </tr>
<tr>
<td><img src="Media/ver-0-2.jpg" alt="A snapshot of the app: Desktop Doodle, version 0.2" width="400"/>
Figure 3: A snapshot of the app: Desktop Doodle, version 0.2, while painting with lots of pens, two layers, and import.</td>

<td><img src="Media/ver-0-3.jpg" alt="A snapshot of the app: Desktop Doodle, version 0.3" width="400"/>
Figure 4: A snapshot of the app: Desktop Doodle, version 0.3, while showing the new presentation mode.</td>
</tr>
<tr>
<td>
<img src="Media/ver-0-4a.jpg" alt="A snapshot of the app: Desktop Doodle, version 0.4a" width="400"/>
Figure 5: A snapshot of the app: Desktop Doodle, version 0.4a, while showing the new slide creation tools.
</td>
<td>
<img src="Media/ver-0-5a.jpg" alt="A snapshot of the app: Desktop Doodle, version 0.5a" width="400"/>
Figure 6: A snapshot of the app: Desktop Doodle, version 0.5a, while showing the new fill tools.
</td>
</tr>
<tr>
<td>
<img src="Media/ver-0-6.jpg" alt="A snapshot of the app: Desktop Doodle, version 0.6" width="400"/>
Figure 7: A snapshot of the app: Desktop Doodle, version 0.6, while showing the new Blend method.
</td>
<td>
<img src="Media/ver-0-7.jpg" alt="A snapshot of the app: Desktop Doodle, version 0.7" width="400"/>
Figure 8: A snapshot of the app: Desktop Doodle, version 0.7, while showing the Art and table tools.
</td>
</tr>
</table>

---

## 🎉 What's New in Desktop Doodle 0.7.2

### New Features
- Rotate 90 Degrees — You can now rotate the entire canvas 90 degrees clockwise or counter-clockwise. Tables, text boxes, and clips rotate along with the canvas perfectly.
- EXIF Auto-Fix — Images from phones and cameras that have EXIF orientation tags (like portrait photos) are now loaded and displayed in the correct orientation automatically.

### Improvements and Bug Fixes
- Save Prompt Fix — Fixed a bug where rotating the canvas did not mark the project as modified, causing the app to skip the "Save changes before closing?" prompt.
- Text Export Fix — Fixed a bug where the very last line of a text box (if no "Enter" was pressed) would get cut off when exporting to PNG or JPEG.
- MP4 and GIF Stability — Fixed an issue where inserting large MP4 files or GIFs would cause the app to hang on the "Loading clip" status. Frames are now scaled down intelligently and have a timeout limit.
- Layout Scroll Fixes — Fixed a bug where the grey canvas margins would disappear or scrollbars would appear incorrectly after rotating the canvas.
- UI and Documentation — Updated the User Guide and About dialogs to reflect the new features.

## 🎉 What's New in Desktop Doodle 0.7.0

### New Features
- Slide Tables — Insert tables manually or load them from a CSV file. Includes 7 beautiful styles (Classic, Modern Dark, Zebra, Sunset, Ocean, Colorful, Minimal).
- Table Properties (Ctrl+T) — Change the font, size, color, and style of any selected table without touching the toolbar.
- Generative Art — Render beautiful Mandelbrot and Julia fractals with smooth coloring, zooming, and multiple color palettes.
- L-System Trees — A completely new procedural generation engine! Generate 16 types of plants (from Classic Trees to Cacti and Wheat) with adjustable depth, angles, leaf shapes, and branch tapering.
- Add Clip (Video/GIF) — Insert MP4 videos or animated GIFs directly onto the canvas. Choose the size, start time, and duration. Clips play automatically in Present and Record modes. (Locked in this public build.)
- Table Clipboard Support — Cut, Copy, and Paste tables. Fonts, colors, and cell data are fully preserved.

### Improvements & Bug Fixes
- DPI & Scaling Fixes — Fixed major rendering issues where images and tables would be cropped or stretched on high-DPI displays (e.g., 150% scaling). Present mode now scales perfectly.
- Memory Leak Resolved — Fixed a severe GDI+ font memory leak when rendering tables, preventing the app from hanging during long recording sessions.
- Infinite Loop Fix — The slideshow will no longer get stuck on a slide if a file fails to load; it gracefully skips to the next slide or shows an error placeholder.
- Playlist Unload Fix — Unloading a playlist now properly clears all tables, clips, and text boxes from the canvas.
- Scrollbar Fix — Fixed a bug where unwanted scrollbars would appear during playback on custom-sized canvases.
- Save/Exit Stability — The "Save changes before closing?" prompt now correctly focuses on top. Tray icon properly disappears on exit without leaving ghost processes in the Task Manager.
- File -> Load Behavior — Loading a new image now completely clears the previous canvas (including tables, clips, and text).
- Null-Reference Crash Fix — Fixed a crash that occurred when pressing Ctrl+A while both layers were hidden.

---

## 🩹 Patch Notes: v0.6.1

- Bucket Eraser Fix — The "Erase (make transparent)" fill mode now correctly removes pixels when using the Bucket tool with tolerance. Previously, it would report "Made transparent" but leave the canvas unchanged. 
- No other changes. This is a drop-in replacement for v0.6.

## 🎉 What's New in Desktop Doodle 0.6

- 🎬 Video & Audio Recording — Record your presentation to MP4, with optional microphone and/or system audio (AAC). (🔒 Locked in this public build.)
- 📏 Line & Paragraph Spacing — A new dialog gives you full control over line height and space before/after paragraphs.
- 🔁 Auto-continue for Lists — Pressing Enter on a bullet or numbered line automatically creates the next one. Numbers auto-increment just like Word.
- 🖌️ Smooth Pen Drawing — The Pencil pen now uses Bezier curves, so fast strokes no longer look jagged.
- ⚡ Faster Recording Pipeline — Offloaded the capture logic to a background thread, resulting in smoother video and less UI lag.
- ✍️ RTL/LTR Stability — Pressing Enter in lists no longer resets your input language to English or resets the font size to 9.
- ⌨️ Backspace Fix — The font size is now preserved when you completely clear a text box.
- 📋 Paste as Fill — Paste an image directly from your clipboard to fill a shape or the active layer.
- 🎨 Blend Selected (Ctrl+Shift+B) — Blend a floating image smoothly into the canvas using feathering.
- 🪣 Bucket Opacity — The bucket tool now has an adjustable fill opacity.
- 🖥️ DPI Mismatch Fix — Fixed rendering issues on high-DPI displays (e.g., 150% scaling on 4K monitors).

---

## 🎨 Features

### 🖊️ Drawing Tools

| Pen | Description |
|-----|-------------|
| Pencil | Classic, smooth, everyday sketching. |
| Calligraphy | Elegant, angle-sensitive strokes. |
| Highlighter | Soft, translucent, semi-transparent. |
| Pixel | Retro, crisp, blocky pixel art. |
| Airbrush | Soft, misty, spray-style. |
| Chalk | Dusty, organic, textured. |
| Watercolor | Fluid, blooming, fading gently. |
| Glitter | Sparkly, playful, shimmering. |
| Ink | Speed-sensitive, flowing fountain pen style. |
| Pattern | Motifs: Circle, Star, Heart, Spiral, Triweave, Petal. |
| Smudge | Soft, blending, finger-painting style. |
| Eraser | Clears to transparency or canvas colour. |

### 🎯 Selection & Editing

- Select, Move, Resize, Rotate — Full control over selections.
- Cut, Copy, Paste — With transparency support.
- Paste as Fill — Paste an image directly as a fill.
- Blend Selected — Ctrl+Shift+B blends a floating image with feathering.
- Select All — Ctrl+A selects the entire canvas.
- Content-Aware Selection — Ctrl+Shift+A selects only painted pixels.
- Arrow Keys — Move selection by 1px (Shift+Arrow = 10px).
- Delete — Clears selection content.

### 📐 Layers

- Foreground Layer — Transparent by default, for main drawing.
- Background Layer — Solid colour, for canvas texture.
- Visibility Toggles — Show/hide each layer.
- Opacity Controls — Independent sliders for each layer.

### 🔄 Undo / Redo

- Fully layer-aware and table-aware.
- Supports all drawing and editing actions.
- Keyboard shortcuts: Ctrl+Z / Ctrl+Y.

### 🖼️ File Support

| Format | Save | Load | Import |
|--------|------|------|--------|
| PNG | ✅ | ✅ | ✅ |
| JPEG | ✅ | ✅ | ✅ |
| BMP | ✅ | ✅ | ✅ |
| GIF | ✅ | ✅ | ✅ |
| TIFF | ✅ | ✅ | ✅ |
| SVG | ❌ | ❌ | ✅ |
| CSV | ❌ | ✅ | ❌ |
| MP4 | 🔒 (Record/Clip) | ❌ | ❌ |

---

## ⌨️ Keyboard Shortcuts

### File
| Shortcut | Action |
|----------|--------|
| Ctrl+N | New Canvas |
| Ctrl+O | Load Image / Project |
| Ctrl+S | Save Project |
| Ctrl+Shift+S | Save As |
| Ctrl+W | Close to Tray |
| Alt+F4 | Exit |
| F1 | User Guide |
| F12 | About |

### Edit
| Shortcut | Action |
|----------|--------|
| Ctrl+Z | Undo |
| Ctrl+Y | Redo |
| Ctrl+C | Copy (selection / text / table) |
| Ctrl+X | Cut (selection / text / table) |
| Ctrl+V | Paste |
| Ctrl+T | Table Properties |
| Ctrl+A | Select All (canvas / text) |
| Ctrl+Shift+A | Select Content Bounds |
| Ctrl+Shift+B | Blend Selected |
| Ctrl+Shift+F | Float Selection |
| Delete | Clear Selection / Delete Active Slide Text Box or Table |
| Escape | Clear Selection / Deselect / Cancel Editing |

### Selection
| Shortcut | Action |
|----------|--------|
| Ctrl+Shift+F | Float Selection |
| Arrow Keys | Move Selection (1 px) |
| Shift+Arrow | Move Selection (10 px) |
| Ctrl+Arrow | Rotate Selection (5°) |
| Ctrl+R | Rotate Selection (90°) |

### Slide Text & Rich Text
| Shortcut | Action |
|----------|--------|
| Ctrl+Enter | Commit Editing |
| Escape | Cancel Editing |
| Ctrl+] | Increase Font Size |
| Ctrl+[ | Decrease Font Size |
| Arrow Keys | Move Active Slide Text Box (1 px) |
| Shift+Arrow | Move Active Slide Text Box (10 px) |

---

## 📥 Download

Get the latest version of Desktop Doodle from the Releases page.

- Latest: ![v0.7.2] (https://github.com/ostad-ai/DesktopDoodle/releases/tag/v0.7.2)
- File: DesktopDoodle.exe (single-file, self-contained, no installation required)

Just download and run. No installer, no dependencies, no admin rights needed.

---

## ⭐ If You Like Desktop Doodle

Desktop Doodle is a small, offline project made by one person, for the simple joy of drawing on your screen without any fuss. No accounts, no cloud, no telemetry — just a canvas.

If it made your day a little easier, or if you built something with it, that already means a lot. And if you'd like to say so:

- Star the repository — it helps other people find it.
- Open an issue or a discussion — bugs, ideas, or just to say hello.
- Share a screenshot of what you drew or annotated — the best kind of feedback.

No pressure either way. Thanks for stopping by.