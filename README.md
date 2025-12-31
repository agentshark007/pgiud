# PGIUD Python Graphics Engine

PGIUD stands for PyGame Initialize Update Render. It's a simplified alternative to PyGame, designed for easier use.

## Installation

To install PGIUD, run the following command in your terminal:

```bash
pip install pgiud
```

## Usage

The usage of PGIUD is very similar to PyGame. The primary difference is that all functions are accessible through a `Window` class, providing a more structured approach.

## Documentation

### Classes

#### `Key`
The `Key` class inherits from `enum.Enum` and contains enums representing every key on a standard keyboard (e.g., A, P, Num_5, F1, UP, RSHIFT, RETURN). This class contains no methods.

#### `Font`
The `Font` class is a wrapper that holds information about the selected font, including its size and file path.  System fonts are not supported.  If no font file is provided during construction, the default PyGame font with a size of 24 is used. The unit of font size is likely in points (pts).

*   `__init__(file: str = None, size: int = 24)`: Constructor. Takes a font file path and font size as arguments.
*   `set_size(size: int)`:  Changes the font size.
*   `new_size(size: int)`: Returns a *new* font object with the specified size, using the same font file.

#### `Color`
The `Color` class is a wrapper that stores color information in RGBA (Red Green Blue Alpha) format (ranging from 0-255).  Alpha/transparency is represented by 0 (fully transparent) and 255 (fully opaque).

*   `__init__(r: int, g: int, b: int, a: int = 255)`: Constructor. Takes the red, green, blue, and alpha values as arguments.
*   `to_tuple()`: Returns a tuple representing the color (red, green, blue, alpha).
*   `rgb_tuple()`: Returns a tuple representing the color (red, green, blue), ignoring the alpha value.
*   `mix(other: Color, factor: float = 0.5)`:  Mixes the color with another color.  `factor` controls the blending ratio (default 0.5 for equal mixing).

#### `Image`
The `Image` class is a wrapper that holds an image object and its associated information. Image colors are stored in RGBA format.

*   `__init__(path: str)`: Constructor. Takes a file path as input. Supported image formats: `.png`, `.jpg`.
*   `get_width()`: Returns the width of the image in pixels.
*   `get_height()`: Returns the height of the image in pixels.

#### `Sound`
The `Sound` class is a wrapper that holds a sound object and its associated information.

*   `__init__(path: str)`: Constructor. Takes a file path as input. Supported sound formats: `.mp3`.
*   `play()`: Plays the sound.
*   `stop()`: Stops the sound.
*   `get_volume()`: Returns the current sound volume.
*   `set_volume(volume: float)`: Sets the current sound volume.
*   `get_length()`: Returns the length of the sound (length format not specified).

#### `Origin`
The `Origin` class inherits from `enum.Enum` and stores the values for different anchor points on a surface.

*   `CENTER`
*   `TOP`
*   `BOTTOM`
*   `LEFT`
*   `RIGHT`
*   `TOPLEFT`
*   `TOPRIGHT`
*   `BOTTOMLEFT`
*   `BOTTOMRIGHT`

#### `Resizable`
The `Resizable` class inherits from `enum.Enum` and stores the values for different resizable modes for the window.

*   `NONE`:  Unable to resize.
*   `WIDTH`:  May only resize on the x axis.
*   `HEIGHT`: May only resize on the y axis.
*   `BOTH`: May be resized to any aspect ratio and any amount.
*   `ASPECT`: May be made bigger/smaller, but must stay the same aspect ratio.

#### `Window`
The `Window` class is the core of the PGIUD engine, containing most of the code.
