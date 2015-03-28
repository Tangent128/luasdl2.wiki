SDL.openAudio
=============

Open the audio. It use the same specs as [SDL.openAudioDevice](Sdl-openAudioDevice) except that fields **iscapture**, **device** and **allowchanges** are not needed.

Function
--------

### SYNOPSIS

    dev, err = function SDL.openAudio(spec)

### ARGUMENTS

-   spec, the specifications

### RETURNS

-   dev, the device or nil on failure (see AudioDevice)
-   err, the error message

### SEE ALSO

-   [SDL.openAudioDevice](Sdl-openAudioDevice)

