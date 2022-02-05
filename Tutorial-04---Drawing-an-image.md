Tutorial 04 - Drawing an image
==============================

Drawing an image is best done using the [SDL_image](https://www.libsdl.org/projects/SDL_image/) module.
It can load several  common formats.

Download full example: [04-drawing.tgz](file/04-drawing.tgz)

Loading SDL_image
------------------

To load SDL_image, please be sure that you compiled SDL_image with Lua-SDL2. They are built as separate libraries and needs to be loaded with [require](http://www.lua.org/manual/5.2/manual.html#pdf-require).
```lua
local image = require("SDL.image")
```

Initializing SDL_image
-----------------------

To initialize SDL_image, call [image.init](Image-init), passing a list of image.flags for the desired formats. A table with loaded formats and an optional error message is returned.
```lua
local formats, ret, err = image.init{ image.flags.PNG }
if not formats[image.flags.PNG] then
    error(err)
end
```

Load the image
--------------

To load an image, use [image.load](Image-load) specifying the image's path. A [Surface](Sdl-SurfaceObject) is returned.
```lua
local img = assert(image.load("Lua-SDL2.png"))
```

Create a renderer
-----------------

For a 2D accelerated context, create a [Renderer](Sdl-RendererObject).
```lua
local rdr = assert(SDL.createRenderer(win, 0, 0))
```

Convert to texture
------------------

Before rendering, you need to convert the surface to a [Texture](Sdl-TextureObject).
```lua
img = rdr:createTextureFromSurface(img)
```

Draw to renderer
----------------

Now that you converted the surface to a texture you can copy it to the renderer.
Note this would usually be done in a while loop.
```lua
-- set background to white
rdr:setDrawColor(0xFFFFFF)
rdr:clear()

-- copy image to the renderer
rdr:copy(img)

-- show the updated renderer
rdr:present()
```

Expected output
---------------

![](img/screenshot-04.png)
