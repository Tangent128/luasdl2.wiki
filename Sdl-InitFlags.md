SDL.flags
=========

Enumeration table used for [SDL.init](Sdl-init).

Table (enumeration)
-------------------

### SYNOPSIS

    SDL.flags = {
        Audio,
        Events,
        Everything,
        GameController,
        Haptic,
        Joystick,
        NoParachute,
        Video
    }

### VALUES

-   **Audio**, initialize the audio subsystem,
-   **Events**, initialize the event subsystem,
-   **GameController**, initialize the game controller subsystem,
-   **Haptic**, initialize the haptic subsystem,
-   **Joystick**, initialize the joystick subsystem,
-   **NoParachute**, do not catch fatal signals
-   **Everything**, initialize everything,

### EXAMPLES

    local ret, err = SDL.init { SDL.flags.Audio, SDL.flags.Joystick }

    if not ret then
    error(err)
    end

### SEE ALSO

[SDL.init](Sdl-init)
