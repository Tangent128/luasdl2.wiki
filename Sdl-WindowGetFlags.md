Window:getFlags
===============

Use this function to get the window flags.

Method
------

### SYNOPSIS

    flags = function Window:getFlags()

### RETURNS

-   flags, the flags as an enumeration table (see [SDL.window](Sdl-WindowFlags))

### EXAMPLE

    --
    -- win is a previously created window
    --
    local flags = win:getFlags()

    if flags[SDL.window.Fullscreen] then
    print("Running in fullscreen")
    end
