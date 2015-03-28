SDL.logSetOutputFunction
========================

Use this function to replace the default log output function with one of your own.

Function
--------

### SYNOPSIS

    function SDL.logSetOutputFunction(output)

### ARGUMENTS

-   output, the output function see below

### REMARKS

The output function must have the following signature:

    function (category, priority, message)

Where arguments are:

-   category, the priority (see [SDL.logCategory](Sdl-LogCategory))
-   priority, the category (see [SDL.logPriority](Sdl-LogPriority))
-   message, the message

### EXAMPLES

    SDL.logSetOutputFunction(
    function (category, priority, message)
    -- Do what you want with category, priority and message
    end
    )
