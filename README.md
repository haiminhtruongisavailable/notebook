# Notebook

A browser notebook for notes, connections, drawings and freehand range cuts. Open the [live app](https://haiminhtruongisavailable.github.io/notebook/) — no account, no install. Your work stays in *your* browser (`localStorage` / IndexedDB) or in a `.json` file you save yourself. Nothing is sent to a server.

## Shortcuts

Press `?` in the app for the full list. Everything works from the keyboard; the mouse is optional.

| Do | Keys |
|---|---|
| New note at the centre | `Enter` with nothing selected (or double-click) |
| Edit selected note | `Enter` or `F2` |
| Child / sibling note | `Tab` or `T` / `Ctrl+Enter` |
| Connect to another note | `C`, then type a name or use arrows, `Enter` |
| Pen / highlighter / lasso / eraser | `P` / `M` / `Q` / `E` |
| Cut a freehand range | `Q` to draw a loop, then **Cut range** or `Ctrl+X` |
| Options bar | `/`, then arrows and `Enter` |
| File menu | `Alt+F` |
| New notebook | `Ctrl+N` |
| Open a `.json` file | `Ctrl+O`, or drag a `.json` onto the page |
| Save (in place) | `Ctrl+S` |
| Save as | `Ctrl+Shift+S` |
| Free-shape region | `B`: click points or drag freehand, `Enter` or the first point closes |
| Edit points | `Shift+E` turns a rectangle or ellipse into a free shape; drag points, `+` adds one |
| Smooth / sharp boundary | `U` |
| Fill on / off | `Shift+F` |
| Resize with 8 handles | drag a handle; `Shift` keeps the ratio, `Alt` from the centre, `Ctrl` turns snapping off |
| Multi-point wire bends | select a connection, drag a dot to bend, drag a `+` to add a point, double-click or `Del` removes it |
| Undo / redo | `Ctrl+Z` / `Ctrl+Y` |
| Zoom / fit | `+` `-` / `F` |

## Update later

Replace `index.html` in this repo with a new copy of the app and push to `main`. GitHub Pages will republish automatically.
