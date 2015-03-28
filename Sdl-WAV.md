WAV
===

This object is a WAV file description usually loaded from [SDL.loadWAV](Sdl-loadWAV).

Table
-----

### SYNOPSIS

    local w = {
        data,
        length,
        format,
        frequency,
        channels,
        samples
    }

### FIELDS

-   **data**, (string) the data
-   **length**, (int) the data length
-   **format**, (int) the format (see SDL.audioFormat)
-   **frequency**, (int) the frequency
-   **channels**, (int) the number of channels
-   **samples**, (int) the number of samples

