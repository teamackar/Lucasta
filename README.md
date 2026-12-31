# Lucasta Website Redesign — entire project

This project’s pages, files, and uploads as this browser tab had them at export.
Anything left out is listed below.

## Contents

Ten pages, two shared components, and what they use. `Home.dc.html` is the
home page; `index.html` only forwards `/` to it, so a web server opens the
site at its root. Everything here is linked from the site: the draft and
variant pages that came with the export have been removed.

### Pages

- `About.dc.html`
- `Contact.dc.html`
- `Doors.dc.html`
- `Facades and Railings.dc.html`
- `Home.dc.html`
- `How It Works.dc.html`
- `Interior Glass.dc.html` — titled "Glass" on the site
- `Partitions.dc.html`
- `Performance.dc.html`
- `Windows.dc.html`

### Shared components

- `SiteHeader.dc.html`
- `SiteFooter.dc.html`

### Animation sources

The drawings are inlined into `Doors.dc.html`, `Windows.dc.html` and
`Partitions.dc.html`; these are the standalone originals, kept as source and not
loaded by any page.

- `animations/door-folding.svg`
- `animations/door-hinged.svg`
- `animations/door-lift-and-slide.svg`
- `animations/door-pivot.svg`
- `animations/window-casement.svg`
- `animations/window-fixed.svg`
- `animations/window-sliding.svg`
- `animations/window-tilt-and-turn.svg`
- `animations/partition-telescopic.svg`
- `animations/partition-sliding.svg`
- `animations/partition-bi-fold.svg`
- `animations/partition-synchronised.svg`
- `animations/partition-shower-cubicle.svg`

### Media

- `media/Portrait_vid1.mp4`
- `media/Portrait_vid2.mp4`
- `media/act1-hillside.mp4`
- `media/act1-poster.jpg`
- `media/act2-dusk.mp4`
- `media/act2-poster.jpg`
- `media/doors-2.jpg`
- `media/doors-3.jpg`
- `media/facades-3.jpg`
- `media/main-doors.jpg`
- `media/main-facades.jpg`
- `media/main-fluted.jpg`
- `media/main-partitions.jpg`
- `media/main-railings.jpg`
- `media/main-windows.jpg`
- `media/place-home.jpg`
- `media/place-work.jpg`
- `media/thumb-facades.jpg`
- `media/thumb-fluted.jpg`
- `media/thumb-partitions.jpg`
- `media/thumb-railings.jpg`
- `media/thumb-windows.jpg`
- `media/windows-2.jpg`

### Supporting files

- `index.html` — redirect to the home page
- `support.js` — renders the `.dc.html` pages in the browser
- `_runtime/` — what runs the pages from `file://`; not part of the design

## Door, window and partition animations

`animations/` holds the four door plans, the four window drawings and the five
partition plans as standalone animated SVGs — the source copies, with their content
credentials intact.

The pages do not link to them; each inlines a copy of every drawing it needs (without
the C2PA metadata block) into the matching card. That is deliberate: the drawings only
move while their card is hovered, and CSS cannot reach inside an `<img>`, so the SVG
has to be part of the page.

The two copies now differ in how they move. The files in `animations/` still run the
old looping keyframes, so they animate on their own when opened alone. The inlined
copies have been rewritten as CSS transitions driven by one switch, `--lc-open`, set on
the card: 0 is shut, 1 is open. Every moving part reads it through `calc()`, so a card
opens when the switch turns over and shuts by running the same transitions backwards
from wherever they had reached, without jumping. Each card carries its own switch, so
one never triggers another. The speed is set in one place per page, by `--lc-dur` and
`--lc-stg` on `.lc-doorcard` or `.lc-partcard` in that page's own stylesheet.

`Partitions.dc.html` works exactly the same way, on `.lc-partcard`. Two things there
are worth knowing. The middle leaf of the telescopic plan hangs back for the first
third of the travel and then catches up — that lag is the carrier picking it up, and
its delay is a fixed fraction of `--lc-dur` rather than a reading of the switch, so it
is there in both directions. And the shower cubicle was drawn with its water running
behind a shut screen; on the page the water is on the switch with everything else, so
it shows while the screen is open. Without that, the card would trickle away on its
own in a page where nothing moves unless it is asked to.

Three things set the switch: `:hover`, behind `@media (hover:hover)` so a touch screen's
stuck hover cannot wedge a door open; `:focus-within`; and `.lc-tap-open`, which the
page's script toggles on tap where there is no hover to read. On a touch screen each
card shows a "Tap to open" pill until that card has been opened once (`.lc-seen`).

Below 760px the cards leave the grid and stack: each pins just under the fixed header as
it arrives, tops stepped 12px apart, so the next card rides up and settles on top of the
last and a sliver of every card underneath stays visible.

Two traps to know before editing the page's inline `<script>`, both of which cost a
debugging session already:

- The runtime rewrites any camelCase word followed by `=` into an `sc-camel-*` attribute
  name, anywhere in the source, script included. A line like `var canHover = ...` is
  silently mangled into something that will not parse. Keep identifiers in inline
  scripts lower case.
- The script runs **twice**: once as the browser parses it, and again when the runtime
  mounts a copy into the head. Anything with a side effect has to be guarded, which is
  what the `window.lcdoors` flag at the top is for. Unguarded, every tap toggled the
  card twice and cancelled itself out, which looked exactly like the tap doing nothing.

The tap itself is read from `pointerdown`/`pointerup`, not `click`: Safari on iOS will
not deliver a click on a plain element like this card to a listener on the document.
Comparing the two tells a tap apart from the start of a scroll, and `pointerType` decides
per event whether a finger or a mouse is in play, so a device with both behaves.

To change a drawing, edit it in `animations/`, then paste the new `<svg>` over the old
one in the matching card in `Doors.dc.html`, keeping its `style` and `aria-label`, and
port its `<style>` block to the transition form the other cards use.

### Windows

`Windows.dc.html` carries the same card as the Doors page — one `--lc-open` switch per
card, set by hover behind `@media (hover:hover)`, by `:focus-within`, and by
`.lc-tap-open` on a tap; the same "tap to open" hint; the same stack below 760px; the
same `--lc-dur`, so both pages run at one speed.

What differs is underneath. These four drawings are SMIL, not CSS: each has a whole
open-and-shut cycle baked into one clock, with the sash shapes morphing through
perspective, which no CSS transform can express. Rather than re-cut them, the page
winds each SVG's clock by hand.

Every `<animate>` in the inlined copies carries `begin="indefinite"`, which is the one
thing to preserve when editing them. As authored they are `repeatCount="indefinite"`
with no `begin`, so they start themselves the moment they reach the page and loop for
ever: a card would sit there opening and shutting on its own, whether or not anyone was
pointing at it, and pausing them from script only ever caught up after the fact — late
on a slow load, and not at all if the page re-rendered the node or the script never ran.
`begin="indefinite"` leaves them inactive instead, so an undriven drawing sits at the
shut state its own attributes carry, and the script starts them with `beginElement()`
once it has the clock paused at nought. Nothing moves unless the page moves it. A card whose switch reads 1 winds forward
to the moment the window stands open; a card let go winds back to zero from wherever it
had reached, which is what gives the reverse. Every SVG keeps a clock of its own, so no
card can move another, and nothing moves until the page has wound it.

Two attributes on each inlined `<svg>` drive this:

- `data-open` — the moment, in seconds on that SVG's own clock, at which the window
  stands open. Taken from the drawing's held frames: casement 3.7, sliding 3.4, tilt and
  turn 9.3, fixed 4.8.
- `data-travel` — how long the winding takes, as a multiple of `--lc-dur`. The tilt and
  turn card performs both of its moves in one pass, so it is given 2; the fixed card is
  a band of daylight crossing the glass rather than an opening, and reads better a
  little slower, so it is given 1.25.

Re-cutting a drawing means re-reading its held frames for a new `data-open`. The holds
are the stretches where no `<animate>` is changing value.

## Viewing

Serve the folder (for example `python3 -I -m http.server`) and open `/`, which forwards to the home page. Or double-click a page to open it from the folder. Each page has one added script tag, which loads `_runtime/open-from-disk.js`.
`_runtime/` holds copies of the text files. They were frozen at export, but every edit since has been written back into them, so a page opened from the folder matches the source. **Any further edit to a `.dc.html` file must be mirrored into `_runtime/files/<name>.dc.html.js`, or the `file://` view will silently show the old page.** Files over 8 MB have no copy, and copies stop at 128 MB in all.
After editing, or if a page looks empty or broken, start a local web server in this folder (for example `python3 -I -m http.server`) and open the page through it.
A page that relies on the editor, or calls Claude, may not run from a folder.

## Left out of this export

This export leaves out files the editor keeps for its own use. It also leaves out hidden files
(files whose names start with a dot), except the ones a page saves for itself.
