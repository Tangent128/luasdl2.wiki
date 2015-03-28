SDL.getModState
===============

Get the keyboard modifiers. Returns a table with all modifiers enabled.

Function
--------

### SYNOPSIS

    mod = function SDL.getModState()

### RETURNS

-   mod, the modifiers (see [SDL.keymod](Sdl-Keymod))

### EXAMPLE

    local mod = SDL.getModstate()

    -- Test for ctrl alt modifiers
    if mod[SDL.keymod.LeftControl] and mod[SDL.keymod.LeftAlt] then
    print("Almost ctrl-alt-del")
    end
