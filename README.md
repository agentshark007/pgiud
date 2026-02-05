# PGIUD Python Graphics Engine (v1.1)

PGIUD (PyGame Initialize Update Draw) is a Pythonic, class-based 2D graphics/game engine built on top of PyGame. It provides a simple, structured API for rapid prototyping, teaching, and hobby projects.

This README has been updated for version 1.1.0 — see the changelog below for highlights and migration notes.

---

## Highlights in v1.1.0

- Improved image drawing: scaling, rotation, and optional color tinting (filter) supported via `Window.draw_image`.
- Added rounded-rectangle drawing helper: `Window.fill_rounded_rect`.
- Coordinate system and origin handling expanded via the `Origin` enum (multiple anchors supported).
- Resizable window modes: `Resizable` enum (none, width, height, both, aspect) with proper resize handling.
- Better alpha handling across drawing APIs and non-fatal fallbacks for missing resources (images/sounds/fonts).
- Misc: small API additions and helpers (e.g. `V` vector class, `Font.set_size` / `Font.new_size`, `Sound` safe handling).

---

## Features

- Simple, class-based API for 2D graphics and games
- Intuitive coordinate system with customizable origin (via `Origin` enum)
- Easy drawing: rectangles, rounded rectangles, lines, polygons, images, and text
- Keyboard and mouse input handling (see `Key`, and `Window.mouse_*` properties)
- Window resizing modes and fullscreen toggle
- Color blending and alpha transparency
- Sound playback (with safe fallbacks)
- Font management and text rendering
- Rapid prototyping and teaching focus
- Access to underlying PyGame objects for advanced use

---

## Installation

Install PGIUD from PyPI:

```bash
pip install pgiud
```

---

## Quick Start (corrected for v1.1 API)

Create a window by subclassing `Window` and overriding `initialize`, `update`, and `draw`.
Use the `V` helper for 2D positions.

```python
from pgiud import Window, Color, Font, Key, V

class MyWindow(Window):
    def initialize(self):
        self.font = Font(size=32)
        self.bg = Color(30, 30, 40)

    def update(self):
        # Close window on Escape
        if self.keydown(Key.ESCAPE):
            self._running = False

    def draw(self):
        self.clear(self.bg)
        # draw_text(text, pos: V, font: Font, color: Color, origin=Origin.BOTTOMLEFT)
        self.draw_text("Hello, PGIUD!", V(0, 0), self.font, Color(255, 255, 255))

if __name__ == '__main__':
    MyWindow(width=800, height=600, title='PGIUD v1.1 Demo').start()
```

Notes:
- Positions use the IUD coordinate system; change the window's `origin` when creating it to alter anchoring.
- `draw_image(...)` supports scale_x/scale_y, rotation (degrees), and an optional `image_filter` (a `Color` used as a tint).

---

## Changelog (v1.1.0)

- Added: image tinting/filter, scaling and rotation when drawing images.
- Added: `Window.fill_rounded_rect` for rounded corner rectangles.
- Added: `Origin` enum with more anchor options and helper methods to convert between IUD and PyGame coordinates.
- Added: `Resizable` enum and improved resize handling (width/height/aspect locking).
- Improved: alpha handling for surfaces and text, plus non-fatal fallbacks when resources fail to load.
- Improved: `Font` helpers for resizing and safer font initialization.
- Fixed: various small drawing coordinate edge-cases and robustness improvements.

If you rely on an older API, check the `DOCUMENTATION.md` for migration notes and examples.

---

## Usage Tips

- All coordinates and drawing functions use the IUD coordinate system (you can set the `origin` when creating a `Window`).
- Use `keydown(Key.X)` to check for key presses.
- Call `clear(Color(...))` at the start of `draw()` to clear the screen.
- For transparency, set the alpha channel in `Color(r, g, b, a)`; APIs generally accept 0-255 alpha.
- Use `draw_image(image, V(x, y), origin=Origin.CENTER, scale_x=1.0, scale_y=1.0, rotation=0, image_filter=None)` to draw images with transforms and tinting.
- Use `fill_rounded_rect` for anti-aliased rounded box shapes.

---

## Documentation

Looking for the full API and examples? See [DOCUMENTATION.md](DOCUMENTATION.md).

---

## Additional Notes

- PGIUD is designed for simplicity and rapid prototyping, not high-performance or 3D graphics.
- You can access underlying PyGame objects for advanced features if needed.
- All color values are clamped to 0–255.

---

## License

See [LISCENCE.md](LISCENCE.md) (non-commercial).
