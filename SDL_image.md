SDL image
=========

Additional module for [SDL\_image](https://www.libsdl.org/projects/SDL_image/).

Module
------

    local image = require "SDL.image" 

Tables
------

| Table                      | Description              |
|----------------------------|--------------------------|
| [image.flags](Image-Flags) | Flags for initialization |

Functions
---------

| Function                        | Description                         |
|---------------------------------|-------------------------------------|
| [image.init](Image-init)        | Initialize SDL\_image               |
| [image.quit](Image-quit)        | Quit the module                     |
| [image.load](Image-load)        | Load an image from a path           |
| [image.load\_RW](Image-load_RW) | Load an image from a RWops          |
| [image.is](Image-is)            | Check if an image is a certain type |


