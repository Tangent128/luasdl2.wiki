Font:renderUnicode
==================

Render a unicode table and create a SDL\_Surface.

Method
------

### SYNOPSIS

    s, err = function Font:renderUnicode(seq, style, fg, bg)

### ARGUMENTS

-   seq, a sequence table of all unicode characters
-   style, one of: "shaded", "solid", "blended"
-   fg, the foregroung color (see [Color (table)](Sdl-ColorTable) or [Color (hexadecimal)](Sdl-ColorHex))
-   bg, the background color, only if style is "shaded" (see [Color (table)](Sdl-ColorTable) or [Color (hexadecimal)](Sdl-ColorHex))

### RETURNS

-   s, the surface object or nil on failure (see [Surface](Sdl-SurfaceObject))
-   err, the error message

### EXAMPLE

    -- "Gérard" 
    local s = { 'G', 233, 'r', 'a', 'r', 'd' }

    -- f is a font loaded with ttf.openFont
    local s = f:renderUnicode(s)
