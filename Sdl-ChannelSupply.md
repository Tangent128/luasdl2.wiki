Channel:supply
==============

Works like [Channel:push](Sdl-ChannelPush) except that waits indefinitely until a thread get the value.

Method
------

### SYNOPSIS

    ret, err = function Channel:supply(value)

### ARGUMENTS

-   value, the value

### RETURNS

-   ret, true on success or nil on failure
-   err, the error message

