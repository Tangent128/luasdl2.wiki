Tutorial 06 - Writing text
==========================

Writing text to the screen is easy with [SDL_ttf](SDL_ttf).

See [Tutorial 04 - Drawing an image](Tutorial-04---Drawing-an-image) to initialize the window and renderer.

Download full example: [06-text.tgz](file/06-text.tgz)

Load the SDL_ttf library
-------------------------

As always, load the library separately.
```lua
local ttf = require("SDL.ttf")
```

Initialize the library
----------------------

We now want to load the library.
```lua
assert(ttf.init())
```

Load a font
-----------

Now that we loaded the SDL_ttf library, we must open a font before writing text. A path to a `.ttf` file must be specified.
```lua
local font = assert(ttf.open("DejaVuSans.ttf", 10))
```

Render the text
---------------

The functions [Font:renderUtf8](Ttf-FontRenderUtf8) and friends creates surfaces which must be converted later.
```lua
local s = assert(font:renderUtf8("Lua-SDL2", "solid", 0xFFFFFF))
```

Convert and draw
----------------

Convert the surface to texture & display.
```lua
local text = rdr:createTextureFromSurface(s)

-- This would normally be called in your main loop
rdr:clear()
rdr:copy(text)
rdr:present()
```

Expected output
---------------

![](img/screenshot-06.png)
