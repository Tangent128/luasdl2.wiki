Tutorial 02 - Opening a window
==============================

We will open a window and close it.
Don't forget to initialize the library as described in [Tutorial 01 - Initialization](Tutorial-01---Initialization).

Download example: [02-window.tgz](file/02-window.tgz)

Create the window
-----------------

To create the window, use the the [SDL.createWindow](Sdl-createWindow) function. It takes a table with optional parameters.
```lua
local win = assert(SDL.createWindow{
    title   = "02 - Opening a window",
    width   = 320,
    height  = 320,
    flags   = { SDL.window.Resizable },
    x       = 126,
    y       = 126,
})
```
All fields are optional.

Note: setting the initial coordinates `x` and `y` is a bad practice and some window manager and system may just ignore it.
