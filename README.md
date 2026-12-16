# Koma CBZ reader

A comic and manga reader for `.cbz` / `.zip` files that runs entirely in the browser. Nothing is uploaded: files are read on your device and kept in the browser's IndexedDB storage.

**Live site:** https://kuberrr0.github.io/Web-Reader/

## Features

- Library shelf with covers, search, sorting and reading progress
- Single page, two-page spreads (wide pages shown alone, optional cover page) and vertical webtoon strip
- Left-to-right or right-to-left (manga) reading; auto-detected from `ComicInfo.xml`
- Fit to screen, width, height or original size; pinch, Ctrl + wheel and double-click zoom with drag to pan
- Tap zones, swipe, keyboard shortcuts (press `?`), wheel-to-turn at page edges, page slider
- Page thumbnails, bookmarks, remembers your page, "read next" at the end of a book
- Full screen, background colour and brightness controls, auto-hiding controls
- Open folders of images as books (subfolders are read as chapters, in natural order), by picker or drag and drop
- Image adjustments: brightness, contrast, saturation, warmth, grayscale, invert, sharpen, presets, automatic margin trimming, rotate and mirror, and saving an edited page as PNG
- Library editing: title, series, volume, author, tags, favorites, custom covers (any page or an uploaded image), per-book reading direction and layout, progress reset; filters by status, favorites and tags; series and progress sorting; multi-select to mark finished or unread, tag, favorite or delete many books at once
- Built-in sample book to try it out

No build step and no dependencies: a single `index.html` with its own ZIP reader (uses the browser's `DecompressionStream`).
