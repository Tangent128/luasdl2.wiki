SDL.convertAudio
================

Convert some audio data.

The input table may or must have the following fields:

-   **sourceFormat**, the source format (see [SDL.audioFormat](Sdl-AudioFormat))
-   **sourceChannels**, the number of channels in source
-   **sourceRate**, the source frequency
-   **destFormat**, the destination format (see [SDL.audioFormat](Sdl-AudioFormat))
-   **destChannels**, the number of channels in destination
-   **destRate**, the frequency for destination
-   **data**, the string data

The output table may or will have the following fields:

-   **needed**, set to true
-   **sourceFormat**, the source format (see [SDL.audioFormat](Sdl-AudioFormat))
-   **destFormat**, the destination format (see [SDL.audioFormat](Sdl-AudioFormat))
-   **rateIncrement**, the frequency infrement
-   **lengthBuffer**, the original length
-   **lengthConverted**, the converted length
-   **lengthMult**, the len\_mult field
-   **lengthRatio**, the len\_ratio field
-   **data**, the audio data

Function
--------

### SYNOPSIS

    output, err = function SDL.convertAudio(input)

### ARGUMENTS

-   input, the input data

### RETURNS

-   output, the output converted
-   err, the error message

