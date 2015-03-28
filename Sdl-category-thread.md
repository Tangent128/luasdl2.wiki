Thread
======

The threading API is very specific to Lua-SDL2. Because Lua is not really thread safe, a thread is created within a new Lua context and does not share any data nor functions from the parent process.

Objects
-------

| Object                     | Description       |
|----------------------------|-------------------|
| [Thread](Sdl-ThreadObject) | The thread object |

Functions
---------

| Function                             | Description     |
|--------------------------------------|-----------------|
| [SDL.createThread](Sdl-createThread) | Create a thread |


