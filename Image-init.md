image.init
==========

Initialize SDL\_image module.

Function
--------

### SYNOPSIS

    flags, ret, err = function image.init(flags)

### ARGUMENTS

-   flags, the flags (see [image.flags](Image-Flags))

### RETURNS

-   flags, the same table as arguments on success or a new one with the flags initialized (see [image.flags](Image-Flags))
-   ret, true on success or nil on failure
-   err, the error message

