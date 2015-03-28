Tutorial 04 - Drawing an image
==============================

-   Tutorial 04 - Drawing an image
    -   Loading SDL\_image
    -   Initializing SDL\_image
    -   Load the image
    -   Create a renderer
    -   Convert to texture
    -   Draw to renderer
    -   Expected output
    -   Full example

Drawing an image is best done by using the [SDL\_image](https://www.libsdl.org/projects/SDL_image/) module. It can loads several famous formats.

Loading SDL\_image
------------------

To load SDL\_image, please be sure that you compiled SDL\_image with Lua-SDL2. They are built as separate libraries and needs to be loaded by hand with [require](http://www.lua.org/manual/5.2/manual.html#pdf-require)

    local image = require "SDL.image" 

Initializing SDL\_image
-----------------------

To initialize SDL\_image, calls [image.init](Image-init) and pass one or more image.flags for the desired formats. The functions returns a table with loaded formats and an optional error message.

    local formats, ret, err = image.init { image.flags.PNG }

    if not formats[image.flags.PNG] then
    error(err)
    end

Load the image
--------------

To load an image, you can use [image.load](Image-load) and specify the image by path. This functions returns a [Surface](Sdl-SurfaceObject).

    local img, ret = image.load("Lua-SDL2.png")
    if not img then
    error(err)
    end

Create a renderer
-----------------

To create a 2D accelerated context, one should create a [Renderer](Sdl-RendererObject).

    local rdr, err = SDL.createRenderer(win, 0, 0)
    if not rdr then
    error(err)
    end

Convert to texture
------------------

Before rendering, you need to convert the surface to a [Texture](Sdl-TextureObject)

    img = rdr:createTextureFromSurface(img)

Draw to renderer
----------------

Now that you converted the surface to a texture you can copy it.

    for i = 1, 50 do
        rdr:setDrawColor(0xFFFFFF)
        rdr:clear()
        rdr:copy(img)
        rdr:present()

        SDL.delay(100)
    end

Expected output
---------------

![](img/screenshot-04.png)

Full example
------------

Download [04-drawing.tgz](file/04-drawing.tgz)
