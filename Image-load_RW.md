image.load\_RW
==============

Load an image a surface from a RWops.

Function
--------

### SYNOPSIS

    s, err = function image.load(rwops, name)

### ARGUMENTS

-   rwops, the RWops (see RWops)
-   name, (optional) the type of file (PNG, JPG, etc.)

### RETURNS

-   s, the surface or nil on failure (see [Surface](Sdl-SurfaceObject))
-   err, the error message

