SDL.getPowerInfo
================

Get the current power state.

Function
--------

### SYNOPSIS

    state, seconds, percentage = function SDL.getPowerInfo()

### RETURNS

-   state, the current state (see [SDL.powerState](Sdl-PowerState))
-   seconds, the seconds left (if battery)
-   percentage, the percentage left (if battery)

### EXAMPLES

    local state, secs, pct = SDL.getPowerInfo()

    if state == SDL.powerState.OnBattery then
    print("Running on battery")
    print(string.format("%d seconds left", secs))
    end
