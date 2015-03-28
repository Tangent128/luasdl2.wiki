Supported features
==================

Lua-SDL2 tries to be as close as possible to the C API. However, it uses object orientation whenever possible, e.g SDL\_Texture, SDL\_Window and such.

The following list is **not** implemented in Lua-SDL2:

-   Shared library loader, with Lua, it does not really make sense
-   Atomic operations (see [Major differences with official C API](Major_differences_with_official_C_API))

Lua versions
------------

Lua-SDL2 has been tested on the following Lua versions:

-   LuaJIT
-   Lua 5.1
-   Lua 5.2
-   Lua 5.3

Note: Lua-SDL does not set any globals, you must use the returned value of [require](http://www.lua.org/manual/5.2/manual.html#pdf-require).
