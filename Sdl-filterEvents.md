SDL.filterEvents
================

Filter all events in the queue.

Function
--------

### SYNOPSIS

    function SDL.filterEvents(fn)

### ARGUMENTS

-   fn, the filter function

### REMARKS

The function must have the following signature:

    keep = function (event)

Where arguments are:

-   event, the event (see [Event](Sdl-EventTable))

And return values are:

-   keep, true to keep in the queue

