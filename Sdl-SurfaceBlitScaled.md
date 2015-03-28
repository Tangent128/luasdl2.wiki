Surface:blitScaled
==================

Blit a surface.

Method
------

### SYNOPSIS

    ret, rect, err = function Surface:blitScaled(surface, srcrect, dstrect)

### ARGUMENTS

-   surface, the other surface to blit (see [Surface](Sdl-SurfaceObject))
-   srcrect, (optional) the source rectangle (see [Rect](Sdl-Rect))
-   dstrect, (optional) the destination rectangle (see [Rect](Sdl-Rect))

### RETURNS

-   ret, true on success or nil
-   rect, the modified dstrect if needed or nil if failed
-   err, the error message

