Tutorial 05 - Playing sound
===========================

-   Tutorial 05 - Playing sound
    -   Loading SDL\_mixer
    -   Initialize SDL\_mixer
    -   Load the sound
    -   Play the sound
    -   Full example

Playing sound is very easy with the [SDL\_mixer](SDL_mixer) API.

Loading SDL\_mixer
------------------

Just like other additional modules, SDL\_mixer must be loaded separately.

    local mixer = require "SDL.mixer" 

Initialize SDL\_mixer
---------------------

Open the audio device with standard defaults.

    local ret, err = mixer.openAudio(44100, SDL.audioFormat.S16, 2, 1024)

    if not ret then
    error(err)
    end

Load the sound
--------------

Now we can load a chunk and play it to the first channel.

    local sound = mixer.loadWAV("gun.wav")

    if not sound then
    error(err)
    end

Play the sound
--------------

Play the sound on the first channel.

    sound:playChannel(1)

    -- Let the sound play
    SDL.delay(5000)

Full example
------------

Download [05-sound.tgz](file/05-sound.tgz)
