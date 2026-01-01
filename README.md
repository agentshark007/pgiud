
# PGIUD Python Graphics Engine

PGIUD (PyGame Initialize Update Draw) is a Pythonic, class-based 2D graphics/game engine built on top of PyGame. It provides a simple, structured API for rapid prototyping, teaching, and hobby projects.

---

## Features

- Simple, class-based API for 2D graphics and games
- Intuitive coordinate system with customizable origin
- Easy drawing: rectangles, lines, polygons, images, and text
- Keyboard and mouse input handling
- Window resizing and fullscreen support
- Color blending and alpha transparency
- Sound playback (MP3, WAV, etc.)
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

## Quick Start

Create a window by subclassing `Window` and overriding `initialize`, `update`, and `draw`:

```python
from pgiud import Window, Color, Font, Key

class MyWindow(Window):
    def initialize(self):
        self.font = Font(size=32)
        self.bg = Color(30, 30, 40)

    def update(self):
        if self.keydown(Key.ESCAPE):
            self._running = False

    def draw(self):
        self.clear(self.bg)
        self.draw_text("Hello, PGIUD!", 0, 0, self.font, Color(255, 255, 255))

MyWindow().start()
```

---

## Usage Tips

- All coordinates and drawing functions use the IUD coordinate system, customizable via the `origin` parameter.
- Use `keydown(Key.X)` to check for key presses.
- Call `clear(Color(...))` at the start of `draw()` to clear the screen.
- For transparency, set the alpha channel in `Color(r, g, b, a)`.
- Subclass `Window` and override `initialize`, `update`, and `draw` for your app logic.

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

