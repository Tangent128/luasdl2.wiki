SDL ttf
=======

Additional module for [SDL\_ttf](https://www.libsdl.org/projects/SDL_ttf/).

Module
------

    local ttf = require "SDL.ttf" 

Objects
-------

| Object                 | Description                     |
|------------------------|---------------------------------|
| [Font](Ttf-FontObject) | Font object that maps TTF\_Font |

Tables
------

| Table                              | Description          |
|------------------------------------|----------------------|
| [ttf.fontStyle](Ttf-FontStyle)     | Font style rendering |
| [ttf.fontHinting](Ttf-FontHinting) | Font hinting         |

Functions
---------

| Function             | Description           |
|----------------------|-----------------------|
| [ttf.init](Ttf-init) | Initialize the module |
| [ttf.open](Ttf-open) | Open a font           |
| [ttf.quit](Ttf-quit) | Close the module      |


