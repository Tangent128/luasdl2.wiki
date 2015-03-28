SDL.window
==========

An enumeration of window states.

Enum
----

### SYNOPSIS

    SDL.window = {
        Fullscreen,
        Desktop,
        OpenGL,
        Shown,
        Hidden,
        Borderless,
        Resizable,
        Minimized,
        Maximized,
        InputGrabbed,
        InputFocused,
        MouseFocused,
        Foreign
    }

### VALUES

-   **Fullscreen**, fullscreen window
-   **Desktop**, fullscreen window at the current desktop resolution
-   **OpenGL**, window usable with OpenGL context
-   **Shown**, window is visible
-   **Hidden**, window is not visible
-   **Borderless**, no window decoration
-   **Resizable**, window can be resized
-   **Minimized**, window is minimized
-   **Maximized**, window is maximized
-   **InputGrabbed**, window has grabbed input focus
-   **InputFocused**, window has input focus
-   **MouseFocused**, window has mouse focus
-   **Foreign**, window not created by SDL

