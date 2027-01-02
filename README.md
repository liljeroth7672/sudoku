# Sudoku

A web app for solving printed sudokus on a phone, tablet or computer. Take a photo of a puzzle, or let the app make one, and solve it on screen.

Everything runs on the device. There is no server, no account and no tracking.

**The code was written by Claude, Anthropic's AI model, not by me.** I came up with the idea and decided how the app should work. Claude wrote the app, trained the digit reader, and drew the icon. It also wrote this readme. The app does not use Claude when it runs.

## Features

- Reads a printed sudoku from a photo, or lets you type one in
- Makes new puzzles at five levels: Easy, Medium, Hard, Expert and Extreme
- Checks that a photographed or typed puzzle has exactly one solution, warns you if not, and tells you its level
- Marks and pencil notes, with automatic notes
- Cell first or digit first entry
- Highlights every mark and note of the chosen digit
- Undo, redo, hints with a reason, mistake check and solver
- Works offline and saves progress on the device
- Light and dark mode

## Install on iPhone or iPad

1. Open the app's address in Safari.
2. Tap **Share**, then **Add to Home Screen**, then **Add**.
3. Open it once from the icon while online. After that it works offline.

On other devices, open the address in a browser. Most browsers can also install it as an app.

## Use

1. Tap **Photo** and take or choose a picture. Keep the whole grid in view, flat and in focus.
2. Compare the digits with your puzzle. Uncertain cells are marked. To correct a cell, tap it and then a digit.
3. If the red outline does not match the grid, drag its corners.
4. Tap **Start solving**.

| Button | What it does |
| --- | --- |
| ? | Opens the instructions |
| New | Makes a new puzzle at the level you choose |
| Marks / Notes | Switches between real digits and pencil notes |
| Cell first / Digit first | Sets whether you choose the cell or the digit first |
| Auto notes | Turns notes with every possible digit on and off. Off brings back your own notes |
| Hint | Shows the easiest next step and explains it: a digit to fill in, or notes to remove. Chains are drawn on the board |
| Check | Underlines wrong digits |
| Solve | Fills in the solution. Undo takes you back |
| Restart | Clears your marks and notes. Undo brings them back |
| Edit printed digits | Corrects a misread digit after you have started, and keeps your marks and notes |

In marks mode, the chosen digit is highlighted in both marks and notes. In notes mode, only notes are highlighted.

Keyboard: arrow keys move, `1`–`9` enter a digit, `Backspace` erases, `N` switches marks and notes, `D` switches cell and digit first, `Ctrl+Z` undoes and `Ctrl+Shift+Z` redoes.

## Put it online

The app is a set of static files with no build step. Any web host with https works. Keep all files in the same folder.

With GitHub Pages:

1. Upload the files to a public repository.
2. Go to **Settings → Pages** and choose **Deploy from a branch**.
3. Choose the branch **main** and the folder **/(root)**, then **Save**.

To run it on your own computer, start a local server in the folder and open <http://localhost:8000>:

```sh
python3 -m http.server
```

## Files

| File | Content |
| --- | --- |
| `index.html` | The app: photo reading, sudoku logic and interface |
| `digits.js` | The trained network that recognises digits |
| `sw.js` | Keeps a copy on the device for offline use |
| `manifest.webmanifest` | App name, colours and icons |
| `icon-*.png` | App icons |
| `font.woff2` | Schibsted Grotesk |
| `font-license.txt` | Licence for the font |
| `LICENSE` | Licence for the app |

After an update, the new version shows the second time the app is opened.

## How the photo is read

1. The photo is scaled down and turned to greyscale.
2. The app finds connected dark shapes and picks the one that looks most like a 9 × 9 grid.
3. The grid is straightened to a square and cut into 81 cells.
4. Shadows are removed from each cell, and the digit is cut out.
5. A small neural network (400 inputs, 96 hidden units, 9 outputs) reads the digit. Readings with less than 90% confidence are marked.

The network was trained on 70,000 generated images of printed digits. On fonts it had not seen, it read about 99% of the digits correctly.

## Levels

A puzzle's level is the hardest technique needed when you always take the easiest step available.

| Level | Techniques |
| --- | --- |
| Easy | Singles, with 36 or more digits given |
| Medium | Locked digits, pairs, triples and quads |
| Hard | X-wing, finned X-wing, swordfish, XY-wing, XYZ-wing |
| Expert | Finned swordfish, jellyfish, finned jellyfish, turbot fish, XY-chain |
| Extreme | Alternating chains with up to seven strong links |

The generator fills a grid at random, then removes digits as long as the solution stays unique. It keeps the puzzle only if the level is right. Uniqueness is checked by backtracking, always continuing from the cell with the fewest options.

Some photographed puzzles need techniques beyond these. The app then says "Beyond Extreme", and a hint may give the answer without a reason.

## Limits

- Reads printed digits only, not handwriting.
- Expects dark digits on a light background, and a photo that is roughly upright.
- Tested on simulated photos, not yet systematically on real ones.
- Progress is stored on each device and is not shared between devices.

## Licence

The app is under the MIT licence, see `LICENSE`. The font, Schibsted Grotesk, is under the SIL Open Font License 1.1, see `font-license.txt`.

## Credits

Idea and design decisions: [liljeroth7672](https://github.com/liljeroth7672). Code, digit reader, icon and readme: [Claude](https://claude.com), by Anthropic.
