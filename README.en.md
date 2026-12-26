# Celo

**Frame-by-frame 2D animation for Windows**, made for the way Japanese animators work: key drawings, in-betweens, exposure sheets, storyboards, camera framings.

### [⬇ Download Celo for Windows](https://github.com/incerd00/celo/releases/latest/download/Celo.exe)

A single file, nothing to install, no account. Windows 10 or 11, 64-bit. · [What's new (in French)](https://github.com/incerd00/celo/releases) · [Français](README.md)

The screenshots show the French interface. Celo is also available in English, Japanese, Korean and Simplified Chinese: **Édition > Préférences > Langue**.

![The Celo window: the drawing with its onion skin, the timeline, the layers and the exposure sheet](images/celo.png)

## What Celo does

### Animate

![Mochi, a small character, jumps in a meadow](images/animation.gif)

- **A timeline made of drawings**: hold a drawing for 1, 2, 3 frames or more, and drag it to change the timing.
- **Onion skin** and **light table** to draw between two keys, with an in-between helper that places marks and never draws for you.
- **Playback prepared in advance**, looping, with sound (WAV, MP3, M4A…).
- Import a video, pictures and sound, as reference.

### The exposure sheet writes itself

Place your drawings on the timeline and Celo fills in the sheet with the notations used in Japanese studios: ① key, △ reference, 、 in-between, 止メ, リピート, 逆シート, ×, camera moves, slides and fades. Dialogue, sound effects and the memo are a double-click away.

<a href="images/feuille-complete.png"><img src="images/feuille-exposition.png" width="560" alt="An exposure sheet filled in by Celo"></a>

Click the sheet to see it whole. Exports to PDF, PNG and XDTS.

### Storyboard

The page fills in while you draw: picture, action, dialogue and time of each panel. The storyboard also plays as an animatic in the timeline, and exports to PDF or PNG.

![A storyboard in Celo: the current panel and the whole page](images/storyboard.png)

### Colour quickly and cleanly

- **Bucket** that reaches the very tips of hair and goes under the lines.
- **Fill brush**: brush over the small gaps you missed, they fill when you lift the pen. Lines and colours already laid do not change.
- **Enclose and fill**: circle an area, everything closed inside takes the colour.
- **Replace a colour** on one drawing or on the whole track, airbrush and gradient inside an area.

![Before, during and after a pass of the fill brush](images/remplissage.png)

**Colour palette**: drop a picture and its main colours are sorted for you. Or keep the picture in view and pick from it.

![The colour palette: colours taken from a picture, and the picture to pick from](images/palette.png)

### Camera

Pans, zooms, rotations and shakes with keyframes. Framings are marked Ⓐ, Ⓑ, Ⓒ on the layout and on the exposure sheet.

<img src="images/camera.png" width="720" alt="A layout with its three framings">

### Draw

- Adjustable sketching, inking and painting brushes, with stabilization and pen pressure (Windows Ink or WinTab).
- **Raster and vector layers**: on a vector layer, lines stay editable.
- Symmetry, perspective ruler, liquify, selection, transform, curves and shapes.
- A reference window to keep pictures next to the drawing.
- **Illustration mode**, without the timeline.

### With your other software

| | Formats |
|---|---|
| **Open** | Celo projects, Clip Studio Paint `.clip` files (layers, animation folders, timing), PNG, JPEG, WebP, TIFF… pictures |
| **Import** | Clip Studio Paint brushes `.sut` / `.sutg`, sounds, videos |
| **Export** | pictures and sequences in PNG, JPEG, BMP, TGA, TIFF · animated GIF and PNG · MP4 video · cels sorted in folders · XDTS |

Not everything in a `.clip` file or a `.sut` brush carries over: some blend modes and brush effects have no equivalent. Celo tells you what is missing when it opens a `.clip`, and never changes the original file.

## Install

1. Download **[Celo.exe](https://github.com/incerd00/celo/releases/latest/download/Celo.exe)**.
2. Double-click it. That is all.

Celo is not digitally signed. On first launch, Windows may say it protected your PC: click **More info**, then **Run anyway**.

## Updates

At each launch, Celo checks whether a newer version has been published here, downloads it in the background, verifies it, and uses it **the next time you start it**. Updates never touch your settings, shortcuts, brushes, templates or projects. To turn them off, create an empty file named `sans-mise-a-jour` in `%LOCALAPPDATA%\Celo`.

## Uninstall

Delete `Celo.exe` and the folder `%LOCALAPPDATA%\Celo`. Your settings and projects stay; to remove the settings too, delete `%APPDATA%\GengaStudio`.

---

Mochi and the drawings on this page were made to show Celo. Clip Studio Paint is a trademark of its publisher; Celo is not affiliated with it.
