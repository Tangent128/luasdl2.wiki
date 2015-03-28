Tutorial 01 - Initialization
============================

-   Tutorial 01 - Initialization
    -   Loading the module
    -   Initialize the library
    -   Showing the version
    -   Quit
    -   Full example

In this tutorial, we will simply loads the SDL module and initialize the library.

Loading the module
------------------

To load the module, you just need to call the [require](http://www.lua.org/manual/5.2/manual.html#pdf-require) function. This only loads the module, it does not initialize the library. However, if some internal code fails, this raises a Lua error.

    local SDL = require "SDL" 

Obviously, you can use a different table name.

Note: Lua-SDL2 does not set any globals.

Initialize the library
----------------------

The library must be now initialized with [SDL.init](Sdl-init) and passing one or more [SDL.flags](Sdl-InitFlags). In our example, we want to load the video and audio subsystem.

    local ret, err = SDL.init {
        SDL.flags.Video,
        SDL.flags.Audio
    }

    if not ret then
    error(err)
    end

If the load fail, `ret` will be set to false and `err` will contain the error message.

Showing the version
-------------------

Now that we have loaded the library, show the version implemented. This is the SDL version, not Lua-SDL version.

    -- Show the version
    print(string.format("SDL %d.%d.%d",
        SDL.VERSION_MAJOR,
        SDL.VERSION_MINOR,
        SDL.VERSION_PATCH
    ))

Quit
----

When you're done, calls [SDL.quit](Sdl-quit)

    SDL.quit()

Full example
------------

Download [01-initialization.tgz](file/01-initialization.tgz)
