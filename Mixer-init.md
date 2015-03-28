mixer.init
==========

Initialize the module.

Function
--------

### SYNOPSIS

    flags, ret, err = function mixer.init(flags)

### ARGUMENTS

-   flags, the flags (see [mixer.flags](Mixer-Flags))

### RETURNS

-   flags, the same table if everything was initialized, a modified one with flags initialized (see [mixer.flags](Mixer-Flags))
-   ret, true on success or nil on failure
-   err, the error message

