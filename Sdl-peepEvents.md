SDL.peepEvents
==============

Use this function to check the event queue for messages and optionally return them.

Function
--------

### SYNOPSIS

    function SDL.peepEvents(count, action [, min [, max]])

### ARGUMENTS

-   count, how many events to check
-   action, the action to execute (see [SDL.eventAction](Sdl-EventAction))
-   min, optional, the minimum event (see [SDL.event](Sdl-EventType))
-   max, optional, the maximum event (see [SDL.event](Sdl-EventType))

### RETURNS

-   a sequence table with all matched events

### EXAMPLES

    --
    -- This will get all events without removing it from the queue only if they
    -- match the mouse events.
    --

    local events = SDL.peepEvents(16, SDL.eventAction.Peek, SDL.event.MouseMotion, SDL.event.MouseWheel)

    for _, e in ipairs(events) do
    print(tostring(e.type))
    end
