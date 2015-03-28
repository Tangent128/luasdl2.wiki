SDL.addTimer
============

Add timer which will be at a specific interval.

You can pass optional parameters to the thread source except userdata and functions.

Function
--------

### SYNOPSIS

    timer, err = function SDL.addTimer(interval, path)

### ARGUMENTS

-   interval, the timer delay in milliseconds
-   path, the path to the file (must match [TimerCallback](Sdl-TimerCallback))

### RETURNS

-   a [Timer](Sdl-TimerObject) object or nil
-   the error message

### EXAMPLES

    local t = SDL.addTimer(1000, "check.lua")

Function
--------

### SYNOPSIS

    function SDL.addTimer(interval, func)

### ARGUMENTS

-   interval, the timer delay in milliseconds
-   func, the function to be called (must match [TimerCallback](Sdl-TimerCallback))

### RETURNS

-   a [Timer](Sdl-TimerObject) object or nil
-   the error message

### EXAMPLES

    local function job(interval)
    while true do
    print("...")
    end

    return interval
    end

    local t = SDL.addTimer(1000, job)
