# PGIUD Documentation

Full API reference for PGIUD v1.4.

---

## Table of Contents

- [V](#v)
- [Key](#key)
- [Font](#font)
- [Color](#color)
- [Image](#image)
- [Sound](#sound)
- [Origin](#origin)
- [Resizable](#resizable)
- [Window](#window)

---

## V

2D vector class for positions and directions.

### Constructor

`V(x: float, y: float)`

### Operators

- `V + V` — Vector addition.
- `V - V` — Vector subtraction.
- `V * scalar` / `scalar * V` — Scalar multiplication.
- `V / scalar` — Scalar division. Raises `ZeroDivisionError` if scalar is 0.
- `V == V` — Approximate equality using `math.isclose`.

### Methods

- `length() -> float` — Returns the length (magnitude) of the vector.
- `normalized() -> V` — Returns a unit vector in the same direction. Returns `V(0, 0)` if length is zero.
- `dot_to(other: V) -> float` — Returns the dot product with another vector.
- `distance_to(other: V) -> float` — Returns the Euclidean distance to another vector.
- `to_tuple() -> Tuple[float, float]` — Returns `(x, y)` as a tuple.

### Static Methods

- `V.dot(a: V, b: V) -> float` — Returns the dot product of two vectors.
- `V.distance(a: V, b: V) -> float` — Returns the Euclidean distance between two vectors.

---

## Key

Enum of keyboard constants for use with `Window.keydown()`.

Includes: `A`–`Z`, `NUM_0`–`NUM_9`, `F1`–`F12`, `LEFT`, `RIGHT`, `UP`, `DOWN`, `LSHIFT`, `RSHIFT`, `LCTRL`, `RCTRL`, `LALT`, `RALT`, `LSUPER`, `RSUPER`, `SPACE`, `RETURN`, `ENTER`, `ESCAPE`, `TAB`, `BACKSPACE`, `CAPSLOCK`, `INSERT`, `DELETE`, `HOME`, `END`, `PAGEUP`, `PAGEDOWN`, `MINUS`, `EQUALS`, `LEFTBRACKET`, `RIGHTBRACKET`, `BACKSLASH`, `SEMICOLON`, `APOSTROPHE`, `GRAVE`, `COMMA`, `PERIOD`, `SLASH`, `KP0`–`KP9`, `KP_PERIOD`, `KP_DIVIDE`, `KP_MULTIPLY`, `KP_MINUS`, `KP_PLUS`, `KP_ENTER`, `KP_EQUALS`.

---

## Font

Font wrapper. Uses a system default font if no file is provided.

### Constructor

`Font(file: str = None, size: int = 24)`

- `file` — Path to a font file (`.ttf`, `.otf`, etc.), or `None` for the system default.
- `size` — Font size in points.

### Methods

- `set_size(size: int)` — Changes the font size in-place, reloading the font.
- `new_size(size: int) -> Font` — Returns a new `Font` with the same file and the given size.

---

## Color

RGBA color. All channels are clamped to 0–255.

### Constructor

`Color(r: int, g: int, b: int, a: int = 255)`

- `r`, `g`, `b` — Red, green, blue channels (0–255).
- `a` — Alpha channel (0 = fully transparent, 255 = fully opaque). Defaults to 255.

### Methods

- `to_tuple() -> (int, int, int, int)` — Returns `(r, g, b, a)`.
- `rgb_tuple() -> (int, int, int)` — Returns `(r, g, b)`.
- `mix(other: Color, factor: float = 0.5) -> Color` — Linearly interpolates between this color and `other`. `factor` is clamped to 0.0–1.0. At 0.0 the result is `self`, at 1.0 the result is `other`.

### Operators

- `Color == Color` — True if all four channels are equal.

---

## Image

Loads and stores an image surface (PNG, JPG, etc.).

### Constructor

`Image(path: str)`

- `path` — File path to the image. If loading fails, a 1×1 transparent surface is created.

### Methods

- `get_width() -> int` — Returns the image width in pixels.
- `get_height() -> int` — Returns the image height in pixels.

---

## Sound

Loads and stores a sound (WAV, MP3, OGG, etc.). Initializes the mixer automatically if needed.

### Constructor

`Sound(path: str)`

- `path` — File path to the sound. If loading fails, `sound` is set to `None` and all methods become no-ops.

### Methods

- `play()` — Plays the sound.
- `stop()` — Stops playback.
- `get_volume() -> float | None` — Returns the current volume (0.0–1.0), or `None` on failure.
- `set_volume(volume: float)` — Sets the volume (0.0–1.0).
- `get_length() -> float | None` — Returns the sound length in seconds, or `None` on failure.

---

## Origin

Enum specifying anchor/origin points for drawing and screen positions.

| Value | Description |
|---|---|
| `CENTER` | Center |
| `TOP` | Top center |
| `BOTTOM` | Bottom center |
| `LEFT` | Center left |
| `RIGHT` | Center right |
| `TOP_LEFT` | Top-left corner |
| `TOP_RIGHT` | Top-right corner |
| `BOTTOM_LEFT` | Bottom-left corner |
| `BOTTOM_RIGHT` | Bottom-right corner |

---

## Resizable

Enum specifying window resize behavior.

| Value | Description |
|---|---|
| `NONE` | Window is not resizable. |
| `WIDTH` | Only the width can change; height is locked. |
| `HEIGHT` | Only the height can change; width is locked. |
| `BOTH` | Both dimensions can change freely. |
| `ASPECT` | Both dimensions can change but the original aspect ratio is maintained. |

---

## Window

The main application class. Subclass it and override the hook methods to build your app.

### Constructor

```
Window(
    width: int = 800,
    height: int = 600,
    title: str = "PGIUD Window",
    resizable: Resizable = Resizable.NONE,
    origin: Origin = Origin.BOTTOM_LEFT,
)
```

- `width`, `height` — Initial window dimensions in pixels.
- `title` — Window title bar text.
- `resizable` — Resize mode (see [Resizable](#resizable)).
- `origin` — Coordinate system origin (see [Origin](#origin)). All drawing and mouse coordinates are relative to this origin.

### Properties

- `width -> int` — Current window width. Readable and writable.
- `height -> int` — Current window height. Readable and writable.
- `mouse_pos -> V` — Current mouse position in IUD coordinates.
- `mouse_scroll -> V` — Per-frame scroll delta as `V(x, y)`.
- `mouse_scroll_x -> int | float` — Horizontal scroll delta for the current frame.
- `mouse_scroll_y -> int | float` — Vertical scroll delta for the current frame.
- `mouse_down_primary -> bool` — `True` while the left mouse button is held.
- `mouse_down_middle -> bool` — `True` while the middle mouse button is held.
- `mouse_down_secondary -> bool` — `True` while the right mouse button is held.
- `deltatime -> float` — Seconds elapsed since the last frame. Use for frame-rate-independent movement.

### Screen Position Properties

Return the IUD coordinate of the named screen edge/corner as a `V`:

- `screen_center`
- `screen_top`
- `screen_bottom`
- `screen_left`
- `screen_right`
- `screen_top_left`
- `screen_top_right`
- `screen_bottom_left`
- `screen_bottom_right`

### Methods

#### Lifecycle

- `start()` — Enters the main loop. Calls `initialize()` once, then repeatedly calls `update()` and `draw()` at ~60 FPS until the window is closed.

#### Hook Methods (Override These)

- `initialize()` — Called once when `start()` is first invoked. Use for loading resources and initial setup.
- `update()` — Called every frame before `draw()`. Use for game logic and state updates.
- `draw()` — Called every frame after `update()`. Use for all rendering.
- `on_quit()` — Called when the window close event is received.
- `on_resize(width: int, height: int)` — Called when the window is resized.
- `on_scroll(dx: int, dy: int)` — Called when scroll input occurs during a frame. `dx` is horizontal scroll and `dy` is vertical scroll.
- `reset_scroll()` — Clears the accumulated scroll deltas for the current frame.

#### Input

- `keydown(key: Key) -> bool` — Returns `True` if the given key is currently pressed.

Scroll input is accumulated per frame and reset automatically at the start of the next frame. Use `reset_scroll()` if you want to clear it earlier.

#### Screen

- `screen_position(origin: Origin) -> V` — Returns the IUD coordinate of the given screen anchor point.
- `toggle_fullscreen()` — Toggles fullscreen mode.

#### Drawing

- `clear(color: Color)` — Fills the entire screen with the given color.

- `fill_rect(a: V, b: V, color: Color, outline_thickness: int = 0, outline_color: Color = None)` — Draws a filled axis-aligned rectangle from corner `a` to corner `b`. If `outline_thickness > 0` and `outline_color` is provided, an outline is drawn on top.

- `fill_rounded_rect(a: V, b: V, color: Color, outline_thickness: int = 0, outline_color: Color = None, top_left_roundness: float = 0.0, top_right_roundness: float = 0.0, bottom_left_roundness: float = 0.0, bottom_right_roundness: float = 0.0, steps: int = 10)` — Draws a filled rectangle with independently rounded corners. Corner radii are clamped to the range `0..min(width, height)/2` and converted to integers. `steps` controls arc smoothness and is clamped to at least `1`.

- `draw_line(a: V, b: V, color: Color, width: int = 1)` — Draws a line from point `a` to point `b` with the given pixel width.

- `fill_polygon(points: Iterable[Tuple[float, float]], color: Color, outline_thickness: int = 0, outline_color: Color = None)` — Draws a filled polygon. `points` is an iterable of `(x, y)` tuples in IUD coordinates. Optional outline drawn if `outline_thickness > 0` and `outline_color` is provided.

- `fill_circle(center: V, radius: float, color: Color, outline_thickness: int = 0, outline_color: Color = None)` — Draws a filled circle at `center` with the given `radius`. Optional outline drawn if `outline_thickness > 0` and `outline_color` is provided.

- `draw_image(image: Image, pos: V, origin: Origin = Origin.BOTTOM_LEFT, image_filter: Color = None, scale_x: float = 1.0, scale_y: float = 1.0, rotation: int = 0, antialiasing: bool = True)` — Draws an image at `pos`. `origin` sets the anchor point on the image. `image_filter` tints the image via RGBA multiply blend (`None` = no tint). `scale_x` and `scale_y` scale the image independently; if `scale_y` is passed as `None`, it falls back to `scale_x`. `rotation` rotates in degrees. `antialiasing` uses smooth scaling when available.

- `draw_text(text: str, pos: V, font: Font, color: Color, origin: Origin = Origin.BOTTOM_LEFT)` — Draws a string at `pos`. Supports `\n` for manual line breaks. `origin` anchors the text block.

- `draw_text_word_wrap(text: str, pos: V, font: Font, color: Color, origin: Origin = Origin.BOTTOM_LEFT, wrap_distance: int = None, line_height: int = None, anchor_first_line: bool = False, max_lines: int = None, max_line_ending: str = None)` — Draws word-wrapped text at `pos`.
  - `wrap_distance` — Maximum line width in pixels. Words are broken to fit. `\n` in the text forces line breaks regardless.
  - `line_height` — Overrides the default font line height (in pixels) for spacing between lines.
  - `anchor_first_line` — If `True`, `pos` anchors the first line and subsequent lines extend downward. If `False`, `pos` and `origin` anchor the entire text block.
  - `max_lines` — Caps the number of output lines after wrapping.
  - `max_line_ending` — String appended to the last visible line when truncated by `max_lines` (e.g. `"..."`). If `wrap_distance` is set, the final visible line is trimmed character-by-character until the ending fits.
