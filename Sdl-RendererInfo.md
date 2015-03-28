RendererInfo
============

The renderer information.

Table
-----

### SYNOPSIS

    local info = {
        name,
        flags,
        numTextureFormats,
        maxTextureWidth,
        maxTextureHeight,
        textureFormats
    }

### FIELDS

-   **name**, (string) the name
-   **flags**, (table enum) the renderer flags (see [SDL.rendererFlags](Sdl-RendererFlags))
-   **numTextureFormats**, (int) number of texture formats
-   **maxTextureWidth**, (int) the maximum texture width
-   **maxTextureHeight**, (int) the maximum height
-   **textureFormats**, (int [16]) a sequence table of 16 entries of pixel format (see [SDL.pixelFormat](Sdl-PixelFormat))

