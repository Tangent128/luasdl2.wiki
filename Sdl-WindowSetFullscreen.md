Window:setFullscreen
====================

Use this function to set a window's fullscreen state.

Method
------

### SYNOPSIS

    ret, err = function Window:setFullscreen(flags)

### ARGUMENTS

-   flags, Fullscreen or Desktop (see [SDL.window](Sdl-WindowFlags))

### RETURNS

-   ret, true on success or nil
-   err, the error message

### EXAMPLES

    --
    -- win was previously created
    --
    win:setFullscreen(SDL.window.Fullscreen)
