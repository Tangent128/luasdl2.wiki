SDL.wasInit
===========

Check which subsystems have been initialized.

Function
--------

### SYNOPSIS

    modules, err = function SDL.wasInit(flags)

### ARGUMENTS

-   flags, (optional) may be 0 to check all subsystems or [SDL.flags](Sdl-InitFlags)

### RETURNS

-   modules, an enumeration table of all subsytems loaded (see [SDL.flags](Sdl-InitFlags))
-   err, the error message

### EXAMPLE

    local modules = SDL.wasInit()

    if not modules[SDL.flags.Audio] then
    error("Need audio module")
    end
