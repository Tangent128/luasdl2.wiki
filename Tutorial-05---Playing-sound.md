Tutorial 05 - Playing sound
===========================

Playing sound is very easy with the [SDL_mixer](SDL_mixer) API.

Download full example: [05-sound.tgz](file/05-sound.tgz)

Loading SDL_mixer
------------------

Just like other additional modules, SDL_mixer must be loaded separately.
```lua
local mixer = require("SDL.mixer")
```

Initialize SDL_mixer
---------------------

Open the audio device with standard defaults.
```lua
assert(mixer.openAudio(44100, SDL.audioFormat.S16, 2, 1024))
```

Load the sound
--------------

Now we can load a chunk and play it to the first channel.
```lua
local sound = assert(mixer.loadWAV("gun.wav"))
```

Play the sound
--------------

Play the sound on the first channel.
```lua
sound:playChannel(1)
-- Wait for the sound to play
SDL.delay(5000)
```
