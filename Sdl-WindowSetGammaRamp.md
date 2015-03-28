Window:setGammaRamp
===================

Use this function to set the gamma ramp for a window.

Method
------

### SYNOPSIS

    ret, err = function Window:setGammaRamp(gamma)

### ARGUMENTS

-   gamma, a table with 3 arrays of 256 elements representing the channel in the order (red, green, blue)

### RETURNS

-   ret, true on success or nil
-   err, the error message

### EXAMPLES

    local red    = { }
    local green  = { }
    local blue   = { }

    --
    -- Fill red, green and blue arrays from 1 to 256 with your values
    --

    win:setGammaRamp(red, green, blue)
