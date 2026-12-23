# FrameShift Studio

A browser-based before/after image comparison and collage tool.

**Live app:** https://yelramm.github.io/frameshift-studio/

## Features

- Drag and drop two photos for slider comparison. Filenames containing `before` or `after` auto-assign to the matching slot.
- Switch left/right comparison direction and customize label background, transparency, corners, font and size.
- Choose a canvas ratio and paced playback style.
- Export GIF and browser-supported video (MP4 where available, otherwise WebM), plus WebP and lossless PNG stills.
- Static BA collage mode supports batch images, editable per-cell labels, rows, columns, spacing, image fit, typography, stroke and alignment controls.
- Photos are processed in the browser; there is no upload backend.

## Run locally

Open `index.html` in a modern browser, or serve this directory with any static web server.

## Notes

GIF uses a 256-color palette and needs an internet connection to load its encoder from cdnjs. Browser WebP output is a highest-quality still and is not guaranteed lossless. MP4 support depends on browser encoders; WebM is the fallback. The static collage mode was rebuilt from the available feature description of the prior tool, not copied line-for-line from its HTML.

## GitHub Pages

Pages is configured to publish this repository from the `main` branch root.
