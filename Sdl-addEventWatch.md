SDL.addEventWatch
=================

Add an event watcher.

Function
--------

### SYNOPSIS

    filter = function SDL.addEventWatch(fn)

### ARGUMENTS

-   fn, the filter function

### RETURNS

-   filter, the filter object (see [Filter](Sdl-FilterObject))

### REMARKS

The function must have the following signature:

    function (event)

Where arguments are:

-   event, the event (see [Event](Sdl-EventTable))

