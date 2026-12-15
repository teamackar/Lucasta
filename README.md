# Lucasta Website Redesign — entire project

This project’s pages, files, and uploads as this browser tab had them at export.
Anything left out is listed below.

## Contents

- `Lucasta Scroll Story.dc.html`
- `Lucasta Website v2.dc.html`
- `Lucasta Website.dc.html`
- `image-slot.js`
- `media/act1-hillside.mp4`
- `media/act1-poster.jpg`
- `media/act2-dusk.mp4`
- `media/act2-poster.jpg`
- `media/thumb-doors.jpg`
- `media/thumb-facades.jpg`
- `media/thumb-fluted.jpg`
- `media/thumb-partitions.jpg`
- `media/thumb-railings.jpg`
- `media/thumb-windows.jpg`
- `support.js`
- `_runtime/` — what runs the pages in a browser; not part of the design

## Viewing

Unpack the zip, then double-click a page to open it. Each page has one added script tag, which loads `_runtime/open-from-disk.js`.
`_runtime/` holds copies of the text files as they were at export, so a page opened this way doesn’t show later edits to them. Files over 8 MB have no copy, and copies stop at 128 MB in all.
After editing, or if a page looks empty or broken, start a local web server in this folder (for example `python3 -I -m http.server`) and open the page through it.
A page that relies on the editor, or calls Claude, may not run from a folder.

## Left out of this export

This export leaves out files the editor keeps for its own use. It also leaves out hidden files
(files whose names start with a dot), except the ones a page saves for itself.
