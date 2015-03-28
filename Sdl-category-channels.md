Channels
========

The channel API is a Lua-SDL2 specific API, it does not exist in SDL. It has been designed to allow user to pass data between threads.

The following types may be passed from channels functions:

-   boolean,
-   string,
-   number,
-   tables (nested tables allowed)

Objects
-------

| Object                       | Description        |
|------------------------------|--------------------|
| [Channel](Sdl-ChannelObject) | The channel object |

Functions
---------

| Function                         | Description                    |
|----------------------------------|--------------------------------|
| [SDL.getChannel](Sdl-getChannel) | Get or create a channel object |


