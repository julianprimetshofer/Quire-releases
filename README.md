<p align="center">
  <img src="https://raw.githubusercontent.com/julianprimetshofer/Quire-releases/main/icon.png" width="96" height="96" alt="Quire icon">
</p>

<h1 align="center">Quire</h1>

<p align="center">
  Handwritten notes and PDF annotation for pen and touch devices.<br>
  Windows · macOS · Linux
</p>

<p align="center">
  <a href="https://github.com/julianprimetshofer/Quire-releases/releases/latest"><b>Download the latest version</b></a>
</p>

---

Quire is a note-taking app built for writing with a stylus. It works on an endless canvas or on pages, opens PDFs for annotation, and keeps everything on your own computer. It was made for lectures and problem sets, so it handles the things that come up there: formulas, function graphs, tables, and long scripts with hundreds of pages.

## Features

**Writing**
- Pressure-sensitive pen with adjustable smoothing and motion prediction, so the line keeps up with the tip
- Highlighter that snaps to the text lines of a PDF
- Pen presets for the combinations you switch between, selectable with keys 1–9
- Zoom window: write large in a panel at the bottom while the ink goes into a small frame on the page, which moves on along the line as you write
- Hold a stroke still for a moment to turn it into a straight line, circle, rectangle or triangle

**Pages and PDFs**
- Pages in A4, A3, A5 or Letter, or an endless canvas
- Ruled, grid, dotted or blank paper
- Open a PDF and write on it, or append PDF pages to a note
- Reorder pages by dragging them in the sidebar

**Maths and structure**
- Function graphs in the style of GeoGebra: several functions, derivatives (`f'(x)`), tangents, piecewise definitions and sliders for parameters
- LaTeX formulas with a live preview
- Tables, either typed or drawn to fill in by hand
- Shapes: lines, arrows, rectangles, ellipses, triangles, coordinate systems and grids, solid, dashed or dotted

**Finding and sharing**
- Search typed text, PDF text and your handwriting (offline handwriting recognition for English and German)
- Export to PDF, PNG or SVG. Handwriting stays vector in PDF and SVG, so it stays sharp at any zoom
- Imports notes from Rnote (`.rnote`) and Xournal++ (`.xopp`)

**Everyday use**
- Tabs for several open notes
- Autosave, and recovery of unsaved work after a crash
- Light and dark theme
- Tool bars that can sit at any edge of the window and step aside while you write near them

## Download

| System | File | Notes |
|---|---|---|
| Windows 10 / 11 (64-bit) | `quire-<version>-setup.exe` | Installs for the current user, no administrator rights needed |
| macOS 12 or later (Intel and Apple Silicon) | `quire-<version>-mac.dmg` | Drag Quire to Applications |
| Linux (x86-64) | `quire-<version>-x86_64.AppImage` | Runs without installation |

All files are on the [Releases](https://github.com/julianprimetshofer/Quire-releases/releases) page.

### First start

Quire is not yet signed with a developer certificate, so the operating system asks for confirmation the first time.

- **Windows:** if SmartScreen shows *Windows protected your PC*, choose *More info*, then *Run anyway*.
- **macOS:** right-click Quire in Applications and choose *Open*, then confirm. This is only needed once.
- **Linux:** make the AppImage executable, then start it:

  ```sh
  chmod +x quire-*.AppImage
  ./quire-*.AppImage
  ```

## Updates

On Windows and with the AppImage, Quire looks for a new version a few seconds after it starts. When one is available it downloads it in the background and offers to restart. On macOS it shows a link to the download instead. The check can be turned off under *Settings → Updates*.

## Keyboard shortcuts

On macOS, use <kbd>Cmd</kbd> where <kbd>Ctrl</kbd> is shown.

| Tools | | Document | |
|---|---|---|---|
| <kbd>P</kbd> | Pen | <kbd>Ctrl</kbd> <kbd>S</kbd> | Save |
| <kbd>M</kbd> | Highlighter | <kbd>Ctrl</kbd> <kbd>O</kbd> | Open |
| <kbd>E</kbd> | Eraser | <kbd>Ctrl</kbd> <kbd>T</kbd> | New tab |
| <kbd>S</kbd> | Lasso select | <kbd>Ctrl</kbd> <kbd>F</kbd> | Find |
| <kbd>T</kbd> | Text | <kbd>Ctrl</kbd> <kbd>E</kbd> | Export |
| <kbd>F</kbd> | Shapes | <kbd>Ctrl</kbd> <kbd>M</kbd> | Insert formula |
| <kbd>H</kbd> | Pan | <kbd>Ctrl</kbd> <kbd>G</kbd> | Insert function graph |
| <kbd>1</kbd>–<kbd>9</kbd> | Pen presets | <kbd>Ctrl</kbd> <kbd>Z</kbd> / <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>Z</kbd> | Undo / redo |
| <kbd>Space</kbd> (hold) | Pan | <kbd>Ctrl</kbd> <kbd>0</kbd> | Fit page width |

## Privacy

Your notes never leave your computer. Quire has no account, no cloud sync and no usage statistics, and handwriting recognition runs locally. The only connection it makes on its own is the update check described above, which contacts GitHub to read the latest version number. Feedback is sent only when you press *Send* in the feedback dialog, which shows beforehand exactly what will be transmitted.

Details are in the [privacy policy](PRIVACY.md) (German and English).

## Reporting a problem

Please open an [issue](https://github.com/julianprimetshofer/Quire-releases/issues) and include your operating system, the Quire version (shown at the bottom of *Settings*) and, if possible, the steps that lead to the problem. For problems with pen input, the device and stylus model help a lot.
