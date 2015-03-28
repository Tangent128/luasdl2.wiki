OpenGL rendering
================

This sections bind the specific SDL GL functions for Lua-SDL2.

Object
------

| Object                       | Description       |
|------------------------------|-------------------|
| [Context](Sdl-ContextObject) | Opaque GL context |

Tables
------

| Table                          | Description      |
|--------------------------------|------------------|
| [SDL.glAttr](Sdl-GlAttr)       | GL attributes    |
| [SDL.glProfile](Sdl-GlProfile) | GL profile       |
| [SDL.glFlags](Sdl-GlFlags)     | GL context flags |

Functions
---------

| Function                                             | Description                        |
|------------------------------------------------------|------------------------------------|
| [SDL.glExtensionSupported](Sdl-glExtensionSupported) | Check if an extension is supported |
| [SDL.glSetAttribute](Sdl-glSetAttribute)             | Set an attribute                   |
| [SDL.glGetAttribute](Sdl-glGetAttribute)             | Get an attribute                   |
| [SDL.glCreateContext](Sdl-glCreateContext)           | Create a context                   |
| [SDL.glMakeCurrent](Sdl-glMakeCurrent)               | Make a context current             |
| [SDL.glGetCurrentWindow](Sdl-glGetCurrentWindow)     | Get the current window             |
| [SDL.glGetCurrentContext](Sdl-glGetCurrentContext)   | Get the current context            |
| [SDL.glGetDrawableSize](Sdl-glGetDrawableSize)       | Get the drawable size              |
| [SDL.glSetSwapInterval](Sdl-glSetSwapInterval)       | Set the swap interval              |
| [SDL.glGetSwapInterval](Sdl-glGetSwapInterval)       | Get the swap interval              |
| [SDL.glSwapWindow](Sdl-glSwapWindow)                 | Update the window                  |
| [SDL.glDeleteContext](Sdl-glDeleteContext)           | Delete a context                   |


