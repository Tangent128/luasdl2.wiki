SDL mixer
=========

Additional module for [SDL\_mixer](https://www.libsdl.org/projects/SDL_mixer/).

Module
------

    local mixer = require "SDL.mixer" 

Objects
-------

| Object                     | Description    |
|----------------------------|----------------|
| [Music](Mixer-MusicObject) | A music object |
| [Chunk](Mixer-ChunkObject) | A chunk object |

Tables
------

| Table                        | Description     |
|------------------------------|-----------------|
| [mixer.flags](Mixer-Flags)   | Flags for mixer |
| [mixer.fading](Mixer-Fading) | Fading status   |
| [mixer.type](Mixer-Type)     | Type of music   |

Functions
---------

| Function                                               | Description                           |
|--------------------------------------------------------|---------------------------------------|
| [mixer.init](Mixer-init)                               | Initialize the SDL\_mixer module      |
| [mixer.openAudio](Mixer-openAudio)                     | Open an audio device                  |
| [mixer.getNumChunkDecoders](Mixer-getNumChunkDecoders) | Get the number of decoders            |
| [mixer.getChunkDecoder](Mixer-getChunkDecoder)         | Get a chunk decoder name              |
| [mixer.loadWAV](Mixer-loadWAV)                         | Load a chunk by path                  |
| [mixer.loadWAV\_RW](Mixer-loadWAV_RW)                  | Load a chunk with RWops               |
| [mixer.allocateChannels](Mixer-allocateChannels)       | Prepare channels                      |
| [mixer.volume](Mixer-volume)                           | Set or get the volume                 |
| [mixer.pause](Mixer-pause)                             | Pause the sound system                |
| [mixer.resume](Mixer-resume)                           | Resume the sound                      |
| [mixer.haltChannel](Mixer-haltChannel)                 | Halt a channel                        |
| [mixer.expireChannel](Mixer-expireChannel)             | Expire a channel                      |
| [mixer.fadeOutChannel](Mixer-fadeOutChannel)           | Fade out effect                       |
| [mixer.playing](Mixer-playing)                         | Check if playing                      |
| [mixer.paused](Mixer-paused)                           | Check if paused                       |
| [mixer.fadingChannel](Mixer-fadingChannel)             | Get the fading status                 |
| [mixer.reserveChannels](Mixer-reserveChannels)         | Reserve channels                      |
| [mixer.groupChannel](Mixer-groupChannel)               | Group channel                         |
| [mixer.groupChannels](Mixer-groupChannels)             | Group channels                        |
| [mixer.groupCount](Mixer-groupCount)                   | Get the number of channels in a group |
| [mixer.groupAvailable](Mixer-groupAvailable)           | Find a channel in a group             |
| [mixer.groupOldest](Mixer-groupOldest)                 | Get the oldest channel                |
| [mixer.groupNewer](Mixer-groupNewer)                   | Get the newest channel                |
| [mixer.fadeOutGroup](Mixer-fadeOutGroup)               | Fade out a group                      |
| [mixer.haltGroup](Mixer-haltGroup)                     | Halt a group                          |
| [mixer.getNumMusicDecoders](Mixer-getNumMusicDecoders) | Get the number of music decoders      |
| [mixer.getMusicDecoder](Mixer-getMusicDecoder)         | Get a music decoder name              |
| [mixer.loadMUS](Mixer-loadMUS)                         | Load a music                          |
| [mixer.closeAudio](Mixer-closeAudio)                   | Close the audio                       |
| [mixer.quit](Mixer-quit)                               | Close the SDL\_mixer module           |


