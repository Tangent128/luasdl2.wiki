Audio
=====

The audio API is designed a bit differently than SDL's one. The audio callback runs in a separate thread which makes hard to share data between the audio callback and the host program.

This API is very complex and you may prefer using [SDL\_mixer](SDL_mixer) instead.

Objects
-------

| Object                         | Description      |
|--------------------------------|------------------|
| [AudioDevice](Sdl-AudioDevice) | The audio device |

Types
-----

| Type                               | Description            |
|------------------------------------|------------------------|
| [AudioCallback](Sdl-AudioCallback) | The audio callback     |
| [WAV](Sdl-WAV)                     | A wav file description |

Tables
------

| Table                              | Description      |
|------------------------------------|------------------|
| [SDL.audioFormat](Sdl-AudioFormat) | The audio format |
| [SDL.audioStatus](Sdl-AudioStatus) | The audio status |

Functions
---------

| Function                                               | Description                       |
|--------------------------------------------------------|-----------------------------------|
| [SDL.audioInit](Sdl-audioInit)                         | Initialize the audio system       |
| [SDL.audioQuit](Sdl-audioQuit)                         | Close the audio system            |
| [SDL.convertAudio](Sdl-convertAudio)                   | Convert audio data                |
| [SDL.getAudioDeviceName](Sdl-getAudioDeviceName)       | Get an audio device name          |
| [SDL.getAudioDriver](Sdl-getAudioDriver)               | Get a SDL audio driver name       |
| [SDL.getAudioStatus](Sdl-getAudioStatus)               | Get the audio status              |
| [SDL.getCurrentAudioDriver](Sdl-getCurrentAudioDriver) | get the current audio driver name |
| [SDL.getNumAudioDevices](Sdl-getNumAudioDevices)       | Get the number of audio devices   |
| [SDL.getNumAudioDrivers](Sdl-getNumAudioDrivers)       | Get the number of audio drivers   |
| [SDL.loadWAV](Sdl-loadWAV)                             | Load a WAV file                   |
| [SDL.loadWAV\_RW](Sdl-loadWAV_RW)                      | Load a wav file from a RWops      |
| [SDL.mixAudio](Sdl-mixAudio)                           | Mix some audio                    |
| [SDL.mixAudioFormat](Sdl-mixAudioFormat)               | Mix some audio with a format      |
| [SDL.openAudio](Sdl-openAudio)                         | Open the audio                    |
| [SDL.openAudioDevice](Sdl-openAudioDevice)             | open an audio device              |


