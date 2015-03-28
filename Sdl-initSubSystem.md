SDL.initSubSystem
=================

Works like [SDL.init](Sdl-init) but bypasses some internal checks.

Function
--------

### SYNOPSIS

    ret, err = function SDL.initSubSystem(flags)

### ARGUMENTS

-   flags, the flags (see [SDL.flags](Sdl-InitFlags))

### RETURNS

-   ret, true or nil on failure
-   err, the error message

### SEE ALSO

[SDL.init](Sdl-init)
