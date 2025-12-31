# PGIUD Documentation

This document contains the detailed API reference, usage tips, and examples for PGIUD.

---

## Usage Tips

- All coordinates and drawing functions use the IUD coordinate system, customizable via the `origin` parameter.
- Use `keydown(Key.X)` to check for key presses.
- Call `clear(Color(...))` at the start of `draw()` to clear the screen.
- For transparency, set the alpha channel in `Color(r, g, b, a)`.
- Subclass `Window` and override `initialize`, `update`, and `draw` for your app logic.

---

## Coordinate System

- The origin is set by the `origin` parameter (default: `Origin.BOTTOMLEFT`).
- All drawing and mouse coordinates are relative to this origin.
- Common anchors: `CENTER`, `TOP`, `BOTTOM`, `LEFT`, `RIGHT`, `TOPLEFT`, `TOPRIGHT`, `BOTTOMLEFT`, `BOTTOMRIGHT`.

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