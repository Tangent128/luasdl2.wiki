Channel
=======

The channel object. Every of these functions are thread safe.

Methods
-------

| Method                              | Description                                   |
|-------------------------------------|-----------------------------------------------|
| [Channel:first](Sdl-ChannelFirst)   | Peek the first value                          |
| [Channel:last](Sdl-ChannelLast)     | Peek the last value                           |
| [Channel:push](Sdl-ChannelPush)     | Push a value                                  |
| [Channel:supply](Sdl-ChannelSupply) | Supply a value and wait a thread to accept it |
| [Channel:wait](Sdl-ChannelWait)     | Wait for a value to be supplied               |
| [Channel:pop](Sdl-ChannelPop)       | Remove the head value                         |
| [Channel:clear](Sdl-ChannelClear)   | Remove all values from the channel            |


