mixer.openAudio
===============

Open the audio system.

Function
--------

### SYNOPSIS

    ret, err = function mixer.openAudio(frequency, format, channels, chunksize)

### ARGUMENTS

-   frequency, the frequency
-   format, the format (see [SDL.audioFormat](Sdl-AudioFormat))
-   channels, the number of channels
-   chunksize, the chunksize

### RETURNS

-   ret, true on success or nil on failure
-   err, the error message

