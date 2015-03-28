Major differences with official C API
=====================================

Lua-SDL2 has some differences with the official SDL-2.0 C API.

First, it uses object orientation for many structures. But some limitations of Lua also needs to implement the binding differently.

-   All functions start with a lower case, as it is the most common convention in Lua (e.g SDL.createWindow)
-   The threads are implemented in separate Lua state (requires [Channels](Sdl-category-channels) to share data)
-   Some functions may have the same signature and different arguments (to mimick overload)

