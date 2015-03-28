Chunk:playChannel
=================

Play the chunk on a channel.

Method
------

### SYNOPSIS

    ret, err = function Chunk:playChannel(channel, loops, ticks)

### ARGUMENTS

-   channel, the channel number
-   loops, (optional) the number of iterations, default: -1
-   ticks, (optional) the max number of milliseconds to play, default: -1

### RETURNS

-   ret, true on success or nil on failure
-   err, the error message

