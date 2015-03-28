Renderer:copy
=============

Copy a texture to the renderer.

Method
------

### SYNOPSIS

    ret, err = function Renderer:copy(texture, srcrect, dstrect)

### ARGUMENTS

-   texture, the texture to copy (see [Texture](Sdl-TextureObject))
-   srcrect, (optional) the source rectangle (see [Rect](Sdl-Rect))
-   dstrect, (optional) the destination rectangle (see [Rect](Sdl-Rect))

### RETURNS

-   ret, true on success or false
-   err, the error message

