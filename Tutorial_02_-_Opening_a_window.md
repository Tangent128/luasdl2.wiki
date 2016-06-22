Tutorial 02 - Opening a window
==============================

Open a window and close it. Don't forget to initialize the library as described in [Tutorial 01 - Initialization](Tutorial_01_-_Initialization).

Create the window
-----------------

To create the window, use the the [SDL.createWindow](Sdl-createWindow) function. It takes a table with optional parameters.

    local win, err = SDL.createWindow {
    title   = "02 - Opening a window",      -- optional
    width   = 320,                          -- optional
    height  = 320,                          -- optional
    flags   = { SDL.window.Resizable },     -- optional
    x       = 126,                          -- optional
    y       = 126,                          -- optional
    }

    if not win then
    error(err)
    end

As you may notice, all fields are completely optional.

Note: setting the initial coordinates `x` and `y` is a bad practice and some window manager and system may just ignore it.

Full example
------------

Download [02-window.tgz](file/02-window.tgz)
