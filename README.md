# Parallax_Effect

## Overview

This is a small static demo that implements a parallax effect using only HTML and CSS (no JavaScript). The design places multiple visual layers at different 3D depths so they move relative to the viewport and create a sense of depth when scrolling.

## Files

- [index.html](index.html): The project entry point. Contains the markup for the hero section (with layered images) and several content sections that use fixed background images.
- [style.css](style.css): All styles for the layout and the parallax behavior.
- Images: The project references several image files you should include in the same folder: `background.png`, `foreground.png`, `Biking.jpg`, `Paragliding.jpg`, `Surfing.jpg`.

If any image is missing the layout will still render but the visual effect will be incomplete.

## How the parallax effect works (implementation details)

1. 3D perspective + transformed children

    - The outer `#wrapper` element sets a 3D perspective with `perspective: 10px;`. This defines a viewing distance for 3D transforms and is the basis for the parallax illusion.
    - The `.container` uses `transform-style: preserve-3d;` so its child elements can be positioned in 3D space (along the Z axis).

2. Layer depth with `translateZ()` and `scale()`

    - The images used as layers are given different Z translations in `style.css`:
      - `.background { transform: translateZ(-40px) scale(6); }` — placed far behind the viewer and scaled up to fill the view.
      - `.foreground { transform: translateZ(-20px) scale(3); }` — placed between the background and the hero text.
    - Elements translated further away (more negative Z) appear to move slower relative to the viewport during scrolling, creating the parallax effect.

3. Absolute positioning and stacking

    - The layered images use `position: absolute` and `object-fit: cover` to fill the hero area and remain visually aligned.
    - Z-index values (and negative z-index in this CSS) are used to keep the hero text above/between layers. The hero heading (`h1`) is positioned absolutely and visually sits in front of the background layers.

4. Fixed background sections

    - Further down the page there are `.bg` sections (e.g., `.bg1`, `.bg2`, `.bg3`) which rely on `background-attachment: fixed;`. This CSS makes the background image remain fixed relative to the viewport while the content scrolls over it, giving an alternate parallax-like effect.

## How to run / preview

1. Place the project folder contents (including the referenced images) in a local folder.
2. Open `index.html` directly in your browser by double-clicking it or using your browser's "Open File" option.
3. (Optional) For a better development experience (live reload), use an HTTP server. Examples:

   - macOS / Python 3:

     ```bash
     cd /path/to/Parallax_Effect
     python3 -m http.server 8000
     # then visit http://localhost:8000
     ```

   - Or use the VS Code Live Server extension and open `index.html`.

## Notes, tips and troubleshooting

- The visual strength of the parallax depends on `perspective` and the `translateZ` values. Smaller perspective values and larger Z differences increase the perceived depth — experiment to taste.
- `background-attachment: fixed;` may be subject to performance differences on mobile browsers; some mobile browsers ignore or limit the effect. Consider using a CSS/JS fallback for mobile if you need consistent behavior.
- Keep high-resolution images for the background layers to avoid pixelation when they are scaled up (e.g., `.background` uses `scale(6)`).
- If text appears behind images, tweak `z-index` or positioning in `style.css` to ensure correct stacking.

## What I used

- HTML5 for the structure (`index.html`).
- CSS3 for layout and visual effects (`style.css`) — specifically:
  - `perspective` and 3D transforms (`translateZ`, `scale`).
  - `transform-style: preserve-3d` to enable child element 3D positioning.
  - `background-attachment: fixed` for fixed background parallax sections.
  - Flexbox for centering the hero content.
- No JavaScript required — the effect is accomplished purely with CSS transforms and background behavior.

## License & Credits

This is a simple demo; include any image assets with appropriate licenses. You can reuse or adapt the code as you like.

---


