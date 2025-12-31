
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

## API Reference

### Classes & Enums

#### Key
Enum with constants for letters, numbers, function keys, arrows, modifiers, symbols, keypad, etc. Use with `Window.keydown()`.

#### Font
Font wrapper for file path and size. Uses a system font if no file is provided.
- `Font(file: str | None = None, size: int = 24)`
- `set_size(size: int)` — Change font size in-place
- `new_size(size: int)` — Return a new `Font` with the same file and new size

#### Color
RGBA color (0–255 per channel, alpha 0=transparent, 255=opaque).
- `Color(r: int, g: int, b: int, a: int = 255)`
- `to_tuple()` — `(r, g, b, a)`
- `rgb_tuple()` — `(r, g, b)`
- `mix(other: Color, factor: float = 0.5)` — Blend with another color

#### Image
Loads and stores an image (PNG, JPG, etc.). All colors are RGBA.
- `Image(path: str)`
- `get_width()` — Image width in pixels
- `get_height()` — Image height in pixels

#### Sound
Loads and stores a sound (MP3, WAV, etc.). Provides playback and volume control.
- `Sound(path: str)`
- `play()` — Play the sound
- `stop()` — Stop playback
- `get_volume()` — Get current volume (0.0–1.0)
- `set_volume(volume: float)` — Set volume (0.0–1.0)
- `get_length()` — Sound length (seconds)

#### Origin
Anchor points for drawing/positioning: `CENTER`, `TOP`, `BOTTOM`, `LEFT`, `RIGHT`, `TOPLEFT`, `TOPRIGHT`, `BOTTOMLEFT`, `BOTTOMRIGHT`.

#### Resizable
Window resizing modes: `NONE`, `WIDTH`, `HEIGHT`, `BOTH`, `ASPECT`.

#### Window
The main class. Subclass to create your app. Handles window creation, event loop, drawing, and input.

Constructor:
```python
Window(
    width: int = 800,
    height: int = 600,
    title: str = "PGIUD Window",
    resizable: Resizable = Resizable.NONE,
    origin: Origin = Origin.BOTTOMLEFT,
)
```

Properties:
- `width`, `height` — Current window size
- `mousex`, `mousey` — Mouse position in IUD coordinates
- `mousedownprimary`, `mousedownmiddle`, `mousedownsecondary` — Mouse button states
- `deltatime` — Seconds since last frame (for smooth animation)

Subclass Hooks:
- `initialize(self)` — Called once at startup
- `update(self)` — Called every frame before drawing
- `draw(self)` — Called every frame after update
- `on_quit(self)` — Called when the window is closed
- `on_resize(self, width, height)` — Called when the window is resized

Other Methods:
- `clear(color: Color)` — Fill the window with a color
- `fill_rect(ax, ay, bx, by, color, outline_thickness=0, outline_color=None)` — Filled rectangle
- `draw_line(ax, ay, bx, by, color, width=1)` — Line
- `fill_polygon(points, color)` — Filled polygon
- `draw_image(image: Image, x, y, origin=Origin.BOTTOMLEFT)` — Image
- `draw_text(text, x, y, font: Font, color: Color, origin=Origin.BOTTOMLEFT)` — Text
- `keydown(key: Key)` — Returns True if the key is pressed
- `toggle_fullscreen()` — Toggle fullscreen mode

Coordinate System:
- Origin is set by the `origin` parameter (default: bottom-left). All drawing and mouse coordinates are relative to this origin.

---

## Example: Drawing & Input

```python
from pgiud import Window, Resizable, Origin, Color, Font

class TestWindow(Window):
    def __init__(self):
        super().__init__(
            width=640,
            height=480,
            title="PGIUD Test",
            resizable=Resizable.BOTH,
            origin=Origin.CENTER,
        )

    def initialize(self):
        pass

    def update(self):
        pass

    def draw(self):
        self.clear(Color(255, 255, 255))
        self.fill_rect(
            self.mousex + -10,
            self.mousey + -10,
            self.mousex + 10,
            self.mousey + 10,
            Color(255, 0, 0),
        )
        self.fill_rect(
            -10, -10, 10, 10,
            Color(0, 0, 255, 100),
            1,
            Color(0, 0, 0),
        )
        self.draw_text("Testing...", 0, 0, Font(size=24), Color(0, 0, 0), Origin.LEFT)

if __name__ == "__main__":
    win = TestWindow()
    win.start()
```

---

## Additional Notes

- PGIUD is designed for simplicity and rapid prototyping, not high-performance or 3D graphics.
- You can access underlying PyGame objects for advanced features if needed.
- All color values are clamped to 0–255.

