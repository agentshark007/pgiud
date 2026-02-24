# PGIUD Documentation

This document contains the detailed API reference, usage tips, and examples for PGIUD.

---

## Table of Contents

- [Usage Tips](#usage-tips)
- [Coordinate System](#coordinate-system)
- [Quick Examples](#quick-examples)
- [API Reference](#api-reference)
- [Example: Drawing & Input](#example-drawing--input)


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

## Quick Examples

Here are a few short, copy-pasteable snippets to get common tasks done quickly.

- Draw and tint an image, centered at (0,0), scaled 1.5x with antialiasing:

```python
img = Image("sprite.png")
win.draw_image(
    img,
    0,
    0,
    origin=Origin.CENTER,
    image_filter=Color(255, 0, 0, 128),
    scale_x=1.5,
    scale_y=None,
    antialiasing=True,
)
```

- Draw an image at bottom-left with no tint and non-uniform scaling:

```python
win.draw_image(img, -100, -50, origin=Origin.BOTTOMLEFT, image_filter=None, scale_x=2.0, scale_y=0.5)
```

- Render semi-transparent text at the top of the screen:

```python
font = Font(size=28)
win.draw_text("Score: 123", 0, win.screen_top_y, font, Color(255,255,255,200), origin=Origin.TOP)
```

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
- `fill_circle(center, radius, color, outline_thickness=0, outline_color=None)` — Filled circle
- `fill_polygon(points, color)` — Filled polygon
- `draw_image(image: Image, x: int, y: int, origin: Origin = Origin.BOTTOMLEFT, filter: Color = None, scalex: float = 1.0, scaley: float = None, antialiasing: bool = True)` — Draw an image with optional tint and scaling
- `draw_text(text, x, y, font: Font, color: Color, origin: Origin = Origin.BOTTOMLEFT)` — Text
- `keydown(key: Key)` — Returns True if the key is pressed
- `toggle_fullscreen()` — Toggle fullscreen mode

Troubleshooting tips:

- Images appear washed out or colors wrong: ensure your source image has an alpha channel if you expect transparency, and prefer PNG with premultiplied alpha when possible.
- Scaling looks pixelated: enable `antialiasing=True` and ensure your pygame includes `smoothscale` support.
- Tinting has no effect: pass a `Color` with non-zero alpha (e.g., `Color(r,g,b,alpha)`); alpha controls blending strength.

---

### draw_image

Draw an `Image` at the given IUD coordinates with optional anchor, color tint, scaling, and antialiasing.

Signature:

```python
draw_image(
    image: Image,
    x: int,
    y: int,
    origin: Origin = Origin.BOTTOMLEFT,
    filter: Color = None,
    scalex: float = 1.0,
    scaley: float = None,
    antialiasing: bool = True,
)
```

Parameters:

- `image`: The `Image` instance to draw.
- `x, y`: IUD coordinates for the image anchor point.
- `origin`: Anchor point on the image (e.g. `CENTER`, `TOPLEFT`). Defaults to `BOTTOMLEFT`.
- `filter`: Optional `Color` used to multiply/tint the image. If `None`, no tint is applied.
- `scalex, scaley`: Optional scaling factors. If `scaley` is `None`, it defaults to `scalex`.
- `antialiasing`: When `True`, uses `pygame.transform.smoothscale` when available for higher-quality scaling.

Behavior notes:

- The image is first converted to a Pygame surface (already handled by `Image`).
- If scaling is requested, the library attempts to scale using `smoothscale` when `antialiasing` is enabled; otherwise it falls back to `scale`.
- If a `filter` is provided, the image is tinted using an RGBA multiply blend.
- The `origin` parameter controls how the (x, y) coordinates map to the image (e.g. center, corners).

Example:

```python
img = Image("sprite.png")
# Draw centered at (0,0), tinted semi-transparent red, scaled by 1.5x
win.draw_image(
    img,
    0,
    0,
    origin=Origin.CENTER,
    image_filter=Color(255, 0, 0, 128),
    scale_x=1.5,
    scale_y=None,
    antialiasing=True,
)
```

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