SDL.createRGBSurface
====================

Create a surface

Function
--------

### SYNOPSIS

    surface, err = function SDL.createRGBSurface(width, height, depth, rmask, gmask, bmask, amask)

### ARGUMENTS

-   width, the width
-   height, the height
-   depth, (optional) the depth
-   rmask, (optional) the red mask
-   gmask, (optional) the green mask
-   bmask, (optional) the blue mask
-   amask, (optional) the alpha mask

### RETURNS

-   surface, the surface or nil on failure (see [Surface](Sdl-SurfaceObject))
-   err, the error message

### EXAMPLE

    local s, err = SDL.createRGBSurface(100, 100, 32)
