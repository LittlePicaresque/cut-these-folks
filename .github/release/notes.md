**First public beta of Cut These Folks.** It turns one picture of a character into a PNG without a background, a scene on your own background and a coloured 3D figure, in your browser, without the internet and without AI. The PNG and the scene are the finished part. The 3D figures are an experiment. They work best for one standing character seen from the front.

## Changes
- **Cutout:** an automatic first result, green and red strokes, and a loop for one part or the whole character. White clothes on white paper stay when they have an outline. The program fills holes that it is sure about and asks about the others, all at once.
- **Picture files:** transparent PNG, WebP at full size, and a square WebP portrait of at most 1360 × 1360 px.
- **Scene:** up to six characters on your own background or a plain colour, with one shadow, in six formats, saved as PNG, JPEG or WebP.
- **Save work:** the picture with all strokes, points, weapons, colours and the scene in one `.cutfolks` file on your computer. **Open work** brings it back.
- **Phone:** cutting out, saving the PNG and the scene work on a small screen. Large photos are made smaller first.
- **Colours:** new colours for whole parts, on the picture and on the figure, with light and shadow kept.
- **3D figure (experimental):** four short steps, points and pose, head and hair, weapons and things, depth. Then the front and the side stand next to each other, with six tools.
- **Points (experimental):** the program suggests points on the figure, asks about the unsure ones, and lets you correct them. Drag a point and the part bends or stretches.
- **Head and body (experimental):** a person gets a ready head with a layer of hair and a ready body, fitted to the picture. A closed helmet is recognised.
- **Weapons and things (experimental):** long weapons and round shields are found in the picture and become solid, smooth bodies. Add others from a list of 30.
- **Shape (experimental):** dots on the head, the clothes, the back or any part inside a loop. Pens pull, raise, press and smooth, and add studs and spikes.
- **Remove and smooth (experimental):** draw around a piece or a line across it.
- **Templates (experimental):** a person, a robe, a rider and an animal, or your own STL or GLB.
- **Figure files (experimental):** coloured GLB and PLY, STL for printing, a paper figure, a PNG of any view, and a ZIP for Tabletop Simulator. Ready STL and GLB files can be made smaller.
- **Undo and redo** for strokes, points and settings. Interface in English and Polish.

## How to run
Download `cut-these-folks-0.1.0-beta.1.html` and open it in a browser. There is nothing to install, and it works without the internet.

## What has been tried
- Tried: the whole way in Chrome on Windows and on an Android phone, and a 3D figure loaded into Alchemy RPG.
- Not tried yet: Safari, a real 3D print, and figures in Blender or Tabletop Simulator.

## Known problems
- A character in the colours of its background needs several strokes.
- The sides and the back of a figure are guesses. Rich patterns turn into patches there.
- The steps and most tools of the figure need a window at least 1081 px wide.
- Short weapons, flails, crossbows, books, bags and shields behind the body have to be added by hand.
- The README has the full list.

## Verification
Compare the checksum of your file with its line in `SHA256SUMS`. Windows: `Get-FileHash <file>`, macOS: `shasum -a 256 <file>`, Linux: `sha256sum <file>`. The README explains it step by step.

You are responsible for having the right to rework the pictures you use.

The code is readable, so that you can check the program before you use it. It is not open source: do not copy it into other projects or make changed versions. The full terms are in `LICENSE`.

---

**Po polsku:** pierwsza publiczna wersja próbna. Pobierz plik `.html` i otwórz go w przeglądarce, niczego nie instalujesz. PNG bez tła i scena to część gotowa, figurki 3D to eksperyment. Opis, sprawdzanie sumy kontrolnej i licencja: [README po polsku](https://github.com/LittlePicaresque/cut-these-folks/blob/main/README.pl.md).

Enjoying it? [Buy me a coffee and see my other work](https://linktr.ee/littlepicaresque).
