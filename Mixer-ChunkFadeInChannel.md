Chunk:fadeInChannel
===================

Gradually fade in the chunk.

Method
------

### SYNOPSIS

    ret, err = function Chunk:fadeInChannel(channel, loops, delay, ticks)

### ARGUMENTS

-   channel, the channel
-   loops, the number of iterations
-   delay, the delay to reach full volume
-   ticks, (optional) max time to play in milliseconds, default: -1

### RETURNS

-   ret, true on success or nil on failure
-   err, the error message

