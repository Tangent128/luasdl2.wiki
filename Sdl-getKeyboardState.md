SDL.getKeyboardState
====================

Get the keyboard state. This function returns a userdata with a specific \_\_index metamethod which each time it is indexed with a valid [SDL.key](Sdl-Key) it returns true if the key is currently pressed.

Function
--------

### SYNOPSIS

    state = function SDL.getKeyboardState()

### RETURNS

-   state, the special userdata

### EXAMPLES

    local state = SDL.getKeyboardState()

    while true do
        SDL.pumpEvents()
    if state[SDL.key.Return] then
    print("Return is pressed")
    end
    end
