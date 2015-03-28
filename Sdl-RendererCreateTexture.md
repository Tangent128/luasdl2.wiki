Renderer:createTexture
======================

Create a texture.

Method
------

### SYNOPSIS

    tex, err = function Renderer:createTexture(format, access, width, height)

### ARGUMENTS

-   format, the pixel format (see [SDL.pixelFormat](Sdl-PixelFormat))
-   access, the texture access (see [SDL.textureAccess](Sdl-TextureAccess))
-   width, the width
-   height, the height

### RETURNS

-   tex, the texture or nil on failure (see [Texture](Sdl-TextureObject))
-   err, the error message

