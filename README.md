# Lean Canvas

A single-file, offline-capable editor for Ash Maurya's Lean Canvas — the nine-box
adaptation of the Business Model Canvas. Fill in the boxes, then export the canvas
as an editable PowerPoint slide, a one-page PDF, a PNG, or an SVG.

Everything lives in `lean-canvas.html`. There is no build step, no bundler, and no
server-side component.

## Using it

Type directly into any box.

| Key | Does |
| --- | --- |
| `Enter` | Start the next point |
| `Shift`+`Enter` | Line break inside the current point |
| `Backspace` on an empty point | Delete it and move up |
| `Alt`+`↑` / `Alt`+`↓` | Move the current point up or down its box |
| `Escape` | Leave the field |
| `Ctrl`/`Cmd`+`Z` | Undo a delete, move, clear, or import |

**Example** loads a worked canvas — a campus bike repair service — as its own tab.
Nine empty boxes is the intimidating part of the exercise, so read one, argue with
it, then delete it. Its unfair advantage is deliberately blank, which is step 9's
own advice.

### Moving points around

Every point has a bullet to its left. **Drag** it to reorder within a box or to
move it into a different box — handy when something you wrote as a solution turns
out to be a channel. Drop it on another point to land above or below that point;
drop it anywhere else in a box to go to the end.

**Click** the same bullet for a menu: move up, move down, or send the point to any
other box by name. Drag events never fire on a touchscreen, so on a phone or tablet
the menu is the way to do it.

Deleting a point that had text offers an **Undo** in the toast. `Ctrl`/`Cmd`+`Z`
does the same, except while the cursor is inside a field — there it stays out of
the way so the browser's own per-field undo still walks back through your typing.

### Guide me

**Guide me** dims everything except the current step, scrolls to it, and puts the
cursor in it, walking through Maurya's fill order — which is deliberately not the
reading order of the grid:

> problem → customer segments → unique value proposition → solution → channels
> → revenue streams → cost structure → key metrics → unfair advantage

If the box for a step is empty, it opens a point for you, so **Next** always lands
somewhere you can start typing.

### Canvases

**Tabs** hold multiple canvases. Maurya's advice is one canvas per customer segment
rather than one canvas listing several segments in box 2.

With more than one canvas open the tab row offers **Delete this one**. With a single
canvas there is nothing to delete into, so the same control reads **Clear this one**
and empties it instead. Both are undoable.

On a narrow screen the grid collapses to a single column in fill order, so the
phone layout becomes the guided path.

## Exports

- **PowerPoint slide** — one 16:9 slide built from real shapes and text boxes, so
  it stays editable in PowerPoint or Keynote. Not a screenshot.
- **Print / Save as PDF** — the browser's own print dialog against a print
  stylesheet: one landscape page, the toolbar and tabs stripped out, the full
  nine-box grid even if you built the canvas on a phone. Choose "Save as PDF" as
  the destination to get a file. Untouched points are left off the page.
- **Image** — 2400 × 1350 PNG, sized for a slide.
- **Image, large** — 4800 × 2700 PNG, for a poster or a large print.
- **Vector image** — SVG at any size. Line breaks are measured and baked in when
  the file is written, since SVG has no automatic text wrapping.
- **Canvas file** — JSON of every canvas, round-trips through Import.
- **Copy as text** — plain outline to the clipboard.

The slide, the images, and the SVG are drawn from the same layout function,
measured in inches, and share one text fitter that shrinks points until they fit
their box — so they match each other and always render the full nine-box grid.

Printing makes the same bargain by a different route. A textarea is only as tall
as the height JavaScript measured for it on screen, so printing one used to cut
points off the page; the printed page renders a plain-text copy of each point
instead, which flows to whatever height it needs. If a box still holds more than
its printed height, the type in that box alone steps down until it fits, as far
as 5pt. A box too full even for that is named in a warning rather than quietly
trimmed.

## Storage

Canvases autosave to `localStorage` under the key `leancanvas.v1`. That is
per-browser and per-origin: nothing is uploaded anywhere, and nothing syncs
between machines. Use the JSON export to move work around or to back it up.

Importing a file asks whether to **replace** what is open or **add alongside** it,
but only when there is work that replacing would drop. Either way the import is
undoable.

## Serving it locally

`localStorage` is scoped by origin. Opening the file directly with `file://`
gives you an opaque origin — some browsers hand out no storage at all there, and
others share one bucket across every local file you open. Serve it over
`http://localhost` instead, which gives it a stable origin of its own:

```sh
# Python (already installed on macOS and most Linux)
python3 -m http.server 8000

# or Node
npx serve .

# or PHP
php -S localhost:8000
```

Then open <http://localhost:8000/lean-canvas.html>.

Any static host works for a permanent home — GitHub Pages, Netlify, Caddy, an
S3 bucket. There is nothing to configure.

## Downloads in two environments

The page detects at load whether it is running inside the Claude artifact
runtime:

```js
const IN_ARTIFACT = !!(window.claude && typeof window.claude.use === "function");
```

Inside that runtime, plain `<a download>` links are inert, so files go through
the platform's `downloads` capability and the viewer confirms each save.
Anywhere else, the page falls back to an object URL and a synthetic anchor
click. The export buttons behave the same either way. Where saving is
unavailable, Print and Copy as text still work.

`Copy as text` has a matching fallback: `navigator.clipboard` needs a secure
context, so on `file://` it drops to a selection-based copy, and failing that
offers the outline as a `.txt` download.

## Network

Two requests at load, both from CDNs:

- Google Fonts — Bricolage Grotesque and Public Sans
- jsDelivr — PptxGenJS 4.0.1, used only for the PowerPoint export

Block both and the tool still runs: you get system fonts, and the PowerPoint
option reports that the library failed to load. Every other export is
dependency-free — Print uses a stylesheet, PNG uses the Canvas 2D API, and SVG
is assembled as text.

If you are teaching somewhere with unreliable wifi, download
`pptxgen.bundle.js` next to `lean-canvas.html` and point the `<script>` tag at
it, so the PowerPoint export stops depending on the network. That trades the
single-file property for a working export on a bad day.

## Browser support

Any current Chrome, Firefox, Safari, or Edge. Uses CSS Grid, `canvas.toBlob`,
the HTML5 drag-and-drop API, and `:has()` in the print stylesheet — where
`:has()` is missing, an untouched point prints as a bare dash rather than being
hidden. Per-box type sizing for print runs on `beforeprint`; where that never
fires, everything still prints, and only a box holding more than its printed
height is clipped. Respects `prefers-reduced-motion` and `prefers-color-scheme`;
the canvas sheet stays paper-white in dark mode, since it is a document, while
the surrounding chrome darkens.
