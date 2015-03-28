Font:renderUtf8
===============

Render a text and create a SDL\_Surface.

Method
------

### SYNOPSIS

    s, err = function Font:renderUtf8(text, style, fg, bg)

### ARGUMENTS

-   text, the UTF-8 string
-   style, one of: "shaded", "solid", "blended"
-   fg, the foregroung color (see [Color (table)](Sdl-ColorTable) or [Color (hexadecimal)](Sdl-ColorHex))
-   bg, the background color, only if style is "shaded" (see [Color (table)](Sdl-ColorTable) or [Color (hexadecimal)](Sdl-ColorHex))

### RETURNS

-   s, the surface object or nil on failure (see [Surface](Sdl-SurfaceObject))
-   err, the error message

