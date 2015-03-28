SDL.createWindow
================

Use this function to create a window with the specified position, dimensions, and flags.

Function
--------

### SYNOPSIS

    win, err = function SDL.createWindow(args)

### ARGUMENTS

-   args, a table with arguments see below

### RETURNS

-   win, a [Window](Sdl-WindowObject) object or nil
-   err, the error message

### REMARKS

The table args may have the following fields:

-   title, optional, the title as a string
-   width, optional, the width
-   height, optional, the height
-   x, optional, the x coordinate. Default: undefined
-   y, optional, the y coordinate. Default: undefined
-   flags, optional, a table as enumeration (see [SDL.window](Sdl-WindowFlags))

### EXAMPLES

    local win, err = SDL.createWindow {
    title  = "My super game v0.1",
    width  = 600,
    height = 320,
    flags  = { SDL.window.Fullscreen }
    }

    if not win then
    error(err)
    end
