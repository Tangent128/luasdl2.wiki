AudioCallback
=============

The audio callback is used to play sound. It is called by the SDL internal code at a specific interval. Because it runs in a different thread, it also require to be ran in a different Lua state.

That is, to facilitate the audio process, only a file as a callback is currently allowed. This file must **return** a function to be called everytime the SDL needs to play audio.

Function
--------

### SYNOPSIS

    stream = function callback(length)

### ARGUMENTS

-   length, the length of data to play

### RETURNS

-   stream, return the data to be played or nil for silence

### EXAMPLE

-   [source:examples/audio/audio.lua](/projects/luasdl2/repository/entry/examples/audio/audio.lua)
-   [source:examples/audio/audio-processor.lua](/projects/luasdl2/repository/entry/examples/audio/audio-processor.lua)

