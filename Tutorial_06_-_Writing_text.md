Tutorial 06 - Writing text
==========================

-   Tutorial 06 - Writing text
    -   Load the SDL\_ttf library
    -   Initialize the library
    -   Load a font
    -   Render the text
    -   Convert and draw
    -   Expected output
    -   Full example

Writing text to the screen is easy with [SDL\_ttf](SDL_ttf). Please see [Tutorial 04 - Drawing an image](Tutorial_04_-_Drawing_an_image) to initialize the window and renderer.

Load the SDL\_ttf library
-------------------------

As always, load the library separately.

    local ttf = require "SDL.ttf" 

Initialize the library
----------------------

We may now want to load the library.

    local ret, err = ttf.init()

    if not ret then
    error(err)
    end

Load a font
-----------

Now that we loaded the SDL\_ttf library, we must open a font before writing text. You need to specify the path to the .ttf file.

    local font, err = ttf.openFont("DejaVuSans.ttf", 10)

    if not font then
    error(err)
    end

Render the text
---------------

The function [Font:renderUtf8](Ttf-FontRenderUtf8) and friends creates surfaces which must be converted later.

    local s, err = font:renderUtf8("Lua-SDL2", "solid", 0xFFFFFF)

    if not s then
    error(err)
    end

Convert and draw
----------------

Convert the surface to texture.

    local text = rdr:createTextureFromSurface(s)

    while true do
        rdr:clear()
        rdr:copy(text)
        rdr:present()
    end

Expected output
---------------

![](img/screenshot-06.png)

Full example
------------

Download [06-text.tgz](file/06-text.tgz)
