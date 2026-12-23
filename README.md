# Lucasta Website Redesign — entire project

This project’s pages, files, and uploads as this browser tab had them at export.
Anything left out is listed below.

## Contents

- `About.dc.html`
- `Contact.dc.html`
- `Doors.dc.html`
- `Facades and Railings.dc.html`
- `Home Black.dc.html`
- `Home Dark Grey.dc.html`
- `Home.dc.html`
- `How It Works.dc.html`
- `Interior Glass.dc.html`
- `Lucasta Scroll Story v2.dc.html`
- `Lucasta Scroll Story.dc.html`
- `Lucasta Website v2.dc.html`
- `Lucasta Website.dc.html`
- `Performance.dc.html`
- `SiteFooter.dc.html`
- `SiteHeader.dc.html`
- `Windows.dc.html`
- `animations/door-folding.svg`
- `animations/door-hinged.svg`
- `animations/door-lift-and-slide.svg`
- `animations/door-pivot.svg`
- `image-slot.js`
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
- `media/thumb-doors.jpg`
- `media/thumb-facades.jpg`
- `media/thumb-fluted.jpg`
- `media/thumb-partitions.jpg`
- `media/thumb-railings.jpg`
- `media/thumb-windows.jpg`
- `media/windows-2.jpg`
- `support.js`
- `_runtime/` — what runs the pages in a browser; not part of the design

## Door animations

`animations/` holds the four door plans as standalone animated SVGs — the source copies,
with their content credentials intact.

`Doors.dc.html` does not link to them; it inlines a copy of each (without the C2PA
metadata block) into the matching card. That is deliberate: the drawings only animate
while their card is hovered, and CSS cannot reach inside an `<img>`, so the SVG has to
be part of the page. Play and pause are CSS; a small script in the page head rewinds a
door to shut when the pointer leaves, so each hover starts from closed.

To change a drawing, edit it in `animations/`, then paste the new `<svg>` over the old
one in the matching card in `Doors.dc.html`, keeping its `style` and `aria-label`.

## Viewing

Unpack the zip, then double-click a page to open it. Each page has one added script tag, which loads `_runtime/open-from-disk.js`.
`_runtime/` holds copies of the text files as they were at export, so a page opened this way doesn’t show later edits to them. Files over 8 MB have no copy, and copies stop at 128 MB in all.
After editing, or if a page looks empty or broken, start a local web server in this folder (for example `python3 -I -m http.server`) and open the page through it.
A page that relies on the editor, or calls Claude, may not run from a folder.

## Left out of this export

This export leaves out files the editor keeps for its own use. It also leaves out hidden files
(files whose names start with a dot), except the ones a page saves for itself.
